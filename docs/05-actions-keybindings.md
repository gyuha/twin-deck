# 05. 액션과 키바인딩

## 1. 개요

twin-deck의 모든 동작은 **액션**이다. 파일 복사부터 탭 전환, 테마 변경까지 같은 모델을 쓴다. 키 입력, Action Bar 버튼, Actions Panel, 플러그인이 모두 하나의 레지스트리를 거치므로([ADR-0007](adr/0007-action-registry.md)) 단축키를 바꾸거나 버튼을 추가할 때 실행 로직을 건드리지 않는다.

Marta의 내장 액션 ID 전체와 기본 키맵은 공개 문서에 없다 `[알 수 없음]`. 이 문서의 카탈로그는 Marta 문서에서 확인된 것을 "확인", 문서에서 추정한 것을 "추정", twin-deck이 정한 것을 "자체"로 표시한다. Marta 사용자가 Marta 설정 편집기의 읽기 전용 기본값으로 대조하면 "추정"과 "자체" 항목을 보정할 수 있다.

## 2. 액션 모델

| 필드 | 설명 |
|---|---|
| `id` | 점으로 구분한 고유 문자열. 규칙: `core.<영역>.<동작>` (내장), `gadget.<이름>` (Gadget), `<plugin_id>.<action_id>` (플러그인) |
| `title` | Actions Panel과 Action Bar에 보이는 이름 |
| `category` | Actions Panel 그룹 (File, Navigation, View, Selection, Tab, Search, Terminal, Config) |
| `args` | 인수 스키마. 인수는 바인딩 설정에서 `id`와 같은 레벨의 키로 준다 |
| `isApplicable(context)` | 현재 컨텍스트에서 실행 가능한지. 불가하면 Actions Panel에서 흐리게, 키 입력은 무시 |
| `run(context, args)` | 실행 |
| `scopes` | 바인딩이 유효한 범위 (3절) |
| `defaultKeys` | OS별 기본 키 |

컨텍스트(`context`)는 활성 패널, 비활성 패널, 활성 탭, 선택/커서 항목, 창 상태를 담는다. 이 구조는 Marta Lua API의 컨텍스트 개념(Global, Window, Pane, Action)과 대응한다 `[중간]`.

## 3. 키 입력 처리

### 3.1 스코프

Spacedrive의 키바인드 레지스트리는 스코프를 갖는다(`global | explorer | settings | mediaViewer | tagAssigner | quickPreview`) `[높음]`. twin-deck은 이 구조를 유지하고 스코프 목록을 아래로 교체한다.

