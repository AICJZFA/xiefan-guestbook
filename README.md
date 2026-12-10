# XIE FAN의 방명록

HTML, CSS, JavaScript로 만든 3페이지 방명록 웹사이트입니다.
GitHub Pages 공개 사이트와 localhost 실행을 모두 지원합니다.

- GitHub Pages: <https://aicjzfa.github.io/xiefan-guestbook/>
- GitHub 저장소: <https://github.com/aicjzfa/xiefan-guestbook>
- 로컬 주소: <http://localhost:8000/>

## 페이지

| 페이지 | 파일 | 내용 |
| --- | --- | --- |
| 홈 | `index.html` | 인사말 바꾸기, 다크 모드, 클릭 카운터 |
| 소개 | `about.html` | 학번, 관심사, 이번 학기 기록 |
| 방명록 | `guestbook.html` | 글 작성, 목록, 번호 조회, 수정, 삭제 |

## 주요 기능

- **반응형 메뉴**: 창 너비가 700px 이하이면 메뉴가 `☰ 메뉴` 버튼으로 접힙니다. 버튼을 누르면 세로 메뉴가 열리고, 링크를 누르거나 `Esc`를 누르면 닫힙니다.
- **인사말 바꾸기**: 홈의 `인사말 바꾸기` 버튼으로 문구를 바꾸고 `localStorage`에 저장합니다.
- **다크 모드**: 모든 페이지에서 전환할 수 있고, 선택값은 `localStorage`에 저장됩니다. 첫 방문에는 운영체제의 색상 설정을 따릅니다.
- **클릭 카운터**: `+1`과 `초기화` 버튼을 제공하고 값을 `localStorage`에 저장합니다.
- **방명록 CRUD**: Supabase REST API로 작성(POST)·조회(GET)·수정(PATCH)·삭제(DELETE)를 수행합니다.
- **내 글만 수정·삭제**: 이 브라우저에서 작성해 번호를 기억한 글에만 `수정`/`삭제` 버튼과 `내 글` 표시가 나타납니다. 다른 사람의 글은 읽기만 됩니다.
- **번호로 조회**: 글 번호를 입력하면 해당 글을 JSON 배열로 보여 줍니다. 삭제한 번호는 `[]`로 표시됩니다.

## 로컬 실행

`config.json`은 저장소에 올리지 않습니다. 아래처럼 예제를 복사해 값을 채웁니다.

```powershell
cd C:\Users\AICJZFJA\Desktop\xiefan-guestbook
Copy-Item config.example.json config.json
```

`config.json`:

```json
{
  "SUPABASE_URL": "https://YOUR-PROJECT.supabase.co",
  "SUPABASE_ANON_KEY": "YOUR_SUPABASE_ANON_KEY",
  "BOOK_ID": "student01"
}
```

정적 서버를 실행합니다.

```powershell
python -m http.server 8000
```

브라우저에서 <http://localhost:8000/>을 엽니다. `file://`로 직접 열면 `config.json`을 읽지 못하므로 반드시 HTTP 서버로 실행합니다.

## 데이터 API

`js/guestbook.js`는 다음 Supabase REST 엔드포인트를 사용합니다.

```text
GET    /rest/v1/guestbook?select=id,name,message,created_at&book_id=eq.<BOOK_ID>&order=id.desc&limit=100
POST   /rest/v1/guestbook?select=id,name,message,created_at
PATCH  /rest/v1/guestbook?id=eq.<ID>&book_id=eq.<BOOK_ID>&select=id,message
DELETE /rest/v1/guestbook?id=eq.<ID>&book_id=eq.<BOOK_ID>
GET    /rest/v1/guestbook?select=id,name,message,created_at&book_id=eq.<BOOK_ID>&id=eq.<ID>
```

모든 요청에 `apikey`와 `Authorization: Bearer <SUPABASE_ANON_KEY>` 헤더를 붙입니다.
`book_id` 조건을 항상 함께 걸어 수업용 데이터 범위를 분리합니다.

## GitHub Pages

1. GitHub에 `xiefan-guestbook` 저장소를 만듭니다.
2. `main` 브랜치를 push합니다.
3. **Settings → Pages → Build and deployment → Deploy from a branch**에서 `main` / `/ (root)`를 선택합니다.
4. 잠시 뒤 <https://aicjzfa.github.io/xiefan-guestbook/>에서 확인합니다.

GitHub Pages에는 `config.json`을 올리지 않습니다. 따라서 공개 사이트의 방명록 페이지는 화면과 안내 문구만 보여 주고, 실제 저장 기능은 localhost에서 동작합니다.

## 테스트 결과

### 1. GitHub Pages (Chrome, 375px)

| 점검 | 결과 | 증거 |
| --- | --- | --- |
| 세 페이지 이동 | 대기 | `screenshots/` |
| 375px에서 메뉴 접힘/펼침 | 대기 | `screenshots/` |
| 인사말 바꾸기 | 대기 | `screenshots/` |
| 다크 모드 전환 | 대기 | `screenshots/` |
| 클릭 카운터 | 대기 | `screenshots/` |

### 2. localhost 방명록 CRUD

| 단계 | 요청 | 결과 | 증거 |
| --- | --- | --- | --- |
| 작성 | `POST /rest/v1/guestbook` | 대기 | `screenshots/` |
| 목록 | `GET ...&order=id.desc` | 대기 | `screenshots/` |
| 새로고침 후 확인 | `GET ...` | 대기 | `screenshots/` |
| 수정 | `PATCH ...&id=eq.<ID>` | 대기 | `screenshots/` |
| 삭제 | `DELETE ...&id=eq.<ID>` | 대기 | `screenshots/` |
| 삭제 후 번호 조회 | `GET ...&id=eq.<ID>` | 대기 | `screenshots/` |

## 파일 구조

```text
xiefan-guestbook/
├─ index.html
├─ about.html
├─ guestbook.html
├─ css/
│  └─ style.css
├─ js/
│  ├─ site.js
│  └─ guestbook.js
├─ config.example.json
├─ config.json          (git 제외)
├─ screenshots/
└─ README.md
```

## 참고

- UI는 W3.CSS 4.1.0 기본 스타일을 중심으로 구성했습니다.
- 사용자 입력은 `textContent`로만 화면에 넣어 HTML 주입을 막습니다.
- Supabase 키는 공개 가능한 publishable/anon 키이며, 실제 권한은 Supabase 테이블 정책으로 제한해야 합니다.
