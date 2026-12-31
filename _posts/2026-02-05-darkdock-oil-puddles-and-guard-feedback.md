---
title: "260205_일일개발일지_DarkDock 경비견 피격음과 매복 적 오일 웅덩이 구현"
date: 2026-02-05 22:21:42 +0900
categories: [개발일지, DarkDock, 팀 프로젝트]
tags: ["DarkDock","Unity","Enemy AI","오일 웅덩이","피격 피드백","레벨 디자인"]
---

> 2026년 12월 30일, 공개 Git 이력과 보존 자료로 해당 날짜의 작업을 다시 구성한 기록임. 당시의 일기 원문이나 새로 실행한 테스트 결과가 아님.

시야와 적 배치를 정리한 뒤, 게임 중 보이고 들리는 피드백을 연결하는 작업을 진행함. 레벨 1·2 아이템 상자와 경비견 애니메이션을 수정하고, 적 피격 사운드 및 매복 적의 오일 효과를 이어 붙인 기록이 있음.

## 적과 레벨 피드백

- 레벨 1·2의 아이템 상자 설정과 경비견 애니메이션을 수정함. 경비견 제어 쪽에서는 추적 진입 및 가속 처리와 기존 공격·피격 상태의 우선순위를 다루는 변경이 남아 있음.
- `EnemyHealth.cs`에 피격 사운드 재생 및 참조 확인 분기를 추가함.
- `AmbushPlantOilDripper.cs`가 오일 방울 프리팹을 생성하고, `OilDrop.cs`가 접촉에 따라 웅덩이를 만드는 구조를 연결함. 생성 시점과 접촉 후 효과의 책임을 나눔.
- 작성자 커밋에는 스테이지 2 에너미 배치를 다시 확인하고 플레이어 체력 소모 시 효과를 연결했다는 기록도 있음. `PlayerHealth.cs`와 `LowHealthVignette.cs`가 해당 변경에 포함됨.

오일 방울과 웅덩이 생성은 이 날짜의 변경으로 확인되지만, 이후 2월 7일에 오일드랍 문제를 다시 수정함. 따라서 이때부터 완전히 안정적이었다고 쓰지 않음. 당시 원본 플레이 캡처는 확보하지 못함.

_당일 작업 화면 첨부 없음. 확인되지 않은 스크린샷을 대체 생성하지 않음._

## 작업 근거

- 원본 저장소: [Jin-o12/Project_TwoSlot](https://github.com/Jin-o12/Project_TwoSlot) — 송예찬 작성자의 비병합 커밋만 해당 날짜에 묶음.
- [85279bd](https://github.com/Jin-o12/Project_TwoSlot/commit/85279bd2079d40fc29f16ea47b6bf76c91a96097) (11:29:35 KST) — 1, 2스테이지 아이템박스 설정 완료
- [245f482](https://github.com/Jin-o12/Project_TwoSlot/commit/245f48296d2937e4d1e9c407b29599b06dc89517) (12:15:20 KST) — 경비견 애니메이션 수정 완료
- [4b55344](https://github.com/Jin-o12/Project_TwoSlot/commit/4b55344ded0e10ce344edd1ae31f3ed40abfb369) (13:32:24 KST) — 에너미 피격 사운드 구현 완료
- [309596c](https://github.com/Jin-o12/Project_TwoSlot/commit/309596cbee8e5d21db64b7e4209e5558c90b37f2) (22:21:42 KST) — 파리지옥 기름 방울과 웅덩이 생성 완료