| 스코프 | 활성 조건 |
|---|---|
| `global` | 항상 |
| `pane` | 포커스가 파일 목록에 있을 때 |
| `quickSelect` | Quick Select 입력 중 |
| `queue` | 큐 팝업이 열려 있을 때 |
| `preview` | 미리보기가 열려 있을 때 |
| `terminal` | 포커스가 터미널에 있을 때 |
| `dialog` | 모달 다이얼로그가 열려 있을 때 |
| `panel` | Actions Panel 등 팝업 메뉴가 열려 있을 때 |
| `rename` | 파일 목록 안에서 이름을 바꾸는 중일 때(이슈 #65). 모달이라 글자는 입력칸이 받는다 |

키 입력은 활성 스코프 스택의 가장 안쪽부터 바인딩을 찾는다. 모달(`dialog`, `panel`)이 열려 있으면 그 아래 스코프의 바인딩은 무시한다. `terminal` 스코프(터미널 탭이 활성일 때)에서는 앱 단축키를 최소화하고 나머지 키는 pty로 전달한다. 앱이 받는 키는 새 터미널 탭(`core.terminal.focus`), 탭 조작(`core.tab.new`·`close`·`next`·`prev`), 설정 열기(`Mod+,`), Actions Panel(`Mod+Shift+P`)뿐이다.

다이얼로그가 열리면 입력칸이 있는 것(새 폴더·새 파일 이름, 여러 이름 바꾸기 등)은 입력칸에, 나머지(확인·선택·충돌·정보·진행)는 기본 버튼(확인, 진행은 `백그라운드`)에 포커스가 간다. 도움말(`F1`)은 검색창에 포커스가 간다(6절). 버튼에 포커스가 있으면 `←`/`→`로 버튼 사이를 옮기고(끝에서 멈춘다), `Return`은 포커스된 버튼을 실행하며 `Esc`는 어느 버튼에서나 취소다. 선택·충돌 다이얼로그의 항목은 `↑`/`↓`로 고른다(`←`/`→`는 항목이 아니라 버튼 포커스를 옮긴다).

```
키 입력 → 가장 안쪽 스코프에서 바인딩 검색
            ↓ 없음
         바깥 스코프로 이동 (global까지)
            ↓ 없음
         pane 스코프이고 문자 키 → Quick Select로 전달
         terminal 스코프 → pty로 전달
```

### 3.2 단일 문자 키와 Quick Select의 충돌

Marta에서는 수정자 없는 단일 키 바인딩이 Quick Select에 가로채이는 문제가 보고되어 있고(Marta 이슈 트래커 #671), 이를 조절하는 `quickSelect.activateOnAnyCharacter` 옵션이 있다 `[중간]`(옵션은 문서 확인, 이슈는 검색 결과 기준). twin-deck은 규칙을 명확히 한다.

- `pane` 스코프에서 **수정자 없는 문자 키**는 Quick Select 입력이다. 이 키에 액션을 바인딩할 수 없다(설정 로더가 경고). 단, 큐 열기(`=`)처럼 `global` 스코프에 **예약된 키**는 키 조회가 바깥 스코프까지 올라가 먼저 잡히므로 Quick Select로 가지 않는다. 예약 키 목록은 내장 액션 정의에서 관리하며 사용자가 추가할 수 없다.
- 수정자 없는 단일 키 바인딩은 `queue`, `preview`, `dialog`, `panel` 같은 모달 스코프에서만 허용한다. 큐의 `P`, `A`, `D`가 그 예다.
- F1~F20, 방향키, Return, Space, Tab, Backspace, Escape, Delete 등 **문자가 아닌 키**는 수정자 없이도 `pane`에서 바인딩할 수 있다.

## 4. 키 표기와 OS 매핑

설정 파일의 키 표기는 OS 중립이다([ADR-0010](adr/0010-cross-platform-keymap.md)).

| 표기 | macOS | Windows/Linux |
|---|---|---|
| `Mod` | Cmd | Ctrl |
| `Alt` | Opt | Alt |
| `Shift` | Shift | Shift |
| `Ctrl` | Ctrl (실제 Control) | Ctrl (`Mod`와 동일) |

- 조합은 `+`로 잇는다: `Mod+Shift+P`.
- 키 이름은 Marta와 같은 어휘를 쓴다: `Up`, `Down`, `Left`, `Right`, `PageUp`, `PageDown`, `Home`, `End`, `F1`~`F20`, `Backspace`, `Escape`(별칭 `Esc`), `Delete`, `Return`, `Space`, `Tab`, `Keypad0`~`Keypad9`, `KeypadEnter`, `KeypadDecimal`.
- 사용자 설정에서 OS별로 다르게 지정하려면 `[keybindings.macos]`, `[keybindings.windows]`, `[keybindings.linux]` 섹션을 쓴다([06](06-config-plugins.md)).
- macOS 노트북에서 F키는 `fn`이 필요하다. Marta도 F키가 중심이라 같은 제약이며, 이는 기본 키맵의 결함이 아니라 하드웨어 설정 문제다.
- `Mod+Q`, `Mod+W`, `Alt+F4`, `Alt+Tab`, `Mod+Space` 등 OS가 선점하는 키는 웹뷰가 받지 못한다. 기본 키맵에서 피한다.

## 5. 기본 키맵과 액션 카탈로그

"Marta 키"는 Marta 문서(macOS 기준)에 확인된 값이다. "twin-deck 키"는 이 문서가 정한 기본값이며, macOS는 Marta 키를 그대로 따르고 Windows/Linux는 4절 규칙으로 변환한 값에 아래 예외를 적용한다. `출처` 열: 확인 = Marta 문서에서 ID와 키 모두 확인, 추정 = 검색 결과에서 ID를 추정, 자체 = twin-deck 정의.

### 5.1 파일 작업

| 액션 ID | 이름 | macOS 키 | Windows/Linux 키 | 스코프 | 출처 |
|---|---|---|---|---|---|
| `core.copy` | 복사 (비활성 패널로) | `F5` | `F5` | pane | ID 추정, 키 확인 |
| `core.directory_sync` | 디렉터리 동기화 (이슈 #109): 양쪽 현재 폴더 비교 후 항목별 복사 방향·제외를 지정하고 확인 후 작업 큐에서 복사. 자동 삭제 없음 | 없음 | 없음 | pane | 자체 ID |
| `core.move` | 이동 | `F6` | `F6` | pane | ID 추정, 키 확인 |
| `core.rename` | 이름 변경: 목록 안에서 커서 행의 이름을 바로 고친다 (2개 이상 선택하면 다중 이름 바꾸기) | `Shift+F6`, `F2` | `Shift+F6`, `F2` | pane | ID 추정, 키 확인 |
| `core.rename.confirm` | 이름 변경: 저장 | `Return` | `Return` | rename | 자체 ID |
| `core.rename.cancel` | 이름 변경: 취소 | `Esc` | `Esc` | rename | 자체 ID |
| `core.rename.prev` | 이름 변경: 저장하고 위 항목으로 (편집 전 위치 기준, 실패하면 머문다) | `↑` | `↑` | rename | 자체 ID |
| `core.rename.next` | 이름 변경: 저장하고 아래 항목으로 (편집 전 위치 기준, 실패하면 머문다) | `↓` | `↓` | rename | 자체 ID |
| `core.rename.multi` | 다중 이름 바꾸기 (2개 이상 선택했을 때) | `Mod+Shift+R` | `Ctrl+Shift+R` | pane | 자체 ID |
| `core.file.new_folder` | 새 폴더 | `F7` | `F7` | pane | 자체 ID, 키 확인 |
| `core.run_command` | 명령어 줄로 이동 (이슈 #110): 창 아래 **명령어 줄**(Double Commander식 `[폴더]$:` 입력줄)의 입력칸으로 포커스를 옮긴다. 줄이 꺼져 있으면 먼저 켠다. 입력칸에서 `Enter`는 셸 한 줄(`git clone …`, `mkdir`, `rm` 등)을 활성 탭의 **로컬 폴더**에서 로그인 셸(Windows는 `cmd /C`)로 실행하고 입력칸을 비운다. `Esc`는 입력칸에서 나온다. 입력은 막혀 있어 입력을 기다리는 명령은 바로 끝나고, 5분이 넘으면 죽인다. 끝나면 목록을 다시 읽고, 출력이 있거나 종료 코드가 0이 아니면 결과 창(출력 끝 20KB)을 띄운다. 검색 결과·압축 안·원격(`sftp://`) 탭에서는 입력칸이 비활성이고 키는 알림만 보인다. 터미널 스코프에서는 키가 pty로 가므로 쓰지 않는다 | `Mod+K` | `Ctrl+K` | pane, 자체 ID, 키 확인 |
| `core.view.command_line` | 명령어 줄 표시 토글 (이슈 #110): 설정 `behavior.layout.show_command_line`(기본 켜짐)을 켜고 끈다. 상태 줄 토글 버튼·macOS View 메뉴·설정 화면에도 있다 | `Mod+Shift+L` | `Ctrl+Shift+L` | 자체 ID. 입력칸에 포커스가 있어도 이 키는 동작한다(이슈 #119). 켜면 입력칸으로 포커스가 간다(이슈 #157) |
| `core.view.folder_tree` | 폴더 트리 표시 토글 (이슈 #125): 설정 `behavior.layout.show_folder_tree`(기본 꺼짐)를 켜고 끈다. 켜면 창 왼쪽에 **트리가 하나** 생기고 **활성 패널이 있는 드라이브**(로컬 볼륨·SMB 마운트·Windows 드라이브 문자·`sftp://`·`ftp://` 연결, 이슈 #134)를 뿌리로 삼아 그 안에 있는 좌우 패널의 현재 폴더를 `L`·`R` 표시로 보이며(패널이 이동하면 따라 움직이고 그 폴더까지 펼친다), 노드를 누르면 **활성 패널**이 그 폴더로 간다. 파일을 노드에 끌어 놓으면 그 폴더로 복사하고 Ctrl을 누르고 놓으면 이동한다(파일 목록의 끌어 놓기와 같다). 활성 패널을 바꾸면 뿌리도 그 패널의 드라이브로 바뀌고 다른 드라이브에 있는 패널은 표시하지 않으며(검색 결과·압축 안 탭은 표시하지 않고 뿌리도 그대로 둔다), 트리는 마우스로만 쓴다. 트리 오른쪽 경계를 끌어 너비를 바꾸고(설정 `behavior.layout.folder_tree_width`, 기본 224px, 120~600) 더블클릭하면 기본값으로 돌아간다. 펼침 표시와 파일 목록의 폴더 표시 칸은 macOS Finder식 꺾쇠(>)다. 노드 앞에는 파일 목록과 같은 폴더 아이콘(폴더 이름별 아이콘, 설정 `behavior.table.icon_size`·`system_icons`를 따름)을 보인다. 상태 줄 토글 버튼·macOS View 메뉴·설정 화면에도 있다 | `Mod+B` | `Ctrl+B` | 자체 ID |
| `core.file.new_file` | 새 파일 | `Shift+F7` | `Shift+F7` | pane | 자체 ID, 키 확인 |
| `core.trash` | 휴지통으로 이동 | `F8` | `F8` | pane | 자체 ID, 키 확인 |
| `core.delete` | 영구 삭제 | `Shift+F8` 또는 `Delete` | `Shift+F8` 또는 `Delete` | pane | 자체 ID, 키 확인 |
| `core.clipboard.copy` | 클립보드로 복사 | `Mod+C` | `Ctrl+C` | pane | 운영체제 파일 클립보드에 쓴다(Finder/탐색기에 붙여 넣을 수 있다) |
| `core.clipboard.cut` | 클립보드로 잘라내기 | `Mod+X` | `Ctrl+X` | pane | 붙여 넣을 때 이동한다(붙여 넣기 전에는 원본 유지) |
| `core.clipboard.paste` | 클립보드에서 붙여넣기 | `Mod+V` | `Ctrl+V` | pane | 클립보드의 파일을 현재 폴더로 복사/이동. 이름이 겹치면 충돌 창 |
| `core.duplicate` | 복제 | `Mod+D` | `Ctrl+D` | pane | 자체 ID, 키 확인 |
| `core.edit` | 편집 | `F4` | `F4` | pane | ID 확인, 키 확인 |
| `core.edit.folder` | 폴더 편집 | `Shift+F4` | `Shift+F4` | pane | 자체 ID, 키 확인 |
| `core.copy.to_inactive` | 비활성 패널로 복사(대화상자 없음) | 없음 | 없음 | pane | 자체 |
| `core.move.to_inactive` | 비활성 패널로 이동(대화상자 없음) | 없음 | 없음 | pane | 자체 |
| `core.compress` | 압축 | 없음 | 없음 | pane | 자체 |
| `core.extract` | 추출 (선택한 아카이브 옆의 새 폴더로) | 없음 | 없음 | pane | 자체 |
| `core.extract.to_inactive` | 추출 (반대편 패널 폴더 아래 새 폴더로) | 없음 | 없음 | pane | 자체 |
| `core.file.symlink` | 심볼릭 링크 만들기 | 없음 | 없음 | pane | 자체 (키 미확인) |
| `core.file.fix_hangul_selected` | 선택한 파일 한글 자소 문제 수정 | 없음 | 없음 | pane | `nfd2nfc` 참고 (이슈 #50). 선택한 항목(없으면 커서 항목)의 이름을 자소 분리(NFD)에서 조합형(NFC)으로 바꾼다. macOS에서만 등록된다. 같은 이름이 이미 있으면 덮어쓰지 않고 건너뛴다 |
| `core.file.fix_hangul_dir` | 현재 폴더 한글 자소 문제 수정 | 없음 | 없음 | pane | macOS에서만 등록된다. 현재 폴더 바로 아래 항목만 고친다(하위 폴더 안은 그대로). 검색 결과·압축 파일 안에서는 쓸 수 없다 |
| `core.file.info` | 파일 정보 | `Mod+I` | `Ctrl+I` | pane | 자체 ID, 키 확인 |
| `core.path.copy_folder` | 폴더 경로 복사 | `F12` | `F12` | pane | 자체 ID, 키 확인 |
| `core.path.copy_files` | 파일 경로 복사 (파일 행 컨텍스트 메뉴의 `경로 복사`, 이슈 #43) | `Mod+F12` | `Ctrl+F12` | pane | 자체 ID, 키 확인 |
| `core.reveal` | 파일 관리자에서 보기 | 없음 | 없음 | pane | 자체 |
| `core.open.with` | Open With… | `Mod+Return` | `Ctrl+Return` | pane | 자체 ID, 키 확인 |

### 5.2 탐색

| 액션 ID | 이름 | macOS 키 | Windows/Linux 키 | 출처 |
|---|---|---|---|---|
| `core.open` | 열기 | `Return` | `Return` | ID 확인 |
| `core.open.launch` | 앱 실행 (.app 열기, 이슈 #90): 커서가 로컬 `.app` 폴더면 안으로 들어가지 않고 OS 기본 열기(macOS `open`)로 앱을 실행한다. `Enter`·우클릭 "열기"(`core.open`)는 그대로 `.app` 안으로 들어간다. `.app`이 아닌 항목(원격·압축 안 포함)에서는 `core.open`과 똑같이 동작한다 | `Shift+Enter` | `Shift+Enter` | pane, 자체 ID, 키 확인 |
| `core.remote.reconnect` | 원격 다시 연결 (이슈 #98): 활성 탭이 연결이 끊겨 목록을 못 읽는 원격(SFTP·FTP) 탭이거나 연결이 끊긴 원격 터미널 탭일 때만 실행된다(터미널 탭이면 서버에 다시 접속해 같은 탭에 새 셸을 열고 이전 화면 아래로 이어 붙인다). 패널의 "다시 연결" 버튼과 같은 일을 한다 — 설정의 서버 항목으로 다시 접속(저장된 비밀번호, 없거나 틀리면 비밀번호 창·호스트 키 확인)하고, 성공하면 그 연결을 보는 모든 탭(양쪽 패널·배경 탭)을 다시 읽는다. 설정에서 지워진 서버면 알림만 보인다 | 없음 | 없음 | pane, 자체 ID |
| `core.remote.disconnect` | 원격 연결 끊기 (이슈 #95): 활성 탭이 원격(SFTP·FTP) 폴더를 볼 때만 실행된다. 드라이브 바의 "끊기" 버튼과 같다 — 그 연결을 보는 모든 탭(양쪽 패널·배경 탭)을 홈으로 옮기고 연결을 닫는다. 원격 위치가 아니거나 설정에서 지워진 서버면 아무 일도 하지 않는다 | 없음 | 없음 | pane, 자체 ID |
| `core.settings.remote` | SFTP·FTP 서버 설정 열기 (이슈 #95): 설정 화면을 **SFTP·FTP 서버** 탭에서 연다(서버 추가·편집·연결·터미널 연결 버튼이 있는 탭). 설정 화면 자체는 `Mod+,`(`core.settings.open`)로 연다 | 없음 | 없음 | global·terminal, 자체 ID |
| `core.settings.twindeck_remote` | Twin Deck Remote 설정 열기 (이슈 #95): 설정 화면을 **Twin Deck Remote** 탭에서 연다(이 앱을 SSH/SFTP 서버로 켜는 탭) | 없음 | 없음 | global·terminal, 자체 ID |
| `core.open.directory` | 폴더 열기 (인수 `src`) | 없음 | 없음 | ID 확인, 인수 확인 |
| `core.open.as_archive` | 아카이브로 열기 (Open As, ARC-04) | 없음 | 없음 | 자체 ID |
| `core.go.up` | 상위 폴더 | `Backspace` | `Backspace`, `Alt+Up` | ID 확인 |
| `core.go.path` | Go To Path | `Mod+G` | `Ctrl+G` | 자체 ID, 키 확인 |
| `core.move.up` / `core.move.down` | 커서 위/아래 | `Up` / `Down` | 같음 | ID 확인 |
| `core.move.left` / `core.move.right` | `Left`는 상위 폴더, `Right`는 폴더면 들어가고 파일이면 미리보기 | `Left` / `Right` | 같음 | `left`는 ID 확인, `right`는 추정 |
| `core.move.page_up` / `page_down` | 페이지 이동 | `PageUp` / `PageDown` | 같음 | 자체 |
| `core.move.half_page_up` / `half_page_down` | 반 페이지 | `Alt+PageUp` / `Alt+PageDown` | 같음 | 자체 ID, 키 확인 |
| `core.move.home` / `core.move.end` | 처음/끝 | `Home` / `End`, `Mod+Up` / `Mod+Down` | `Home` / `End` | 자체. macOS 키보드에는 Home/End가 없어 Cmd+↑/↓가 같은 자리다 |
| `core.pane.switch` | 활성 패널 전환 | `Tab` | `Tab` | 자체 ID, 키 확인 |
| `core.pane.swap` | 좌우 패널 바꾸기 | `Mod+U` | `Ctrl+U` | 자체 ID. 탭·폴더·커서·선택을 통째로 맞바꾸고 활성 패널은 내용을 따라간다. Ctrl+U는 Total·Double·Midnight Commander의 "패널 맞바꾸기" 키와 같다 |
| `core.menu.volumes` | Volumes 메뉴 | `Alt+1` | `Alt+1` | 자체 ID, 키 확인 |
| `core.menu.favorites` | Favorites 메뉴 (열린 뒤 글자·숫자 입력으로 이름·경로 필터, `Alt+숫자`로 n번째 선택, `Ctrl+=`로 현재 폴더 추가·이미 있으면 무시, `Ctrl+-`로 커서 항목을 즐겨찾기에서 삭제(폴더는 그대로)) | `Alt+2` | `Alt+2` | 자체 ID, 키 확인 |
| `core.menu.recent` | Recent Locations (열린 뒤 글자·숫자 입력으로 경로 필터, `Alt+숫자`로 n번째 선택) | `Alt+3` | `Alt+3` | 자체 ID, 키 확인 |
| `core.menu.hierarchy` | Hierarchy | `Alt+0` | `Alt+0` | 자체 ID, 키 확인 |
| `core.menu.connect` | 서버에 연결 메뉴 (이슈 #95): 드라이브 바의 "연결" 버튼과 같다. 활성 패널에서 저장된 SMB·SFTP·FTP 서버 목록 메뉴를 연다. 메뉴 안에서 `Enter`·숫자키는 연결(그 패널에 서버 루트를 보는 새 탭), SFTP 항목의 `Shift+Enter`(`core.menu.select_terminal`)와 `Shift+숫자`(n번째 항목이 SFTP일 때, 키 위치로 번호를 읽으며 SFTP가 아닌 항목·범위 밖은 아무 일도 없다)는 연결한 뒤 SSH(원격 셸) 터미널 탭이다. 항목 끝의 "SFTP·FTP 관리…"는 설정을 그 탭에서 연다. 액션 패널에서 "sftp"·"ssh"로 찾을 수 있고 macOS 메뉴바 File 메뉴에도 "서버에 연결…"로 있다 | `Alt+4` | `Alt+4` | pane, 자체 ID, 키 확인 |
| `core.menu.select_terminal` | 메뉴: 터미널로 열기 — 드라이브 바 "서버에 연결" 메뉴에서 커서가 SFTP 항목이면 연결해 그 서버의 원격 셸 터미널 탭만 메뉴를 연 현재 패널의 탭 줄에 연다(패널은 옮기지 않는다. `Enter`는 패널을 서버로 옮기는 연결). SFTP 항목 오른쪽에 "Shift+Enter: 터미널" 배지가 보이고, FTP·SMB·관리 항목에서는 아무것도 하지 않는다. 구현됨(이슈 #94) | `Shift+Enter` | `Shift+Enter` | panel, 자체 ID, 키 확인 |
| `core.favorites.add` / `core.favorites.edit` | Favorites 추가/편집 | 없음 | 없음 | 자체 |
| `core.recent.clear` | Recent 비우기 (최근 위치 메뉴 안) | `Ctrl+Backspace` | `Ctrl+Backspace` | 자체 |
| `core.volume.unmount` / `core.volume.eject` | 언마운트 / 추출 | 없음 | 없음 | 자체 |

Windows/Linux에서 `Alt+숫자`는 일부 데스크톱 환경이나 앱과 충돌할 수 있다 `[낮음]`. 충돌이 확인되면 `Ctrl+Alt+숫자` 대안을 검토한다.

### 5.3 선택

| 액션 ID | 이름 | macOS 키 | Windows/Linux 키 | 출처 |
|---|---|---|---|---|
| `core.select.all` | 전체 선택 | `Mod+A` | `Ctrl+A` | 자체 ID, 키 확인 |
| `core.select.none` | 선택 해제 | `Escape` | `Escape` | 자체 ID, 키 확인 |
| `core.select.invert` | 선택 반전 | 없음 | 없음 | 자체 |
| `core.select.invert_current` | 현재 항목 반전 | 없음 | 없음 | 자체 |
| `core.select.group` / `core.deselect.group` | 그룹 선택/해제 | 없음 | 없음 | 자체 |

Shift+이동 키(범위의 선택 반전)는 액션이 아니라 `pane` 스코프의 입력 규칙이다. `Shift+Up`/`Shift+Down`은 한 칸씩 반전한다. `Shift+PageUp`/`Shift+PageDown`은 한 페이지, `Shift+Home`/`Shift+End`는 목록 처음/끝까지이며, 반전하지 않고 시작 항목부터 도착 항목까지(양 끝 포함) 선택에 더한다. macOS에서는 `Cmd+Shift+Up`/`Cmd+Shift+Down`이 `Shift+Home`/`Shift+End`와 같다(이슈 #51). 패널의 `selection.shift_mode` 설정(`invert` 또는 `extend`)으로 Marta 방식과 일반 방식을 전환한다.

### 5.4 탭, 창

| 액션 ID | 이름 | macOS 키 | Windows/Linux 키 | 출처 |
|---|---|---|---|---|
| `core.tab.new` | 새 탭 (탭 줄의 빈 곳을 더블클릭해도 그 패널에 만들어진다) | `Mod+T` | `Ctrl+T` | 자체 (Marta 키는 서드파티 정보) |
| `core.tab.close` | 탭 닫기 | `Mod+W` | `Ctrl+W` | 자체 (같음). `Mod+W`는 창 닫기와 충돌하지 않게 앱이 가로챈다 |
| `core.tab.next` / `core.tab.prev` | 다음/이전 탭 | `Alt+Mod+Right` / `Alt+Mod+Left`, `Ctrl+Tab` / `Ctrl+Shift+Tab` | `Ctrl+PageDown` / `Ctrl+PageUp`, `Ctrl+Tab` / `Ctrl+Shift+Tab` | `next`는 ID 추정 |
| `core.tab.goto` | N번째 탭으로 이동 (인수 `index` 1~9). 1~8은 해당 번째 탭, 9는 마지막 탭이고 탭 수를 넘는 번호는 아무 일도 하지 않는다. 탭이 둘 이상일 때만 동작한다. 수식키(macOS `Cmd`, Windows·Linux `Ctrl+Shift`)를 누르는 동안 활성 패널의 탭 이름 앞에 갈 번호 배지를 띄우고(1~8번째는 그 번호, 탭이 9개를 넘으면 마지막 탭에 9), 누른 채 숫자로 탭을 옮기는 동안에는 남아 있고, 다른 키를 누르거나 수식키를 떼면 사라진다(이슈 #153). 구현됨(이슈 #73) | `Mod+1`~`Mod+9` | `Ctrl+Shift+1`~`Ctrl+Shift+9` | pane·terminal, 자체 ID |
| `core.window.new` | 새 창 | `Mod+N` | `Ctrl+N` | 자체 |

### 5.5 보기, 검색, 도구

| 액션 ID | 이름 | macOS 키 | Windows/Linux 키 | 출처 |
|---|---|---|---|---|
| `core.view.hidden` | 숨김 파일 표시 토글 | `Mod+Shift+.` | `Ctrl+H` | 자체 ID. macOS 키 확인, 나머지는 관례 |
| `core.view.drive_bar` | 드라이브 바 표시 토글 | `Mod+Shift+D` | `Ctrl+Shift+D` | 자체 ID. 이슈 #6. 상태 줄 토글 버튼·macOS View 메뉴에도 키를 표시한다 |
| `core.view.action_bar` | Action Bar 표시 토글 | `Mod+Shift+A` | `Ctrl+Shift+A` | 자체 ID. 이슈 #6 |
| `core.view.order` | 정렬 (인수) | 없음 | 없음 | 자체 (인수 이름 미확인) |
| `core.preview` | 미리보기 (폴더·파일 모두). `Shift+Right`는 폴더에서도 안으로 들어가지 않고 미리보기를 연다(여러 컬럼 보기 포함). 파일에서는 `Right`도 연다. 미리보기가 열려 있는 동안 `Shift+Right`는 아무것도 하지 않는다. 기본으로 별도 창에 보인다. 설정 `preview.separate_window`를 끄면 앱 안 패널에 보인다(이슈 #160) | `Mod+Y` / `Shift+Right` | `Ctrl+Y` / `Shift+Right` | 자체 ID, 키 확인. 이슈 #19 |
| `core.preview.forward` | 미리보기: 폴더 위에서는 그 안으로 들어가 첫 항목을 미리보고(항목이 없으면 미리보기를 닫는다), 파일 위에서는 다음 항목으로 넘어간다 | `Right` | `Right` | preview | 자체 ID. `Down`은 폴더 위에서도 다음 항목(`core.preview.next`) |
| `core.preview.open` | 미리보기 닫고 열기. 압축 파일(아카이브) 미리보기에서는 열지 않고 압축을 푼다(`core.extract`와 같이 압축 파일 옆의 새 폴더로) | `Return` | `Return` | preview | 자체 ID. 이슈 #9 |
| `core.preview.page_up` / `core.preview.page_down` | 미리보기: 본문을 한 화면 위/아래로 스크롤 (텍스트·코드·JSON·Markdown·Office 문서). PDF는 한 쪽씩 넘긴다. 다른 파일로 넘어가면 맨 위로 돌아간다 | `PageUp` / `PageDown` | `PageUp` / `PageDown` | preview | 자체 ID |
| `core.preview.next_sheet` / `core.preview.prev_sheet` | 미리보기: 다음/이전 시트(epub은 챕터, HWP·HWPX는 쪽). epub 미리보기에서 챕터가, HWP 미리보기에서 쪽이 둘 이상일 때만 동작하고, 끝에서 처음으로 돌아간다. epub의 목차 선택 상자로 골라도 바뀐다 | `Ctrl+Tab` / `Ctrl+Shift+Tab` | `Ctrl+Tab` / `Ctrl+Shift+Tab` | preview | 자체 ID |
| `core.preview.delete` | 미리보기: 파일 삭제 (영구 삭제 확인을 거친다. 다음 파일로 넘어가고 남은 파일이 없으면 닫는다) | `Delete`, `Shift+F8` | `Delete`, `Shift+F8` | preview | 자체 ID |
| `core.preview.save` | 미리보기: 편집 중인 내용을 파일에 저장한다(저장한 뒤에도 편집 상태 유지). 본문을 더블클릭해 편집을 시작한 뒤에만 동작한다 | `Mod+S` | `Mod+S` | preview | 자체 ID, 이슈 #38 |
| `core.preview.copy` | 미리보기: 복사. 이미지가 보이면 그 이미지를 클립보드에 **이미지로** 복사하고, 그 밖에는 선택한 글자를 복사한다(선택이 없으면 아무것도 하지 않는다). 편집 상자 안에서는 상자가 받는다 | `Mod+C` | `Mod+C` | preview | 자체 ID, 이슈 #88 |
| `core.find.open` | 파일 찾기(Double Commander "파일 찾기" 기본 탭, 하위 폴더 검색) | `Mod+F` | `Ctrl+F` | 자체 ID. 결과는 새 가상 탭. Quick Select는 이 키를 내주고 `Mod+Shift+F`로 옮겼다 |
| `core.quickselect.start` | Quick Select 시작 | `Mod+Shift+F` | `Ctrl+Shift+F` | pane | 자체 ID. 문자 키를 치면 자동으로 시작되므로(`activate_on_any_character`) 이 키는 그 설정을 껐을 때 쓴다. 이전 기본 키 `Mod+F`는 파일 찾기가 가져갔다 |
| `core.lookup.global` | Look Up (전역) | `Mod+P` | `Ctrl+P` | 자체 ID, 키 확인 |
| `core.lookup.folder` | Look Up (현재 폴더) | `Alt+Mod+P` | `Ctrl+Alt+P` | 자체 ID, 키 확인 |
| `core.flatten` | Flatten | 없음 | 없음 | 자체 |
| `core.disk_usage` | Analyze Disk Usage (인수) | 없음 | 없음 | 자체 |
| `core.disk_usage.treemap` | 디스크 사용량 treemap (인수 `src`) | 없음 (`Alt+T`가 같은 일을 한다) | 없음 (`Alt+T`) | 자체 ID, 이슈 #25. 같은 Disk Usage 탭을 처음부터 treemap(크기에 비례한 사각형 타일) 보기로 연다. 전체의 0.5% 미만 항목은 "기타 N개" 타일로 묶는다. treemap 보기에서 방향키 `←` `→` `↑` `↓`는 화면에서 그 방향으로 인접한 타일로 선택을 옮기고(가장자리에서는 그대로, 이슈 #29), `Enter`/타일 클릭은 반대쪽 패널에 그 폴더를 열고, `Shift+→`/`Mod+Enter`/더블클릭은 그 폴더로 내려가 다시 그리며(파일 타일의 `Shift+→`는 미리보기), `Backspace`는 한 단계 위로 올라간다. `Home`/`End`는 목록과 같은 크기순 처음/끝이다 |
| `core.disk_usage.treemap_cursor` | 디스크 사용량 treemap(커서 폴더): 파일 행 컨텍스트 메뉴의 "디스크 사용량 트리맵"이 쓴다. 커서가 폴더 행이면 그 폴더를, 아니면 이 패널의 현재 폴더를 treemap으로 연다 | 없음 | 없음 | 자체 ID |
| `core.disk_usage.descend` | 디스크 사용량 treemap에서 폴더 안으로 내려가기 | `Mod+Enter` | `Mod+Enter` | 자체 ID, 이슈 #29. Disk Usage 탭에서 선택한 폴더 타일 안으로 내려가 다시 그린다(파일 타일에서는 아무 일도 없다). `Shift+→`(폴더면 내려가고 파일이면 미리보기)와 더블클릭도 같은 일을 한다 |
| `core.disk_usage.toggle_view` | 디스크 사용량 treemap 켜기/전환 | `Alt+T` | `Alt+T` | 자체 ID. 일반 폴더에서는 그 폴더를 treemap으로 열고(`core.disk_usage.treemap`과 같다), Disk Usage 탭에서는 새 스캔 없이 목록 ↔ treemap을 바꾼다. 단독 `T`는 Quick Select가 가져가서 `Alt+T`로 정했다 |
| `core.search.cancel` | 검색/분석 취소 (진행 중인 가상 탭에서는 선택이 없을 때 `Escape`도 같다) | 없음 | 없음 | 자체 |
| `core.reveal_in_tab` | 해당 폴더로 이동 (가상 탭 항목이 있는 폴더를 새 탭으로) | 없음 | 없음 | 자체 |
| `core.queue.open` | 큐 열기 | `=` | `=` | 자체 ID, 키 확인. `=`는 문자 키이므로 `pane` 스코프에서는 Quick Select와 충돌한다. 3.2절 규칙에 따라 `global` 스코프의 예약 키로 지정한다 |
| `core.actions.panel` | Actions Panel | `Mod+Shift+P` | `Ctrl+Shift+P` | 자체 ID, 키 확인 |
| `core.terminal.focus` | 새 터미널 탭: 활성 패널의 폴더에서 시작하는 터미널 탭을 **반대편 패널의 탭 줄**에 만들고 활성으로 한다. 누를 때마다 새 탭이다(터미널 탭이 활성이면 그 터미널의 폴더에서 같은 패널에 새 탭). 탭을 닫으면(`core.tab.close`) 세션이 끝나고, 셸이 끝나도 탭이 사라진다. 검색 결과(가상 탭)·압축 안에서는 알림만 보인다. 활성 패널이 원격(`sftp://`) 폴더면 로컬 셸 대신 그 서버의 셸을 연다(탭 이름은 연결 id, 시작 폴더는 서버 홈이며 FTP는 알림만 보인다). 구현됨(이슈 #46, 원격 셸 이슈 #72) | `Alt+Mod+T` | `Ctrl+Alt+T` | pane·terminal, 자체 ID, 키 확인 |
| `core.terminal.open_folder` | 터미널 열기(커서 폴더): 컨텍스트 메뉴의 "터미널 열기"가 쓴다. 커서가 폴더 행이면 그 폴더에서, 아니면 이 패널의 현재 폴더에서 터미널 탭을 연다. 구현됨(이슈 #46) | 없음 | 없음 | pane, 자체 ID |
| `core.cli.install` | 명령줄 도구 설치(`td`): 터미널에서 `td 폴더`로 앱을 열 수 있게 한다. macOS는 `/usr/local/bin/td`를 앱 실행 파일로 가는 링크로 만들고 권한이 모자라면 관리자 암호를 묻는다(고정된 두 명령만 실행). Windows는 앱 폴더의 `td.cmd`를 만들고 그 폴더를 사용자 PATH에 더한다. 이미 설치돼 있거나 남의 `td`가 있으면 알리기만 한다. 구현됨(이슈 #45) | 없음 | 없음 | global, 자체 ID |
| `core.cli.uninstall` | 명령줄 도구 제거(`td`): 이 앱이 만든 링크(macOS)·`td.cmd`와 PATH 항목(Windows)만 지운다. 남의 `td`는 지우지 않는다. 구현됨(이슈 #45) | 없음 | 없음 | global, 자체 ID |
| `core.terminal.external` | 외부 터미널 | `F11` | `F11` | 자체 ID, 키 확인 |
| `core.config.open` | 설정 폴더 열기 | 없음 | 없음 | 자체 |
| `core.app.check_update` | 업데이트 확인: 설정의 **업데이트** 탭을 열고 바로 GitHub 최신 릴리스를 확인한다. 결과·변경 사항은 그 탭에 보이고, 새 버전이면 **설치하고 다시 시작** → 확인 창을 거쳐 설치 후 다시 시작 | 없음 | 없음 | 자체 |
| `core.app.releases` | 릴리스 노트 열기: GitHub 릴리스 목록(`https://github.com/gyuha/twin-deck/releases`)을 기본 브라우저로 연다. 설정 화면 **업데이트** 탭의 **변경 사항** 버튼과 같은 동작이다. 주소는 Rust 상수 하나이고 인수는 없다. 구현됨(이슈 #70) | 없음 | 없음 | global, 자체 ID |
| `core.state.reset` | 상태 초기화 후 종료 | 없음 | 없음 | 자체 |
| `core.theme.switch` | 테마 전환 | 없음 | 없음 | 자체 |

큐 화면 안의 키(`queue` 스코프): 방향키/Space로 이동, `P` 일시정지, `A` 또는 `D` 중단, `Escape` 닫기 (Marta 문서 확인).

### 5.6 Action Bar 기본 구성

Marta의 Action Bar는 액션과 단축키를 한 줄로 보여 주는 하단 버튼이다. 기본 구성은 자체 정의이며 설정(`layout.action_bar`)으로 바꾼다.

`F4 편집` `F5 복사` `F6 이동` `F7 새 폴더` `F8 휴지통` `Shift+F8 삭제`

### 5.7 단축키 설정 화면

설정의 **단축키** 탭에서 모든 단축키를 바꾼다. 다른 프로그램과 겹치는 키를 피하려는 용도다. 예전의 **폴더 단축키**·**F키** 탭과 **환경** 탭의 전역 단축키를 이 탭으로 모았다. 탭은 위에서부터 세 부분이다.

1. **전역 단축키**(`environment.global_hotkey_enabled`, `environment.global_hotkey`): 앱이 뒤에 있어도 창을 불러오는 OS 수준 키다. OS에 등록하는 키라 `config.toml`에 저장한다.
2. **F키 줄**: `F1`~`F12`와 조합키(`Ctrl+F5`, `Mod+Shift+F2` …)마다 동작, Action Bar 표시, 애플리케이션 경로를 고른다. 동작은 `keybindings.toml`에 쓰고, Action Bar 표시는 `[fkey_bar]`, 앱 경로는 `[fkey_apps]`(둘 다 `config.toml`)에 쓴다. 조합키 줄을 추가하면 `fkey_bar`에 꺼진 줄이 생긴다. 조합키의 수식키는 `Mod`, `Ctrl`, `Alt`, `Shift`를 이 순서로 쓰고 마지막에 `F1`~`F12`가 온다.
3. **모든 단축키**: (액션, 인수, 스코프)마다 한 줄이다. 줄마다 지금 걸린 키를 칩으로 보인다. 인수가 필요한 액션은 기본 바인딩이 있는 것만(예: 폴더 단축키 `core.go.shortcut` n=0~9) 줄이 되고, 앱 실행 액션은 F키 줄에서 고른다.
   - 탭 맨 위 검색창은 전역 단축키·F키 줄(키 이름, 지정한 동작·내장 동작 이름)·모든 단축키(이름·액션 ID·키)를 함께 거른다.
   - **[+]** 를 누르고 키를 누르면 녹화한다(Esc 취소). macOS의 Cmd와 그 밖의 Ctrl은 `Mod`로 저장한다. 수식키 없는 글자 키는 받지 않는다(3.2절).
   - 같은 스코프에서 이미 쓰는 키면 "옮길까요?"를 묻고, 옮기면 원래 액션에서는 빠진다.
   - **×** 는 그 키를 뺀다. 사용자가 더한 키는 `keybindings.toml`의 항목을 지우고, 내장 기본 키는 `"none"`으로 해제한다. 해제는 모든 스코프에 걸리므로, 다른 줄도 쓰는 기본 키(예: `Enter`)는 이 줄에서만 뺄 수 없다고 안내하고 바꾸지 않는다.
   - 줄의 **기본값으로** 는 그 줄을 가리키거나 그 줄의 기본 키를 덮은 항목을 지운다. **모든 단축키를 기본값으로** 는 `keybindings.toml`의 항목을 모두 지운다.
   - 폴더 단축키 줄 아래에서 이동할 폴더 경로(`shortcuts.<n>`)를 함께 고친다.
   - 다른 프로그램이나 macOS가 가로챈 키는 웹뷰에 들어오지 않아 앱이 알아낼 수 없다. 녹화 중 키를 눌러도 반응이 없으면 그런 경우일 수 있다고 안내만 한다.

화면에서 바꾼 키는 `keybindings.toml`의 **현재 OS 섹션**(`[keybindings.macos]` 등)에 쓴다. 그 항목만 바꾸고 다른 항목·주석·순서는 그대로 둔다. 기본값으로 되돌릴 때는 현재 OS 섹션과 공통 섹션에서 그 키를 지운다(공통 섹션은 다른 OS에도 적용된다).

예전 `config.toml`의 `[fkeys]`는 앱을 시작할 때 한 번 `keybindings.toml`의 **공통 섹션**으로 옮기고 지운다. `keybindings.toml`에 같은 키가 이미 있으면 그 값을 둔다(예전에도 그쪽이 이겼다).

켠 F키 줄(`[fkey_bar]`)은 Action Bar의 `layout.action_bar` 구성 뒤에 F1→F12, 그 뒤에 조합키 순서로 이어 붙고, 줄의 키 표기와 동작 이름을 보여 준다. 동작이 "기본값"이면 그 키의 내장 동작이, "해제"이면 아무것도 보이지 않는다. 같은 동작이 이미 기본 구성에 있으면(인수가 없는 경우) 중복해서 붙이지 않는다.

## 6. Actions Panel

- `Mod+Shift+P`로 열고, 입력한 문자열로 액션 이름을 퍼지 검색한다. `Return`으로 실행한다.
- 마지막 검색어를 재시작 후에도 복원한다(PANE-05).
- `Alt`를 누르고 있으면 각 항목 옆에 액션 ID를 표시한다(ACT-01). 사용자가 키바인딩 설정에 쓸 ID를 찾는 경로다.
- `isApplicable`이 거짓인 액션은 흐리게 표시하고 실행할 수 없다.

### 도움말 화면(`F1`)의 검색 (이슈 #56)

- 단축키 목록 맨 위의 검색창은 목록을 스크롤해도 늘 보인다. 열면 검색창에 포커스가 가고, 닫았다 열면 검색어는 비어 있다.
- 공백으로 나눈 낱말이 모두 설명·키 표기(`Shift+F6` 등)·분류 이름 중 어딘가에 들어 있는 줄만 남긴다(대소문자 무시 부분 일치). 줄이 남지 않은 분류는 숨기고, 일치한 글자는 강조한다. 분류별로 묶은 순서는 그대로다(Actions Panel처럼 점수순으로 섞지 않는다).
- 목록은 보기 전용이다. 줄을 골라 실행하는 일은 Actions Panel(`Mod+Shift+P`)이 맡는다. `Esc`/`F1`/`Return`(`core.help.close`)으로 닫는다.

## 7. 바인딩 충돌과 검증

설정 로더는 다음을 경고로 보고한다. 경고는 앱 동작을 막지 않는다.

| 조건 | 처리 |
|---|---|
| 같은 스코프에서 같은 키가 둘 이상의 액션에 바인딩됨 | 나중 정의가 이기며 경고 |
| 존재하지 않는 액션 ID | 무시 + 경고 |
| `pane` 스코프에 수정자 없는 문자 키 바인딩 | 무시 + 경고 (3.2절) |
| OS가 선점하는 키 | 경고 (동작 보장 불가) |
| 알 수 없는 키 이름 | 무시 + 경고 |

바인딩 해제는 `"F5" = "none"` 형식(TOML에는 `null`이 없다)으로 한다. 문법은 [06](06-config-plugins.md).

## 8. 미확인 과제

| 항목 | 확인 방법 |
|---|---|
| "ID 추정" 항목의 실제 Marta ID | Marta 설정 편집기 기본값 대조 |
| Marta의 기본 키맵 전체 | 같음 |
| Windows/Linux에서 `Alt+숫자`, `Ctrl+Alt+P`, `F11`, `F12`의 충돌 | M1에서 3개 OS 수동 확인 |
| 웹뷰가 F키와 `Ctrl+W` 등 OS 예약 조합을 받는지 | M1 3개 OS 확인 |
| `Shift+이동`의 Marta 동작이 "반전"임이 실제 UI에서도 그런지 | Marta 실행 확인 |
