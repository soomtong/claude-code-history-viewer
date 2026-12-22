# claude-code-history-viewer (cci)

Claude Code 와 나눈 대화를 터미널에서 복기하기 위한 TUI. 도구 호출이나 로그보다 대화 내용 중심으로 보여준다.

```bash
lis run          # 개발 실행
lis build        # target/.lisette/bin/claude-code-history-viewer
```

## 설치

macOS 는 Homebrew:

```bash
brew install soomtong/tap/cci
```

Linux (amd64, arm64) 는 [Releases](https://github.com/soomtong/claude-code-history-viewer/releases) 의
`cci_<버전>_linux_<arch>.tar.gz` 를 받아 `cci` 를 PATH 에 둔다. 정적 바이너리라 별도 의존성은 없다.

```bash
tar -xzf cci_<버전>_linux_amd64.tar.gz
install -m 0755 cci_<버전>_linux_amd64/cci ~/.local/bin/cci
```

`checksums.txt` 로 sha256 을 확인할 수 있다. `y`(복사), `ctrl+v`(붙여넣기)는 Linux 에서 `xclip`, `xsel`,
`wl-clipboard` 중 하나가 있어야 동작하고, 없으면 명령만 상태줄에 보여 준다.

## 실행

```bash
cci               # 현재 폴더의 세션 목록
cci --all         # 전체 프로젝트의 세션
cci --list        # TUI 없이 목록 출력
cci <id|경로.jsonl>  # 세션 바로 열기
cci --no-watch    # 모니터링 끄기 (기본은 켜짐)
cci --theme light # 밝은 배경 터미널 (auto 면 배경을 감지)
cci --no-color    # 색 끄기 (NO_COLOR, TERM=dumb 도 자동으로 끔)
cci --no-mouse    # 마우스 끄기 (터미널의 드래그 선택을 그대로 쓰기)
```

전체 옵션은 `cci --help`. 창이 24x3 보다 작으면 크기 안내만 보이고 `q` 로 종료할 수 있다.

## 단축키

모든 화면에서 `?` 는 도움말, `ctrl+c` 는 즉시 종료. vim 키와 화살표 키를 함께 지원한다.

### 세션 목록

| 키 | 동작 |
| --- | --- |
| `j` `↓` / `k` `↑` | 아래 / 위 |
| `d` / `u` | 1/4 페이지(반 페이지의 절반) 아래 / 위 |
| `ctrl+d` / `ctrl+u` | 반 페이지 아래 / 위 |
| `ctrl+f` `PgDn` `space` / `ctrl+b` `PgUp` | 한 페이지 아래 / 위 |
| `g` `Home` / `G` `End` | 맨 위 / 맨 아래 |
| `enter` `l` `→` | 세션 열기 |
| `/` | 필터 입력 (입력 즉시 반영, `enter` 확정, `esc` 취소) |
| `esc` | 필터 해제 |
| `a` | 범위 전환 (현재 폴더 / 전체) |
| `y` | `claude --resume <id>` 복사 |
| `D` | 세션 삭제 (확인 모달) |
| `R` | 세션 제목 변경 (입력창) |
| `ctrl+r` | 새로고침 |
| `q` | 종료 |

### 대화 화면

| 키 | 동작 |
| --- | --- |
| `j` `↓` / `k` `↑` | 한 줄 아래 / 위 |
| `d` / `u` | 1/4 페이지(반 페이지의 절반) 아래 / 위 |
| `ctrl+d` / `ctrl+u` | 반 페이지 아래 / 위 |
| `ctrl+f` `PgDn` `space` / `ctrl+b` `PgUp` | 한 페이지 아래 / 위 |
| `g` `Home` / `G` `End` | 맨 위 / 맨 아래 |
| `]` / `[` | 다음 / 이전 메시지 |
| `}` / `{` | 다음 / 이전 사용자 프롬프트 |
| `H` / `L` | 목록 순서대로 위(더 최근) / 아래(더 예전) 세션 열기. 소문자 `l` 은 동작 없음 |
| `/` | 본문 검색 (`enter` 확정, `esc` 취소) |
| `n` / `N` | 검색 중이면 다음 / 이전 매치, 아니면 다음 / 이전 메시지 |
| `r` | 역할 필터 순환 (전체, user, assistant) |
| `t` | thinking 표시 토글 |
| `x` | 도구 호출 표시 토글 |
| `c` | 코드 변경(Write/Edit) 표시 토글 |
| `e` | 접힌 긴 블록 펼치기 토글 |
| `D` | 현재 세션 삭제 (확인 모달, 삭제 후 목록으로) |
| `R` | 현재 세션 제목 변경 (입력창) |
| `P` | 디버그 표시 토글 (메타 텍스트, 알 수 없는 블록) |
| `F` | follow 토글 (모니터링 중 자동 스크롤) |
| `a` | 서브에이전트 목록 (`enter` 로 대화 열기, `esc` 로 닫기) |
| `o` | 이어진 세션(continued-in) 열기 |
| `y` | 드래그로 고른 본문 복사 (선택이 없으면 안내만) |
| `Y` | `claude --resume <id>` 복사 |
| `h` `←` `backspace` | 목록으로 돌아가기 (서브에이전트 대화면 부모 대화로) |
| `esc` | 선택이 있으면 선택 해제, 검색 중이면 검색 해제, 아니면 목록(서브에이전트 대화면 부모 대화)으로 |
| `q` | 종료 |

### 마우스

기본으로 켜져 있다. 휠, 왼쪽 클릭, 왼쪽 버튼 드래그를 쓴다.

| 동작 | 화면 | 결과 |
| --- | --- | --- |
| 휠 | 대화 | 본문을 3줄씩 스크롤 (끝에 닿으면 새 메시지 표시 해제) |
| 휠 | 목록 | 선택을 한 항목씩 위 / 아래로 |
| 휠 | 도움말 | 상자 안 스크롤 |
| 클릭 | 목록 | 항목 선택, 이미 선택된 항목을 다시 누르면 열기 (필터 입력 중에는 선택만) |
| 클릭 | 대화 | `◈ SUBAGENT` 띠를 누르면 그 서브에이전트 대화 열기 |
| 드래그 | 대화 | 본문 글자 선택 (반전 표시). `y` 로 복사, `esc` 로 해제. 본문 위 / 아래로 끌면 한 줄씩 스크롤 |

복사되는 글은 화면에 그려진 글이다(마크다운 원문이 아니라 줄바꿈, 글머리표, 시각까지 화면 그대로).
시스템 클립보드를 쓸 수 없으면(SSH 등) OSC 52 로 터미널에 보낸다.

삭제 확인, 제목 변경 창이 떠 있으면 마우스는 무시한다. 마우스를 잡는 동안 터미널의 드래그 텍스트 선택은
보통 `shift` (iTerm2 는 `option`) 를 누른 채로 해야 한다. 그대로 쓰고 싶으면 `--no-mouse` 나 설정
`mouse = false` 로 끈다.

### 팀원 메시지

다른 에이전트(팀원)가 보낸 `<teammate-message teammate_id=".." color=".." summary="..">` 는 프롬프트가 아니라
`⇠ 이름 · 요약  (+N lines, e)` 한 줄로 접혀 보인다. 표식과 이름은 팀원 색, `e` 로 본문을 펼친다.
프롬프트 수와 `{ }` 이동, 스크롤바 `◆` 에서 빠지고, 역할 필터는 전체(All)에서만 보인다.

### 서브에이전트

`Agent` 로 서브에이전트를 부른 자리에는 도구 호출 표시(`x`)를 꺼 두어도 `◈ SUBAGENT 번호  설명  종류 · 모델` 띠가 보인다.
띠 오른쪽은 상태(`✓ done`, `● running`, `○ idle`, `- no record`)다. 헤더에는 개수, 스크롤바에는 `◈` 로 위치가 나온다.
띠를 클릭하거나 `a` 로 목록을 열어 고르면 그 대화가 열리고, `esc` 나 `h` 로 보던 위치에 돌아온다.
서브에이전트가 다시 부른 것도 같은 방식으로 들어간다. 목록에는 부른 자리를 알 수 없는 것도 나온다.
서브에이전트 대화에서는 삭제와 제목 변경을 할 수 없고, `Y` 는 부모 세션의 resume 명령을 복사한다.

### btw 곁질문

`/btw` 로 물은 곁질문(cc-plugin-btw 가 남긴 기록)은 물은 자리에 `◇ btw · 질문` 머리와 답으로 보인다.
답을 찾으며 부른 도구는 `x` 로 켠다. 프롬프트 수에서 빠지고, 역할 필터는 전체(All)에서만 보인다.

### 입력창 편집 키

제목 변경, 목록 필터, 대화 검색 입력창은 같은 편집 키를 쓴다 (readline/emacs 관례, bubbles textinput).

| 키 | 동작 |
| --- | --- |
| `←` `→` / `ctrl+b` `ctrl+f` | 한 글자 이동 |
| `alt+←` `alt+→` `ctrl+←` `ctrl+→` / `alt+b` `alt+f` | 단어 이동 |
| `home` `end` / `ctrl+a` `ctrl+e` | 처음 / 끝 |
| `backspace` `ctrl+h` / `delete` `ctrl+d` | 앞 / 뒤 글자 지우기 |
| `ctrl+w` `alt+backspace` / `alt+d` | 앞 / 뒤 단어 지우기 |
| `ctrl+u` / `ctrl+k` | 커서 앞 / 뒤 전부 지우기 |
| `ctrl+v` | 클립보드 붙여넣기 (터미널 붙여넣기도 됨, 줄바꿈과 탭은 공백) |

tmux 의 prefix 가 `ctrl+a` 면 `home` 을 쓴다. macOS 터미널에서 `alt` 키는 Option 을 Meta 로 쓰는 설정이 필요하다.

### 제목 변경 입력창

`R`(shift+r) 로 기존 제목이 채워진 입력창이 열린다. `enter` 저장, `esc` 취소. 편집 키는 위 표와 같다.
Claude Code 의 `/rename` 과 같은 방식으로 세션 jsonl 끝에 `custom-title` 줄을 덧붙이므로 `claude --resume` 목록에도 반영된다.
줄바꿈은 공백으로 바뀌고 200자까지 저장한다. 파일이 바뀌므로 목록에서는 맨 위(오늘)로 올라간다.

### 삭제 확인 모달

`D`(shift+d) 로 삭제 대상을 보여주는 모달이 열린다. `y` 를 눌렀을 때만 삭제하고, 그 외 모든 키는 취소다.
기본은 휴지통(`~/.Trash/cci/`)으로 이동하며, `--purge` 를 주면 영구 삭제한다.
Linux 에서도 같은 경로를 쓰며 파일 관리자의 휴지통과는 별개다. `~/.claude` 가 홈과 다른 파일시스템이면
이동이 실패하므로 `--purge` 를 쓴다.
삭제 차단 사유가 있는 세션(최근에 갱신 중이거나 열람 중)은 `y` 를 눌러도 실행되지 않는다.

## 문서

- 계획: docs/PLAN.md, 검토: docs/REVIEW.md
- 설계 결정 기록: docs/decisions/
- 릴리스: scripts/release.sh (기본 dry-run, `--publish` 로만 외부 공개)
