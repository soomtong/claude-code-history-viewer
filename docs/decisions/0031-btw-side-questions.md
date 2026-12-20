# 0031. btw 곁질문 표시

상태: 채택 (2026-12-20)

## 배경

`/btw` 곁질문은 user/assistant 줄로 남지 않는다. cc-plugin-btw 가 세션 파일에 system 줄 하나를 남긴다.

~~~
{"type":"system","subtype":"informational","content":"","timestamp":"...","uuid":"...",
 "pluginRow":{"plugin":"cc-plugin-btw","name":"state:kept",
  "data":{"key":"chat","id":"btw-1","value":[
   {"question":"...","calls":[{"tool":"Bash","about":"rg ...","isError":false}],"answer":"..."}]}}}
~~~

파서는 system 줄을 통째로 건너뛰어서 곁질문과 답이 대화 화면에 보이지 않았다. 다른 도구는 이 기록도 보여준다.

## 결정

- 파싱(`Conversation.add_btw`): `pluginRow.plugin == "cc-plugin-btw"`, `name == "state:kept"`,
  `data.key == "chat"` 인 system 줄만 읽는다. data 는 플러그인마다 모양이 달라 `json.RawMessage` 로 받고
  따로 푼다. 다른 플러그인 줄이나 모양이 다른 data 는 조용히 무시한다.
  - `value` 는 그 btw 대화(`data.id`)의 누적 목록으로 본다. id 별로 이미 만든 항목 수를 기억하고 새 항목만
    `Block.Btw { question, answer, calls }` 로 만든다. 목록이 줄면 새 대화로 보고 처음부터 담는다.
  - 프롬프트 아닌 user 메시지 하나로 둔다. 프롬프트 수, 첫 프롬프트, 제목에 들어가지 않는다.
  - 대화 화면에 보이는 줄이라 started/updated(목록 시각, 0030)에는 들어간다. 사이드체인 줄은 건너뛴다.
- 표시(`render_btw`): 머리 `◇ btw · 질문`(보라), 오른쪽에 시각. 질문이 길면 두 칸 들여 이어 간다.
  `x`(도구 토글)를 켜면 `● 도구 요약` 줄을 보이고 오류는 `✗`. 아래에 답을 마크다운으로 그린다.
  - 팀원 메시지, 압축 요약과 달리 접지 않는다. 곁질문의 쓸모는 답이다.
  - 앞 도구 호출에 붙지 않고 빈 줄로 띄운다(`attaches_to_previous` 에서 제외).
- 역할 필터: 본 대화 흐름 밖이라 전체(All)에서만 보인다.

## 테스트

`src/session/parse.test.lis`(`btw_side_questions`, `btw_meta`), `src/tui/btw.test.lis`, fixture `fixtures/btw.jsonl`
(누적 기록 두 번, 다른 플러그인 줄 하나 포함).
