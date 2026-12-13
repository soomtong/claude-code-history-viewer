# 0030. 목록 시각과 정렬은 마지막 메시지 시각

상태: 채택 (2026-12-13), 0012 의 목록 시각 결정을 대체

## 배경

0012 는 목록의 정렬, 날짜 묶음, 오른쪽 시각을 모두 파일 수정 시각(mtime)으로 맞췄다. 그런데 대화 화면 머리줄의
시각 범위(`time_range`)는 메시지 timestamp 를 쓴다. 세션 재개, 제목 변경, 메타 줄 추가처럼 메시지 없이 파일만
다시 쓰이면 mtime 이 마지막 메시지보다 몇 시간씩 늦어진다. 실제 세션에서 8시간 넘게 차이 난 경우도 있어서
목록과 대화 화면의 시각이 시간대(UTC/로컬)가 다른 것처럼 보였다. 표시 자체는 둘 다 로컬 시간이었다.

## 결정

- `session.activity_time`: 마지막 메시지 시각(`Session.updated`, 사이드체인 제외 user/assistant)을 unix 초로.
  메시지가 없으면 mtime. `sort_sessions` 는 이 값 내림차순, 같으면 mtime 내림차순.
- `list_time` 도 같은 기준(`updated`, 없으면 mtime)이라 정렬, 날짜 묶음, 오른쪽 시각이 한 기준으로 맞고,
  대화 화면 머리줄의 끝 시각과 같다.
- 제목 변경처럼 메시지 없는 쓰기는 이제 순서를 바꾸지 않는다. 새 메시지가 붙은 세션만 위로 올라간다.

## 테스트

- `src/session/scan.test.lis`: mtime 이 더 최근인 세션보다 마지막 메시지가 최근인 세션이 앞.
- `src/tui/chrome.test.lis`: `list_time` 이 mtime 이 아닌 마지막 메시지 시각, 메시지가 없으면 mtime.
- `fixtures/untitled.jsonl` 의 timestamp 를 2026-01-01 로 옮겨 기존 테스트의 순서 전제(basic 이 먼저)를
  mtime 이 아닌 메시지 시각으로도 유지했다.
