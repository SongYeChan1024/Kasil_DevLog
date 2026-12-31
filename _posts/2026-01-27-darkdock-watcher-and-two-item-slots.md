---
title: "260127_일일개발일지_DarkDock 감시자 샘플과 두 칸 아이템 획득 구조"
date: 2026-01-27 16:46:34 +0900
categories: [개발일지, DarkDock, 팀 프로젝트]
tags: ["DarkDock","Unity","아이템","레벨 디자인","감시자","테스트 씬"]
---

> 2026년 12월 30일, 공개 Git 이력과 보존 자료로 해당 날짜의 작업을 다시 구성한 기록임. 당시의 일기 원문이나 새로 실행한 테스트 결과가 아님.

레벨 디자인에 사용할 샘플 맵과 감시자 임시 구현을 먼저 작업함. 아이템 쪽에서는 기획서에 있던 세 종류의 아이템을 넣고, 두 칸이 다 찼을 때 새 아이템을 주우면 기존 아이템을 떨어뜨리는 흐름을 만들기 시작함.

## 감시자 샘플

- `WatcherCTRL.cs`와 `SampleScene`을 추가·수정한 커밋에서 감시자 머리가 플레이어 태그를 찾고 따라가는 임시 구조를 확인함. 감지했을 때 경보음을 재생하고 적 프리팹을 호출하는 분기도 들어가 있음.
- 이 시점의 감시자는 양산·최종 튜닝 전 샘플 구현으로 보는 편이 정확함.

## 아이템 두 칸

- `PlayerItemTrigger.cs`에서 비어 있는 칸을 먼저 채우고, 모두 찼을 때 선택된 칸 기준으로 기존 아이템을 떨어뜨리는 처리가 확인됨.
- `ItemPickUpTrigger.cs`에서는 플레이어가 획득 범위에 있어야 하고 획득 입력을 처리하는 조건을 분리함.
- 마지막에는 작업 내용을 아이템 테스트 씬으로 옮김.

아이템 성능 자체보다 획득 → 선택 → 교체가 먼저 정리된 단계임. 실제 최종 조작과 동일한지는 이 날짜의 원본 영상이 없어서 단정하지 않음.

_당일 작업 화면 첨부 없음. 확인되지 않은 스크린샷을 대체 생성하지 않음._

## 작업 근거

- 원본 저장소: [Jin-o12/Project_TwoSlot](https://github.com/Jin-o12/Project_TwoSlot) — 송예찬 작성자의 비병합 커밋만 해당 날짜에 묶음.
- [f495d36](https://github.com/Jin-o12/Project_TwoSlot/commit/f495d366191933ace6dc9665336fd436a6ffbd2c) (10:48:41 KST) — 맵 레벨디자인에 쓰일 샘플용 맵과 감시자 임시 구현
- [4a8811f](https://github.com/Jin-o12/Project_TwoSlot/commit/4a8811fd1fca40b159a5419f17c38bf82bbb98ae) (12:21:54 KST) — 아이템 기획서에 올려져있는 세가지
- [e4e07b6](https://github.com/Jin-o12/Project_TwoSlot/commit/e4e07b637cdc2df60ca5ad27868adfc1be11ec0b) (13:29:52 KST) — 아이템 기획서에 올려져 있는 세가지 아이템
- [989edfe](https://github.com/Jin-o12/Project_TwoSlot/commit/989edfe139f858b15133f297f3c966b150d299a8) (16:35:39 KST) — 세가지 아이템을 줍고 칸이 다차면 떨어뜨리는 것 구현
- [3f4d79c](https://github.com/Jin-o12/Project_TwoSlot/commit/3f4d79c53df20d716fe05b1eb982f175ec38365e) (16:46:34 KST) — 세가지 아이템을 줍고 칸이 다차면 떨어뜨리는것 구현
