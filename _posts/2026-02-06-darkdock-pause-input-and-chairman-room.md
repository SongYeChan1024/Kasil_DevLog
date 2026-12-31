---
title: "260206_일일개발일지_DarkDock 일시정지 입력 차단과 회장실 작업"
date: 2026-02-06 19:13:03 +0900
categories: [개발일지, DarkDock, 팀 프로젝트]
tags: ["DarkDock","Unity","일시정지","입력 처리","Animator","레벨 디자인"]
---

> 2026년 12월 30일, 공개 Git 이력과 보존 자료로 해당 날짜의 작업을 다시 구성한 기록임. 당시의 일기 원문이나 새로 실행한 테스트 결과가 아님.

게임의 공통 상태가 일시정지로 바뀌었는데도 아이템이나 슬롯 입력이 이어지는 문제를 수정하는 작업이 있었음. 오일 웅덩이 콜라이더와 조명 아이템 사용, 플레이어 이동·에임 애니메이션, 회장실 구성도 함께 정리됨.

## 일시정지 시 입력

- `PlayerPotionUse.cs`, `PlayerFlareGunUse.cs`, `PlayerNoiseBombUse.cs`, `PlayerItemTrigger.cs` 등에서 일시정지 상태라면 입력 처리를 먼저 중단하도록 공통 조건을 추가함.
- 관련된 `GamePauseManager.cs`도 변경 범위에 포함됨. UI 표시만 멈추는 것과 실제 상호작용을 막는 것은 다른 책임이라는 점이 코드 수정에서 드러남.

## 나머지 작업

- 오일 웅덩이의 메시 콜라이더를 비활성화한 커밋이 있음. 웅덩이 전체 기능을 없앤 것은 아닌지, 당시 실제 접촉 판정은 추가 실행 없이는 단정하지 않음.
- 조명 아이템 사용 세기를 조정하고 플레이어 이동·에임으로 애니메이션이 어색했던 현상을 수정했다는 기록이 있음.
- 회장실 구현을 마쳤다는 별도 커밋도 확인함. 팀 공통 플레이어·애니메이션의 기반 모두를 내가 제작했다는 뜻은 아님.

![이동 방향과 무관하게 마우스를 바라보는 플레이어의 공개 시연 화면](/assets/img/uploads/darkdock-retrospective-play-frame-35.png)
_공개 포트폴리오 시연 GIF에서 추출한 프레임으로 이동·에임 조작의 후속 시각 참고임. 2월 6일의 실제 일시정지 버그 재현/수정 결과를 촬영한 화면은 아님._

당시 커밋에는 일시정지 문제 두 건을 해결했다고 남아 있으며 현시점 재실행 검증은 하지 않음.

## 작업 근거

- 원본 저장소: [Jin-o12/Project_TwoSlot](https://github.com/Jin-o12/Project_TwoSlot) — 송예찬 작성자의 비병합 커밋만 해당 날짜에 묶음.
- [f017da2](https://github.com/Jin-o12/Project_TwoSlot/commit/f017da2b9fc02e4e71d88fd7bdf1925cc02004f2) (10:54:38 KST) — 기름 웅덩이 매쉬 콜라이더 비활성화
- [a75e981](https://github.com/Jin-o12/Project_TwoSlot/commit/a75e9811cfc395f98a06096839144db7915ae453) (16:22:57 KST) — 일시 정지에서의 문제 2건 해결 완료 그후 플레어건 발사강도 조정 완료
- [0f9b614](https://github.com/Jin-o12/Project_TwoSlot/commit/0f9b6143cac108471448fc795b38e233019d2004) (19:13:03 KST) — 회장실 구현 완료
