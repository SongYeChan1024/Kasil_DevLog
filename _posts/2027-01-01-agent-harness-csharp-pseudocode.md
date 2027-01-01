---
title: "270101_ 학습노트_C# 의사코드로 설계한 멀티 에이전트 하네스"
date: 2027-01-01 21:36:00 +0900
categories: ["학습 기록","C#","에이전트 사용","개발 도구","C# 기초"]
tags: ["C#","CSharp","의사코드","에이전트","하네스","상태 머신","SOLID","오케스트레이션","Codex","Claude Code","Antigravity"]
toc: true
pin: false
---

## 왜 이 구조를 생각하게 되었나

여러 에이전트를 쓰면서 작업 자체보다 모델을 고르고 기존 맥락을 다시 설명하는 일이 늘어나고 있음. 사용량을 아끼려고 만든 규칙이 오히려 컨텍스트를 많이 차지하는 구조라면 목적과 맞지 않음.

그래서 평소 Unity에서 C#을 배우며 사용하던 문법을 바탕으로 에이전트의 작업 흐름을 먼저 설계해 봄. 각 스킬을 함수처럼 보고, 상태에 맞는 함수만 이어서 호출하는 구조임.

이번 글의 코드는 **C# 의사코드**임. 함수 이름으로 책임과 판단 흐름을 나타냈고, 정의가 생략된 타입과 함수가 있으므로 그대로 컴파일할 수 있는 C# 프로그램은 아님. 실제 저장소는 Markdown/YAML 지침과 일부 PowerShell 검사 도구를 사용함. Orca의 실제 모델 실행까지 통합되었다는 의미는 아님.

