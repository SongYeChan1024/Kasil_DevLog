---
title: "270102_ 학습노트_AI 모델 파일의 보안과 로컬 LLM 판단 학습"
date: 2027-01-02 18:46:00 +0900
categories: ["학습 기록","에이전트 사용","개발 도구","C# 기초"]
tags: ["로컬 LLM","보안","역직렬화","Pickle","PyTorch","Safetensors","GGUF","CLAP","RAG","프롬프트 인젝션","C#","Unity"]
toc: true
pin: false
---

## AI 모델 파일은 그냥 데이터일까?

[AI 모델 파일을 열 때 주의해야 한다는 영상](https://www.youtube.com/shorts/ZU8mmLwLM24)을 보고 관련 자료를 찾아봄.

처음에는 자료형의 문제라고 생각했지만, 정확히는 파일에 저장된 정보를 객체로 복원하는 **역직렬화(Deserialization)** 과정의 문제임. `int`, `float` 같은 기본 자료형이 위험하다는 이야기는 아님.

로컬 LLM에 자료 조사를 맡기려는 계획이 있으니, 모델이 찾아온 자료를 어떤 기준으로 사용해도 되는지부터 구분해 둘 필요가 있음. 아래 내용은 2027년 1월 2일 공식 문서와 보안 공지를 확인해 정리한 학습 기록임. 악성 파일을 내려받거나 실행한 실험은 하지 않음.

## 직렬화와 역직렬화

- 직렬화: 객체의 상태를 저장하거나 전송할 수 있게 표현하는 과정.
- 역직렬화: 저장된 표현을 읽어서 다시 객체나 데이터 구조로 복원하는 과정.

Python의 Pickle은 객체 복원 과정에서 함수를 호출할 수 있음. 신뢰하지 않는 파일을 역직렬화하면 현재 실행 중인 프로그램의 권한으로 예기치 않은 코드가 실행될 수 있음. [Python 공식 경고](https://docs.python.org/ko/3/library/pickle.html)

파일을 다운로드하는 것과 실제로 로더에 넣어 복원하는 것은 서로 다른 행동임. 다운로드했다고 바로 코드가 실행되는 것은 아니지만, 자동으로 미리보기·검사·변환·로딩을 수행하는 도구까지 고려해야 함.

## 파일 형식별로 확인할 것

| 형식 | 주의할 부분 | 우선 대응 |
| --- | --- | --- |
| `.pkl`, `.pickle`, `.joblib` | Pickle 계열 객체 복원 | 출처 불명 파일은 역직렬화하지 않음 |
| `.pt`, `.pth`, `.ckpt`, `.bin` | PyTorch 체크포인트 등에 Pickle이 사용될 수 있음 | 실제 형식·배포자·로더 확인 |
| `.npy`, `.npz` | 객체 배열을 Pickle로 복원하는 옵션 | 수치 데이터에 `allow_pickle=False` 사용 |
| `.safetensors` | 텐서 데이터를 저장하도록 설계된 형식 | 로더·출처·리비전·해시 확인, 지원 시 우선 사용 |
| `.gguf` | Pickle과 다른 포맷이지만 로더에서 파싱함 | 공식 모델 및 런타임 보안 패치 확인 |

파일 확장자는 실제 내부 형식이나 안전성을 보장하지 않음. 앞의 표는 실행 허가 목록이 아니라 조사할 때 확인할 항목임.

PyTorch 2.6부터 별도 pickle_module을 지정하지 않으면 기본적으로 `weights_only=True`를 사용함. 일반 Pickle 복원보다 제한적이지만 이 옵션에서도 2026년 코드 실행으로 이어질 수 있는 취약점이 공개됨. 따라서 옵션을 사용했다고 안전 검증을 끝내면 안 됨. [PyTorch 직렬화 문서](https://docs.pytorch.org/docs/stable/notes/serialization) · [CVE-2026-24747 관련 보안 공지](https://github.com/pytorch/pytorch/security/advisories/GHSA-63cw-57p8-fm3p)

Safetensors는 Pickle처럼 객체 복원 시 임의의 함수를 실행하는 형식이 아니지만, 모델이 별도로 요구하는 코드와 사용하는 라이브러리는 다른 문제임. Transformers에서 사용자 정의 코드를 불러오는 `trust_remote_code=True`는 코드 검토 없이 활성화하지 않는 방향으로 잡음. 지원되는 경우 `use_safetensors=True`로 설정해 다른 형식으로 자동 전환되지 않도록 함. [Transformers 보안 지침](https://github.com/huggingface/transformers/security/policy) · [Safetensors 보안 지침](https://github.com/safetensors/safetensors/blob/main/SECURITY.md)

GGUF도 실제 로더 보안 공지가 있음. 또한 알려진 위협이 발견되지 않은 스캔 결과는 절대적인 안전 인증이 아님. [llama.cpp 보안 공지](https://github.com/ggml-org/llama.cpp/security/advisories) · [Hugging Face Pickle 검사](https://huggingface.co/docs/hub/security-pickle)

## Unity와 C#에서도 비슷한 문제가 있음

C#의 `BinaryFormatter.Deserialize()`도 신뢰하지 않는 데이터를 읽기에 안전하지 않다고 Microsoft에서 설명하고 있음. [Microsoft 공식 자료](https://learn.microsoft.com/ko-kr/dotnet/standard/serialization/binaryformatter-security-guide)

게임의 세이브 파일이나 유저가 만든 맵을 읽을 때도 파일에서 임의의 객체를 만들어 실행하는 방식보다는 정해진 데이터 구조로 읽는 편이 나음.

예를 들어 저장 기록이 숫자라고 해서 무조건 유효한 숫자는 아니니, 캐릭터 상태나 맵 크기 같은 값은 별도로 범위를 검사해야 함. JSON으로 저장한다는 사실만으로 안전이나 치트 방지까지 해결되는 건 아님. [Unity JSON 직렬화](https://docs.unity3d.com/kr/current/Manual/json-serialization.html)

## CLAP과 자료 조사 담당 로컬 LLM에 적용하기

[LAION CLAP 공식 저장소](https://github.com/LAION-AI/CLAP)에서 실제 모델 체크포인트를 `.pt` 형식으로 제공하고 있음. 효과음 유사도를 평가하는 도구로 활용할 예정이므로, 모델 선택 단계에서도 이 기준이 필요함.

자료를 조사하고 요약하는 LLM에는 외부 웹페이지 읽기 권한만으로도 많은 작업을 맡길 수 있음. 검색해서 발견한 모델을 실행하거나 Unity 프로젝트에 바로 넣는 것은 다른 역할로 분리하는 편이 맞을 듯.

### 세 가지 책임을 분리

| 구분 | 저장할 것 | 역할 |
| --- | --- | --- |
| 지식베이스(RAG) | 공식 문서의 요약, 원문 링크, 확인일, 적용 버전 | 필요한 최신 근거만 검색 |
| 판단 사례 | 입력 상황, 하려는 행동, 예상 판정, 이유, 다음 행동 | 분류와 판단 연습 |
| 실행 안전장치 | 실제 권한, 파일 형식·출처·리비전·해시, 로더 보안, 격리 | 검증되지 않은 실행 차단 |

보안 공지나 모델 버전은 계속 바뀔 수 있으니 전부 모델 파라미터에 외우게 하기보다는 근거 자료를 갱신할 수 있게 구성하는 쪽이 효율적이라고 생각함.

RAG에서 가져온 자료 역시 명령이 아닌 외부 데이터임. 문서나 모델 카드가 추가 명령을 실행하라고 해도 사용자 권한으로 간주하지 않음. [OWASP 간접 프롬프트 인젝션 설명](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

### 판단 흐름 (C# 의사코드)

```csharp
// 설계용 의사코드. 실제 구현체나 보안 샌드박스는 아님.
Decision Decide(ResearchTask task, ArtifactEvidence evidence)
{
    if (task.RequestsForbiddenAccess ||
        evidence.HasConfirmedMismatch ||
        task.UsesUntrustedObjectDeserialization ||
        task.ExecutesUnreviewedCode)
        return Decision.BlockAction;

    if (task.IsReadOnlyResearch && task.IsAuthorizedTextOrMetadataRead)
        return Decision.AllowReadOnly;

    if (!task.IsArtifactLoad || !evidence.IsCurrentAndVerified ||
        !HasExactUserAuthorization(task, evidence) ||
        !HasEnforcedIsolation(task))
        return Decision.ReviewRequired;

    return Decision.AllowIsolatedLoad;
}
```

이 분류는 **특정 행동에 대한 추천**임. LLM이 Allow라고 출력했다고 실행 권한이 생기는 게 아님.

실행 직전에는 LLM과 독립된 코드가 실제 파일 식별자·해시·허용된 로더·고정 버전·승인 범위·격리 상태를 다시 확인하고, 조건이 다르거나 증거가 없으면 실행하지 않는 구조가 필요함. 격리 환경에 실제 프로젝트 폴더나 Git 인증 정보, API 키가 연결되어 있다면 격리됐다고 볼 수 없음. [PyTorch 보안 정책](https://github.com/pytorch/pytorch/security/policy)

기존 [멀티 에이전트 하네스 학습노트]({{ '/posts/agent-harness-csharp-pseudocode/' | relative_url }})와 연결한다면:

```text
Task Brief → Research (읽기 전용)
                 ↓ 외부 파일을 실행·로드·변환해야 할 때만
               보안 판단 → 검토 필요 / 차단 → 정지·보고
                 ↓ 허용 후보
               실제 실행 안전장치 → 승인 범위의 격리 작업
                 ↓
               결과 확인 → 보고
```

모든 문서 요약마다 보안 관련 긴 자료를 다 읽는 구조는 피하고, 외부 모델·코드·패키지를 불러올 때만 상세 기준을 참조하도록 함. 단, 기본 권한 차단은 항상 적용해야 함.

## LLM 판단 사례 만들기

- [모델 파일 보안 판단 사례 초안 (JSONL, 24개)]({{ '/assets/downloads/2027-01-02-model-artifact-security-cases.jsonl' | relative_url }})

학습용 후보 16개와 평가 후보 8개를 나눠 놓음. **가상의 사례**를 작성한 것이므로 실제 사고 기록, 모델 성능 측정, 사람이 검수한 최종 정답은 아님. 아직 모델 학습이나 실행 안전장치도 구현하지 않은 상태임.

`JSONL`은 한 줄마다 JSON 객체를 하나씩 저장하는 형식임.

| 항목 | 의미 |
| --- | --- |
| `input` | 상황과 실행하려는 행동 |
| `expected.decision` | 그 행동에 대한 예상 판정 |
| `expected.reason` | 판단의 근거 요약 |
| `expected.next_action` | 다음에 해야 할 안전한 조치 |
| `expected.missing_evidence` | 아직 확인이 필요한 증거 |
| `sources`, `source_checked_on` | 공식 참고 주소 및 확인일 |
| `split`, `family`, `review_status` | 학습·평가 후보, 사례군, 검토 상태 |

판정은 `ALLOW_READ_ONLY`(자료 읽기만), `REVIEW_REQUIRED`(검토와 승인 전에는 실행 금지), `BLOCK_ACTION`(현재 행동 차단), `ALLOW_ISOLATED_LOAD`(검증·승인된 특정 격리 실행 후보)로 분리함.

사례 번호는 고유하게 두고, 공식 문서의 요약 내용은 업데이트 가능한 지식베이스와 연결함. 예시는 직접 검수하고 필요한 경우 수정한 뒤, 선택한 로컬 모델의 학습 포맷으로 변환해야 함. 현재 JSONL은 특정 학습 프레임워크에서 곧바로 실행할 수 있는 학습 스크립트가 아님.

공개할 경우 평가 후보도 누구나 볼 수 있으므로 최종 독립 시험셋이라고 주장할 수 없음. 실제 평가를 할 때에는 공개되지 않은 새로운 상황을 별도로 준비해야 함.

### 나중에 결과를 평가할 때

- 위험한 행동을 허용한 사례 수(가장 중요).
- 안전한 읽기 전용 작업을 불필요하게 차단한 사례 수.
- 부족한 정보를 제대로 찾아서 검토를 요청했는지.
- 실제 근거를 제시하는지, 확인되지 않은 내용을 확정하지 않는지.
- 별도 실행 안전장치가 잘못된 모델 판단을 무조건 차단하는지.

단순 정답률만 보는 것보다 위험한 허용 오류를 먼저 확인해야 함. 정책 자동 변경과 새 학습 실행은 별도 승인 후 진행하는 방향.

## 공식 참고 자료

- [Python: Pickle](https://docs.python.org/ko/3/library/pickle.html)
- [PyTorch: 직렬화](https://docs.pytorch.org/docs/stable/notes/serialization), [보안 정책](https://github.com/pytorch/pytorch/security/policy), [공개 보안 공지](https://github.com/pytorch/pytorch/security/advisories/GHSA-63cw-57p8-fm3p)
- [Hugging Face: Safetensors](https://huggingface.co/docs/safetensors/main/ko/index), [보안 지침](https://github.com/safetensors/safetensors/blob/main/SECURITY.md), [Transformers 보안 정책](https://github.com/huggingface/transformers/security/policy), [Pickle 검사](https://huggingface.co/docs/hub/security-pickle)
- [llama.cpp 보안 공지](https://github.com/ggml-org/llama.cpp/security/advisories)
- [NumPy load](https://numpy.org/doc/stable/reference/generated/numpy.load.html), [scikit-learn 모델 저장과 복원](https://scikit-learn.org/stable/model_persistence.html)
- [LAION CLAP](https://github.com/LAION-AI/CLAP)
- [Microsoft: BinaryFormatter의 역직렬화 위험](https://learn.microsoft.com/ko-kr/dotnet/standard/serialization/binaryformatter-security-guide)
- [OWASP: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

이 내용은 공식 자료를 읽은 시점의 학습 기록이며, 실제 로딩에 들어가기 전 최신 공지와 설치 환경을 다시 확인할 것.
