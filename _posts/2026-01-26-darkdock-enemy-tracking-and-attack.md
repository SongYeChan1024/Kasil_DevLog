---
title: "260126_일일개발일지_DarkDock 경비견 추적과 매복 적 공격을 사이드스크롤에 연결"
date: 2026-01-26 19:13:16 +0900
categories: [개발일지, DarkDock, 팀 프로젝트]
tags: ["DarkDock","Unity","Enemy AI","Animator","추적","테스트 씬"]
---

> 2026년 12월 30일, 공개 Git 이력과 보존 자료로 해당 날짜의 작업을 다시 구성한 기록임. 당시의 일기 원문이나 새로 실행한 테스트 결과가 아님.

사이드스크롤 구조에 맞게 적이 이동하고 플레이어를 추적하는 부분부터 수정함. 이후 경비견의 공격 판정 및 애니메이션, 매복 적의 감지 후 공격을 연결하는 작업이 이어졌음.

## 오늘 남아 있는 변경

- `Enemy Ctrl.cs`의 추적·공격 상태를 정리하고 `PlayTestScene`에 반영함. 피격 준비 상태에서는 이동과 공격을 중복 처리하지 않도록 분기를 두고, 공격 가능 거리 및 공격 재사용 시간 조건이 기록되어 있음.
- `CeilingEnemyCTRL.cs`에서 감지 이후 공격을 시작하는 조건과 투사체 프리팹 연결이 추가됨. 실제 배치로 확인하는 부분과 스크립트 동작을 분리해 파악할 수 있는 테스트씬을 함께 수정함.
- 중간에 경비견 추적 후 공격 애니메이션 관련 변경 하나를 되돌린 뒤 같은 날 다시 작업한 이력이 있음. 커밋 개수가 전부 별도 기능 완성이라는 뜻은 아님.

## 확인 범위

적 추적·공격·피격 상태가 어떻게 연결되는지 코드 변경에서 확인할 수 있음. 그날 각 상태가 플레이 중 완벽히 통과했는지 보여 주는 실행 영상이나 QA 기록은 확보하지 못함.

![지하 공간에서 손전등을 비추는 DarkDock 공개 시연의 한 프레임](/assets/img/uploads/darkdock-retrospective-play-frame-0.png)
_공개 포트폴리오에 보관된 후속 시연 GIF에서 추출한 프레임. 1월 26일 촬영본이나 적 공격 검증 영상이 아니라 2.5D 시야와 조작 분위기를 보여 주는 참고 화면임._

## 작업 근거

- 원본 저장소: [Jin-o12/Project_TwoSlot](https://github.com/Jin-o12/Project_TwoSlot) — 송예찬 작성자의 비병합 커밋만 해당 날짜에 묶음.
- [5d8a224](https://github.com/Jin-o12/Project_TwoSlot/commit/5d8a224d3b529cf2a882f950588318008f3cacaf) (11:46:18 KST) — 적 추적 사항 사이드 스크롤에 맞게 수정
- [cc6c53d](https://github.com/Jin-o12/Project_TwoSlot/commit/cc6c53dd89890a83b9b35370a0507734e8710045) (17:17:50 KST) — 경비견 추적후 공격 애니메이션
- [695a30e](https://github.com/Jin-o12/Project_TwoSlot/commit/695a30ed5885eb5c4c93f9fe925e6b9d8aaf9853) (17:19:10 KST) — 경비견 추적후 공격 애니메이션
- [b940aa4](https://github.com/Jin-o12/Project_TwoSlot/commit/b940aa42ff78cde10e72ba33d65790af64e9ab19) (17:48:33 KST) — Revert "경비견 추적후 공격 애니메이션"
- [bda5a36](https://github.com/Jin-o12/Project_TwoSlot/commit/bda5a36acfabc31318d4daebe9ac5e04a3c9dc10) (19:13:16 KST) — 경비견 추적후 공격 애니메이션과 개미지옥 에너미 플레이어 감지후 투사체 사출