- [복구된 1월 1일 설계 토론 코드 원문 (TXT)]({{ '/assets/downloads/2027-01-01-agent-harness-pseudocode-archive.txt' | relative_url }})
- [공용 스킬 저장소](https://github.com/SongYeChan1024/Kasils-AgentUseSkills)

원문 파일은 01:26 사용량 감사, 01:38 통합 초안, 01:51~01:53 분업·참조 패킷 초안을 보존한 것임. 01:54 최종 통합 응답은 중간까지만 조회되어 완전한 원문으로 복구하지 못함. 아래는 그 이후 검토 사항과 현재 역할 배정을 반영하여 다시 정리한 설계도임.

## 전체 설계

```text
사용자 요청
  → Task Brief
  → Budget Router
  → Coordinate Sessions
  → Execution
  → 선택적 코드 정리 (조건 충족 시 /simplify)
  → Verify / Review
  → Session Handoff
  → 완료 보고

불명확한 의도 → Interview Me → 답변 대기 → Brief 재평가
누락된 참조 → Context Engineering → 필요한 참조만 확인
실패 → Debug Reproduce → 승인된 수정만 재시도
폐기·정리 → 승인된 Cleanup 계획만 1회 적용
사용량 감사 → 별도 읽기 전용 요청 → 필요 시 /skill-doctor → 정해진 형식으로 보고
확정된 이상 → 영향받은 작업을 멈추고 근거를 보고
```

핵심은 모든 작업마다 모든 스킬을 실행하는 게 아니라 현재 단계에 필요한 것만 불러오는 것임. 역할을 나누되 결과 판정은 매니저에서 처리함.

## 통합 의사코드

### 0. 공통 타입과 정책

```csharp
#region 공통 데이터

enum BriefStatus {
    Pending, Ready, IntentUnclear, ContextMissing,
    PermissionRequired, Blocked, Cancelled
}

enum Phase {
    Brief, Routing, Coordination, Execution,
    Debugging, Cleanup, Verification, Handoff, Finished
}

enum ModelRole { Claude, Gemini, Astra, Sol, Lightweight, Script }
enum ExecutionMode { Single, Parallel, Hybrid, Sequential }
enum CheckOutcome { NotRun, NotRequired, Passed, Failed, Blocked }
enum VerificationStatus { Pending, Passed, NeedsRevision, Blocked, Failed }
enum PreserveMode { ExactQuote, Summary, Reference }
enum ReferencePriority { Required, Conditional }

record WorkflowPolicy(int MaxWorkers = 2, int MaxFixAttempts = 2);

record DocumentRef(string Id, string Path, string Revision, string ContentHash);
record ContextReference(
    string DocumentId, string Path, string Revision, string ContentHash,
    string Section, string Purpose, string[] Emphasis,
    ReferencePriority Priority, string? LoadCondition
);

record TaskPacket(
    string TaskId, string AttemptId, string BaseRevision, string Goal,
    ContextReference[] References, string[] CriticalDecisions,
    string[] ExcludedContext, string[] WritablePaths,
    string[] NoTouchPaths, string[] AcceptanceCriteria
);

record WorkerResult(
    string TaskId, string AttemptId, string ArtifactHash,
    string[] ChangedPaths, string[] VerificationEvidence, string[] UnresolvedItems
);

class TaskBrief {
    public BriefStatus Status = BriefStatus.Pending;
    public TaskType TaskType;
    public bool IsComplex, IsHighRisk, IsContinuation, CanLowerEffort;
    public bool RequiresIndependentReview, RequiresDocsSync;
    public string Goal;
    public string[] Constraints, AcceptanceCriteria, ExcludedContext, WritablePaths, NoTouchPaths;
    public ContextReference[] References;
}

#endregion
```

`enum`은 존재할 수 있는 상태의 목록임. 초기값을 Pending으로 지정해서 아직 평가하지 않은 작업이 Ready가 되지 않도록 함.

`record`는 작업을 넘길 때 필요한 정보의 묶음을 표현하기 편함. `class`는 작업 상태를 갱신할 객체를 표현함. record도 내부에 배열 등 가변 객체를 포함하면 자동으로 모든 내용이 불변이 되는 것은 아님.

### 1. Task Brief와 현행 참조

```csharp
ReferenceResult ResolveCurrentDocument(string id, Context context) {
    var index = ReadDesignIndex();
    if (index == null || !MatchesProjectAndBranch(index, context))
        return ReferenceResult.ContextMismatch;

    var doc = index.ActiveDocuments.FirstOrDefault(x => x.Id == id);
    if (doc == null) return ReferenceResult.NotFound;
    if (!MatchesRevisionAndHash(doc)) return ReferenceResult.StaleReference;
    return ReferenceResult.Found(doc);
}

TaskBrief EvaluateBrief(TaskBrief brief) {
    if (brief.Status is BriefStatus.Blocked or BriefStatus.Cancelled)
        return brief;

    if (NeedsPermission(brief))
        brief.Status = BriefStatus.PermissionRequired;
    else if (!HasRequiredContext(brief))
        brief.Status = BriefStatus.ContextMissing;
    else if (!IsConfirmed(brief))
        brief.Status = BriefStatus.IntentUnclear;
    else
        brief.Status = BriefStatus.Ready;

    return brief;
}
```

if문을 사용하는 이유는 판정에 우선순위가 있기 때문임. 먼저 접근·승인 여부를 확인하고, 현재 기획서를 읽을 수 있는지 판단한 뒤 의도를 확정함. 우선순위를 거꾸로 두면 이미 이해했다고 판단한 작업이 승인 없이 진행될 수 있음.

### 2. Budget Router

```csharp
RoutingResult Route(TaskBrief brief, AgentEnvironment env) {
    var preferred = brief.TaskType switch {
        TaskType.Coding or TaskType.Debugging or TaskType.Refactoring
            => ModelRole.Claude,
        TaskType.Writing or TaskType.DocumentEdit or TaskType.Research
            => ModelRole.Gemini,
        TaskType.Planning or TaskType.SystemDesign or TaskType.Review
            => ModelRole.Astra,
        TaskType.Modeling or TaskType.Graphics or TaskType.Audio
            => brief.IsComplex ? ModelRole.Astra : ModelRole.Sol,
        TaskType.Deterministic => ModelRole.Script,
        _ => ModelRole.Sol
    };

    if (preferred != ModelRole.Script && brief.IsContinuation &&
        env.CurrentAgentMeetsRequirements(brief))
        preferred = env.CurrentAgent;

    var effort = preferred == ModelRole.Script ? Effort.None :
        brief.IsComplex || brief.IsHighRisk ? Effort.High : Effort.Standard;

    var check = env.CheckAvailability(preferred, effort, brief);
    if (check.IsAvailable)
        return RoutingResult.Success(new RoutingPlan(preferred, effort));

    if (check.Reason == FailureReason.BudgetExceeded &&
        brief.CanLowerEffort && effort == Effort.High &&
        env.CanUseAtRequiredQuality(preferred, Effort.Standard, brief))
        return RoutingResult.Success(new RoutingPlan(preferred, Effort.Standard));

    return FindAuthorizedAlternative(preferred, effort, brief, env);
}
```

switch 표현식은 작업 유형을 하나의 역할로 매핑하는 데 사용함. 역할은 모델의 고정된 능력 순위가 아니라 기본 선호임. 실제 모델 ID, 도구, 구독·API 계정, 한도는 실행 환경에서 확인할 필요가 있음. 모르는 한도는 0이 아니고, 유료 경로로 자동 전환하지 않음.

현재 배정: Claude는 코드, Gemini는 문서·조사, Astra는 어려운 설계·필요한 독립 검수, Sol은 그래픽·모델링·사운드·작은 지원 작업. 로컬 LLM+OpenAI API는 나중에 조사·스크립트 초안에 활용할 후보이며 아직 통합하지 않음. 결정적인 파일 비교와 형식 변환은 AI 없이 일반 스크립트로 수행할 수 있음.

### 3~4. 분업 판단과 참조 중심 작업 패킷

```csharp
ExecutionPlan CoordinateSessions(TaskBrief brief, RoutingPlan primary,
    AgentEnvironment env, WorkflowPolicy policy) {
    if (IsSingleTask(brief)) return SingleAgentPlan(brief, primary);

    var graph = BuildTaskGraph(brief); // 한 번만 분해
    if (!ValidateDependencies(graph) || !ValidateOwnership(graph))
        return SingleAgentPlan(brief, primary);

    int slots = Math.Min(policy.MaxWorkers, env.AuthorizedWorkerSlots);
    var estimate = EstimateDelegationCost(graph, slots, env);

    if (!estimate.IsSupported || !estimate.IsWorthDelegating)
        return SingleAgentPlan(brief, primary);

    var assignments = RouteTaskGraph(graph, env);
    if (!AllAssignmentsAuthorized(assignments) ||
        !WithinBudgetIncludingReview(assignments, env))
        return SingleAgentPlan(brief, primary);

    return BuildExecutionPlan(graph, assignments, slots);
}

TaskPacket BuildTaskPacket(Task task, TaskBrief brief) {
    // 원문 전체가 아니라 필요한 섹션과 강조점을 넘김
    var refs = SelectRelevantReferences(task, brief);
    ValidateReferenceScope(refs, brief.ExcludedContext);
    return CreatePacket(task, refs, ExactCriticalDecisions(brief));
}

ContextResult ReadPacketContext(TaskPacket packet) {
    foreach (var reference in packet.References) {
        if (!ShouldLoad(reference)) continue;
        var doc = ResolveCurrentDocument(reference.DocumentId, CurrentContext);
        if (!doc.Matches(reference.Revision, reference.ContentHash))
            return ContextResult.MissingOrStale;
        // ID, 버전, 해시, 섹션이 같은 경우에만 재사용 가능
        LoadOrReuseExactSection(doc, reference.Section, reference.Purpose);
    }
    return ContextResult.Ready;
}
```

분업 자체가 무조건 효율적인 것은 아님. 검수, 전달, 중복 읽기, 합치는 비용까지 포함하여 판단해야 함. 병렬 작업자의 수정 범위가 서로 겹치면 안 됨. 참조를 넘겼다고 해당 파일을 수정해도 된다는 뜻도 아님.

foreach와 continue는 목록을 순서대로 확인하면서 필요한 항목만 골라 읽게 할 때 유용함.

### 5~6. 진단과 폐기 작업

```csharp
DiagnosisResult DebugReproduce(AgentRun run) {
    if (!HasNewUndiagnosedFailure(run))
        return DiagnosisResult.NoNewEvidence;

    return ReproduceWithMinimalEvidence(run);
}

CleanupResult RetiredWorkCleanup(AgentRun run) {
    var plan = TraceRetiredDependencies(run);
    if (!HasExactApproval(plan)) return CleanupResult.NeedsApproval;
    return CleanupResult.Approved(plan);
}
```

실패를 진단하는 함수가 곧바로 코드를 고치거나 구버전을 삭제하도록 하지 않음. 매니저가 승인된 수정 계획을 배정함. 이미 승인받아 소비한 정리 계획을 다시 준비하지 않고, 새 실패 근거가 없으면 진단을 반복하지 않음.

### 7. 선택적 코드 정리와 검증·교차 검수

#### 실행 직후의 코드 정리 — `/simplify`

실행 자체가 끝난 뒤 검증하기 전에 코드가 더 복잡해졌는지도 확인할 수 있음. Claude Code의 내장 스킬 `/simplify`는 변경된 코드에서 재사용, 단순화, 효율, 추상화 수준을 살펴보고 수정까지 적용함. 현재 [공식 명령어 문서](https://code.claude.com/docs/en/commands)에는 4개의 병렬 검토 에이전트를 사용하는 것으로 명시되어 있음. 버그의 정확성을 확인하는 `/code-review`나 우리 `verify-change`를 대체하는 건 아님.

우리 하네스에서는 불필요한 코드 증가나 중복처럼 확인된 정리 이유가 있을 때만 실행하기로 함. 기존 작업자 수 제한은 최대 2명이고, 내장 스킬의 4개 작업자도 전체 사용량과 동시 실행 수에 포함해야 함. 따라서 현재 기본 정책에서는 그대로 실행하지 않고, 승인된 단일 작업자가 필요한 부분만 정리하거나 생략함. 별도로 작업자 상한을 높이도록 승인받고 예산·도구 조건을 만족할 때만 내장 스킬을 사용할 수 있음. 독립 검수와 필수 테스트 예비 예산은 남겨 둠.

```csharp
enum OptimizationMode { Skip, SingleOwner, ClaudeSimplify }

async Task<bool> OptimizeIfWorthwhile(AgentRun run, AgentEnvironment env,
    WorkflowPolicy policy) {
    if (HasUnresolvedOptimizationIntent(run)) return false; // 재실행 금지, 상태 확인
    if (OptimizationCompletedForImplementationDelta(run)) return true;

    var diff = CollectDiffSnapshot(run);
    if (!CheckWriteScope(diff, run.Brief.WritablePaths, run.Brief.NoTouchPaths))
        return false;
    if (!IsAuthorizedCodeCleanup(run.Brief, diff) ||
        !HasConcreteCleanupOpportunity(diff) ||
        !HasBudgetIncludingVerificationReserve(run, env))
        return true; // 선택 절차이므로 생략 가능

    var mode = CanUseClaudeSimplifyWithinLimits(run, env, policy, requiredWorkers: 4)
        ? OptimizationMode.ClaudeSimplify
        : CanUseSingleOwnerCleanup(run, env, policy)
            ? OptimizationMode.SingleOwner : OptimizationMode.Skip;
    if (mode == OptimizationMode.Skip) return true;

    var intent = PersistOptimizationIntentOnce(run, diff, mode);
    if (!intent.IsFresh) return false;
    var result = await RunAuthorizedScopedCleanup(intent);
    if (!result.IsSuccess || result.IsUncertain) return false;
    if (!CheckWriteScope(CollectDiffSnapshot(run),
        run.Brief.WritablePaths, run.Brief.NoTouchPaths))
        return false;
    SaveOptimizationReceipt(run, result);
    return true; // 성공 여부는 다음 검증 단계에서 따로 확인
}
```

`return true`는 선택적 정리가 끝났거나 필요 없어서 검증 단계로 이동해도 된다는 뜻. 기능 보존과 완료 조건을 통과했다는 뜻은 아님. 기록이 불확실하거나 범위를 벗어난 경우에는 중단하고 확인함. 이전 작업을 되돌리거나 다시 실행하지 않음.

#### 필수 검증과 독립 검수

```csharp
async Task<VerificationResult> VerifyAndReview(AgentRun run, AgentEnvironment env) {
    var diff = CollectDiffSnapshot(run);
    if (!CheckWriteScope(diff, run.Brief.WritablePaths, run.Brief.NoTouchPaths))
        return VerificationResult.Blocked("수정 범위 위반");

    var result = await VerifyChange(run.Brief, diff, env);
    if (!RequiredChecksPassed(result))
        return ClassifyVerificationFailure(result);

    // 변경 파일이 없어도 조사·진단 목표 등 완료 기준을 확인함
    if (RequiresIndependentReview(run.Brief, diff)) {
        var reviewer = SelectAuthorizedDifferentReviewer(diff, env);
        if (reviewer == null) return VerificationResult.Blocked("리뷰어 없음");
        var review = await ReviewDiff(run.Brief, diff, reviewer, env);
        if (review.Status != VerificationStatus.Passed)
            return VerificationResult.FromReview(review);
    }

    if (run.Brief.RequiresDocsSync && !RequiredDocsVerified(run))
        return VerificationResult.NeedsRevision("필수 문서 동기화 미완료");

    return VerificationResult.Passed();
}
```

검증의 완료 기준은 실제 통과 근거임. 실행하지 않은 검사(NotRun)와 필요 없다고 합의된 검사(NotRequired)를 구분함. 무변경 진단도 결과와 근거를 확인해야 하며, 의도하지 않은 수정은 차단함.

### 8. Session Handoff

```csharp
HandoffResult BuildHandoff(AgentRun run, MemoryPolicy policy) {
    var handoff = new HandoffResult();
    foreach (var item in CollectRelevantContext(run)) {
        if (IsSuperseded(item)) {
            handoff.AddHistoricalReference(item);
            continue;
        }

        if (item.IsMandatoryConstraint || item.UserCorrected)
            handoff.Add(item, PreserveMode.ExactQuote);
        else if (item.IsUncertain) {
            handoff.AddUncertainty(item);
            if (item.AffectsNextAction) handoff.AddClarificationQuestion(item);
        }
        else if (item.UserConfirmed && item.AffectsNextAction)
            handoff.Add(item, PreserveMode.ExactQuote);
        else if (CalculateImportance(item, policy) >= policy.SummaryThreshold)
            handoff.Add(item, PreserveMode.Summary);
        else
            handoff.Add(item, PreserveMode.Reference);
    }
    handoff.AddVerifiedEvidenceAndPendingWork(run);
    return handoff;
}
```

맥락은 전부 요약하는 것이 아니라 중요한 사용자 원문, 요약, 참조로 구분함. 중요도는 현재 목표, 사용자 강조, 결정 영향, 재작업 방지에 따라 평가함. 캐시가 생긴다고 모델이 자동 학습하는 것은 아니며 가중치와 정책의 개선은 검증 후 별도로 승인함.

### 9~10. 사용량 감사와 이상 보고

```csharp
decimal? CalculateRecordTotal(UsageRecord row) {
    if (row.InputTokens is null || row.OutputTokens is null) return null;
    return (decimal)row.InputTokens.Value + row.OutputTokens.Value;
}

void RunUsageAudit(AuditRequest request, AgentEnvironment env) {
    try {
        var rows = NormalizeAndDeduplicate(ReadScopedUsageMetadata(request));
        var groups = AggregateComparableMetrics(rows);
        var charts = GenerateComparableCharts(groups);
        var diagnostics = request.IncludeSkillDoctor
            ? ReadSkillDoctorOrUnknown(request, env) : null;
        ReportToUserChat(FormatUsageReport(groups, charts, diagnostics));
        // 미측정은 null, 실제 0과 구분. 정책 자동 변경 금지.
    }
    catch (Exception error) {
        ReportAuditFailure(error);
    }
}

SkillDiagnostics ReadSkillDoctorOrUnknown(AuditRequest request, AgentEnvironment env) {
    if (!env.SupportsClaudeSkillDoctor || !CanReadRequestedSkillScope(request, env) ||
        !CanReadWithoutNewModelCall(request, env))
        return SkillDiagnostics.Unavailable;
    try {
        return ReadScopedSkillDoctorMetrics(request, env);
    }
    catch (Exception error) {
        return SkillDiagnostics.Unmeasured(error);
    }
}

bool HandleAnomaly(AgentRun run, AnomalyEvidence evidence) {
    if (!evidence.IsConfirmed) return false;
    PauseAffectedTask(run);
    PersistReportIntentOnce(run, evidence);
    ReconcileOrSendLocalReport(run, evidence);
    // 외부 발행은 별도 승인 및 수신 기록이 있을 때만 처리
    PublishWithSeparateReceiptIfAuthorized(run, evidence);
    return true; // 영향받은 실행 단계에 그대로 재진입하지 않음
}
```

nullable 타입 `long?`, `decimal?` 등을 사용하면 미측정과 실제 0을 구분할 수 있음. 사용량 보고는 요청받았을 때만 실행하고, 모델의 컨텍스트·캐시·계정 한도를 한 숫자로 합치지 않음. 이상 보고의 전송과 기록은 중복되지 않도록 분리함.

#### 스킬 자체의 비용을 진단하는 `/skill-doctor`

코드를 정리하는 `/simplify`와 달리 `/skill-doctor`는 스킬별 컨텍스트 비용과 사용 빈도를 보여주는 기능임. 현재 [Claude 공식 명령어 문서](https://code.claude.com/docs/en/commands) 기준으로 v2.1.252 이상과 기능 플래그 지원이 필요함. 내 환경에서 실제 사용 가능한지, 출력 형식은 어떤지, 토큰 절감 효과는 어느 정도인지 아직 실행해서 확인한 것은 아님.

`audit-cli-usage`의 별도 읽기 전용 진단으로 연결하되, 사용자 요청으로 스킬 추가·변경 전후를 비교하거나 사용량을 점검할 때만 실행함. 매 작업마다 자동 호출하지 않음. 지원되지 않거나 측정하지 못한 수치는 0이 아니라 미측정으로 보고하고, 동일한 비교 기준의 데이터만 사용함. 채팅 보고서에는 스킬별 비용·사용 빈도, 측정 범위, 개선 후보와 근거를 담음. 낮은 활용도만으로 반드시 필요한 스킬을 없애지는 않음.

스킬 최적화의 결과는 정책 개선 후보로 남기고 사용자가 승인한 경우에만 실제 스킬을 수정하고 재검증함. 다른 에이전트에서는 기존 사용량 분석을 유지하고 Claude 전용 명령어를 억지로 호출하지 않음. 내장 및 엔터프라이즈 스킬은 진단 대상에서 제외되고 원격 제어 세션에서는 사용할 수 없음. 새 모델 호출 없이 기존 진단 자료나 읽기 전용 결과만 사용함. [Claude 스킬 공식 문서](https://code.claude.com/docs/en/skills)도 함께 참고함.

### 11. Harness Manager — 상태 머신

```csharp
async Task Run(UserRequest request, AgentEnvironment env, WorkflowPolicy policy) {
    if (request.IsUsageAudit) {
        RunUsageAudit(request.AuditRequest, env);
        return;
    }

    var run = LoadOrCreateRun(request);
    try {
        if (!ReconcileWorkspaceWhenResuming(run, env)) {
            PauseAndReport(run);
            return;
        }

        while (CanContinue(run)) {
            SaveCheckpoint(run);

            var anomaly = DetectConfirmedAnomaly(run, env);
            if (anomaly != null && HandleAnomaly(run, anomaly)) return;

            switch (run.Phase) {
                case Phase.Brief:
                    run.Brief ??= BuildBrief(request);
                    run.Brief = EvaluateBrief(run.Brief);
                    if (!HandleBriefStateOrWait(run)) return; // Ready일 때만 true
                    run.Phase = Phase.Routing;
                    break;

                case Phase.Routing:
                    var routing = Route(run.Brief, env);
                    if (!routing.IsSuccess) { BlockAndReport(run, routing.FailureReason); return; }
                    run.Route = routing.Plan;
                    run.Phase = Phase.Coordination;
                    break;

                case Phase.Coordination:
                    run.ExecutionPlan = CoordinateSessions(run.Brief, run.Route, env, policy);
                    run.Phase = Phase.Execution;
                    break;

                case Phase.Execution:
                    if (!ValidateCurrentReferences(run.Brief, env)) {
                        if (!HasNewReferenceEvidence(run)) { BlockAndReport(run); return; }
                        InvalidateRouteAndPlan(run);
                        MarkContextMissing(run);
                        run.Phase = Phase.Brief;
                        break;
                    }
                    if (NeedsUnpreparedCleanup(run)) { run.Phase = Phase.Cleanup; break; }
                    if (NeedsNewFailureDiagnosis(run)) { run.Phase = Phase.Debugging; break; }

                    var execution = await ExecuteTasks(run, env);
                    if (execution == ExecutionStatus.NeedsDiagnosis) {
                        run.Phase = Phase.Debugging;
                        break;
                    }
                    if (execution != ExecutionStatus.Completed) { PauseAndReport(run); return; }
                    if (!await OptimizeIfWorthwhile(run, env, policy)) {
                        SaveCheckpoint(run);
                        PauseAndReport(run);
                        return;
                    }
                    run.Phase = Phase.Verification;
                    break;

                case Phase.Debugging:
                    var diagnosis = DebugReproduce(run);
                    if (IsDiagnosisOnly(run.Brief)) { run.Phase = Phase.Verification; break; }
                    if (!PrepareAuthorizedFixWithinLimit(run, diagnosis, policy)) {
                        BlockAndReport(run);
                        return;
                    }
                    InvalidateRouteAndPlan(run);
                    run.Phase = Phase.Brief;
                    break;

                case Phase.Cleanup:
                    var cleanup = RetiredWorkCleanup(run);
                    if (!cleanup.IsApproved) { RecordQuestionAndWait(run); return; }
                    PrepareAndConsumeCleanupPlanOnce(run, cleanup);
                    run.Phase = Phase.Execution;
                    break;

                case Phase.Verification:
                    var verification = await VerifyAndReview(run, env);
                    SaveVerificationResult(run, verification);
                    if (verification.Status == VerificationStatus.NeedsRevision &&
                        PrepareAuthorizedDeltaWithinSameFixLimit(run, verification, policy)) {
                        InvalidateRouteAndPlan(run);
                        run.Phase = Phase.Brief;
                        break;
                    }
                    if (verification.Status != VerificationStatus.Passed) {
                        BlockAndReport(run);
                        return;
                    }
                    run.Phase = Phase.Handoff;
                    break;

                case Phase.Handoff:
                    var handoff = BuildHandoff(run, LoadMemoryPolicy());
                    SaveHandoff(run, handoff);
                    if (handoff.HasClarificationQuestions) {
                        ReportVerifiedWorkAndWaitForFollowUp(run, handoff);
                        return;
                    }
                    if (!handoff.IsReady) { PauseAndReport(run); return; }
                    run.Phase = Phase.Finished;
                    break;

                case Phase.Finished:
                    MarkCompleted(run);
                    SaveCheckpoint(run);
                    ReportCompletionToUser(run);
                    return;
            }
        }
        PauseAndReport(run);
    }
    catch (Exception error) {
        MarkInterrupted(run, error);
        SaveCheckpoint(run);
        PauseAndReport(run);
    }
}
```

while은 작업을 진행할 수 있는 동안 반복하는 곳이며 switch는 현재 단계에 해당하는 처리만 실행함. break는 switch를 빠져나와 다음 반복에서 갱신된 Phase를 처리함. return은 Run 자체에서 빠져나가는 것임. 답변을 기다리는 경우 계속 루프를 돌리는 게 아니라 질문 ID와 체크포인트를 남기고 종료함. 사용자 답변을 받았을 때 작업 ID·승인·현재 상태를 재확인하여 같은 작업을 재개함.

예외를 catch했다고 해서 작업이 완성되었다는 뜻은 아님. 현재 상태를 저장하고 이전 실행의 결과가 불확실하면 먼저 확인해야 함. 수정 재시도는 진단·검증 경로에서 같은 한도를 공유함.

### 12. 이벤트 기반 실행과 중복 방지

```csharp
async Task<ExecutionStatus> ExecuteTasks(AgentRun run, AgentEnvironment env) {
    while (HasPendingOrRunningTasks(run) && CanContinue(run)) {
        foreach (var task in GetReadyTasks(run.ExecutionPlan)) {
            if (!HasWorkerSlot(run) || !CanDispatch(task, env)) continue;
            var intent = PersistDispatchIntentOnce(run, BuildTaskPacket(task, run.Brief));
            if (!intent.IsFresh) return ExecutionStatus.Paused;

            var receipt = DispatchAuthorizedWorker(intent);
            if (receipt.IsUncertain) return ExecutionStatus.Paused;
            SaveDispatchReceipt(run, receipt);
        }

        if (!HasRunningTasks(run) && HasPendingTasks(run))
            return ExecutionStatus.Blocked;

        var taskEvent = await WaitForTaskEvent(run);
        // 작업 ID + 시도 ID + 결과 해시, 이벤트 적용과 결과 및 알림 의도를 원자적으로 기록
        CommitEventResultAndNotificationIntentOnce(run, taskEvent);
        if (RequiresFailureDiagnosis(taskEvent)) {
            await PauseOrDrainAffectedWorkers(run);
            return ExecutionStatus.NeedsDiagnosis;
        }
        DeliverPendingNotificationsWithReceipts(run);
    }

    return AllRequiredTasksSucceeded(run)
        ? ExecutionStatus.Completed : ExecutionStatus.Paused;
}
```

async/await는 작업 결과가 도착하기를 비동기로 기다리는 구성을 표현할 때 유용함. await 자체가 무조건 별도 스레드를 생성하거나 병렬 작업을 시작한다는 뜻은 아님.

중복 요청과 실패 후 재호출이 가장 위험한 구간임. 먼저 전송 의도를 기록하고 응답을 확인함. 작업 완료 이벤트와 결과 참조, 알림 의도는 함께 저장함. 네트워크 요청 자체와 로컬 저장이 완전히 원자적이라는 뜻은 아니므로, 외부 실행·알림 수신이 불확실할 때는 재조회와 중복 방지 ID를 활용하고 확인 전 재실행하지 않음.

## 문법 복습표

| 문법 | 역할 | 설계에서 사용한 위치 |
| --- | --- | --- |
| enum | 이름 있는 유한 상태 | BriefStatus, Phase, CheckOutcome |
| class / record | 상태 객체 / 데이터 묶음 | TaskBrief, TaskPacket |
| if / else if / else | 우선순위가 있는 조건 | 승인 여부, 현재 참조 검사 |
| switch expression | 값 매핑 | 작업 유형 → 기본 모델 역할 |
| switch statement | 상태별 처리 | Harness Manager |
| while | 지속 조건이 참인 동안 반복 | 상태 머신, 실행 대기 |
| foreach / continue | 컬렉션 순회 / 이번 순회 건너뛰기 | 참조·워커 선택 |
| break / return | 가장 가까운 반복문·switch 탈출 / 함수 종료 | 단계 전환과 대기 |
| var / ?: / ??= | 타입 추론 / 조건식 / null일 때 초기화 | 모델·추론 강도·브리프 |
| async / await / Task | 비동기 처리 | 워커 이벤트, 검증 |
| try / catch | 예외 처리 | 중단 상태 및 체크포인트 |
| nullable / is null | 결측치 구분 | 사용량 기록 |
| LINQ FirstOrDefault | 조건에 맞는 첫 요소 탐색 | 현행 문서 인덱스 |
| #region | 코드 영역 접기 | 책임별 코드 구획 |

## 나중에 직접 해볼 연습

1. 순수 C# 콘솔 프로젝트에서 enum과 switch로 Task Brief의 상태 전이를 구현해 보기.
2. 승인 필요, 참고 문서 없음, 의도 확정 세 가지 입력을 바꾸면서 Ready가 되는 조건을 확인하기.
3. 작업 배열에서 동일한 WritablePaths가 있는 두 작업은 병렬 배정하지 않도록 검사하기.
4. 작업 ID와 AttemptId가 같은 결과를 두 번 받는 테스트를 만들고 한 번만 반영되도록 해 보기.
5. Token 값이 null인 항목과 0인 항목을 각각 입력해서 보고 결과가 구분되는지 확인하기.
6. 작업자 상한을 2명/4명으로 바꾸고 검증 예비 예산이나 실행 가능 여부도 달리 설정해서 `/simplify`, 단일 작업자 정리, 생략으로 분기되는지 확인하기.
7. `/skill-doctor`를 사용할 수 있는 경우와 없는 경우를 모의 입력하고, 진단 결과는 출력만 되며 스킬이나 정책이 자동으로 바뀌지 않는지 확인하기.

이 구조는 객체지향 언어로 절차를 설계한 것처럼 보였지만 결국 상태 머신과 책임 분리의 조합임. C#이 아닌 PowerShell, Python 등으로도 구현할 수 있음. 문서에서 전체 흐름을 이해하는 것과 실제 실행 환경에서 테스트를 거쳐 검증하는 일은 구분해서 공부할 필요가 있음.
