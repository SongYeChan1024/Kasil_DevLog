---
title: "260528_ 학습노트_눈 피하기 2D 게임 기획과 Firebase"
date: 2026-05-28 12:00:00 +0900
categories: ["수업 노트","게임 기획","눈 피하기 2D 실습","학습 기록","Elice","Unity 게임플레이","Unity 데이터·서버","게임 기획 방법론","Unity"]
tags: ["Notion 이전","게임 기획","눈 피하기 2D 실습","Unity 게임플레이","Unity 데이터·서버","게임 기획 방법론","Firebase","2D","체력","게임 오버","Elice","Unity"]
excerpt: "가로로 이동하며 눈을 피하는 2D 게임의 체력·피격·게임 오버 규칙과 Firebase 데이터 저장 항목을 정리했다."
description: "가로로 이동하며 눈을 피하는 2D 게임의 체력·피격·게임 오버 규칙과 Firebase 데이터 저장 항목을 정리했다."
published: true
migration_id: "36e36532580e801ba570c5a321f1adca"
migration_status: "published"
migration_flags: []
---

{% raw %}
## 게임 프로젝트 설계: 눈 피하기

- 플레이어는 가로로 이동하며 위에서 떨어지는 눈을 피한다.
- 체력은 100이다.
- 눈을 한 번 맞을 때 피해량은 20이다.
- 5번 맞으면 게임 오버가 된다.

## 데이터 저장

데이터베이스는 Firebase를 사용한다.

- 게임 재화: 코인, 돈
- 게임 점수(Score)
- 플레이어 종류: 5~6종류
{% endraw %}
