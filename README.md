# Awesome Application Factory — 프로젝트 포털

[Awesome Application Factory](https://aafactory.github.io/)의 오픈소스 프로젝트를 한곳에 소개하는 정적 웹사이트입니다.
GitHub Pages로 배포하며, `index.html` 한 파일에 HTML·CSS·JavaScript(i18n, 테마 전환)를 모두 담았습니다.

- **2026 ~ 현재 프로젝트** — 이지 다이어리 (Easy Diary), 구구단 게임 (Times Table), 단어장 (VocaBook), 옥토캣 워치페이스 (Watchface Octocat), Pixel Quest
- **~ 2025 아카이브** — Easy Photo Map, Easy Password, Remember Miniman, Awesome Manager
- **기능** — 한/영 전환(`KO` / `EN`), 라이트·다크 모드(시스템 설정 자동 + 수동 토글), 모바일·태블릿·데스크톱 반응형 레이아웃

## 저장소 구조

```
.
├── index.html                    # 포털 본문 (인라인 CSS/JS 포함)
├── repo_images/
│   ├── 2026/                     # 2026 프로젝트 최신 스크린샷·아이콘
│   │   ├── easydiary/
│   │   ├── gugudan/ (+ en/)
│   │   ├── vocabook/ (+ en/)
│   │   ├── watchface/
│   │   └── pixel-quest/
│   └── *.png                     # ~ 2025 아카이브 스크린샷 (기존 자산 보존)
├── images/                       # 로고·파비콘 등 공통 이미지
├── policy/
│   └── privacy-easydiary.md      # 이전 개인정보 처리방침 문서(보존용, 포털 링크는 https://hanjoongcho.github.io/aaf-easydiary/PRIVACY)
├── google1f12e741993edc25.html   # Google Search Console 확인 파일
├── _config.yml                   # GitHub Pages(Jekyll) 설정 — 수정하지 않고 유지
├── assets/, fonts/               # 기존 정적 자산 (보존)
└── README.md
```

> `policy/`, `google1f12e741993edc25.html`, `images/aaf_dev.png`, `repo_images/`(기존 아카이브 이미지), `_config.yml`은 배포에 필요하므로 삭제·이동하지 마세요.

---

## 로컬에서 미리보기

### 1. 저장소 받기 · 브랜치 체크아웃

```bash
git clone https://github.com/AAFactory/aafactory.github.io.git
cd aafactory.github.io

# 리뉴얼은 PR 브랜치에서 작업합니다. (머지 전까지는 아래 브랜치를 체크아웃)
git fetch origin
git checkout feat/modern-renewal-2026
```

이미 클론해 둔 저장소가 있다면 `git fetch origin && git checkout feat/modern-renewal-2026`만 실행하면 됩니다.
`master`는 머지 전까지 기존 페이지만 담고 있습니다.

### 2. 로컬 HTTP 서버 띄우기 (아래 중 하나 선택)

#### 방법 A — Python 내장 서버 (가장 간단, Python 3만 있으면 됩니다)

```bash
python3 -m http.server 8000
```

- 실행 위치: 저장소 루트(`index.html`이 있는 폴더)
- 접속 주소: **http://localhost:8000/**
- 다른 포트를 쓰려면 `python3 -m http.server 8080`처럼 숫자만 바꾸면 됩니다.
- 종료: 터미널에서 `Ctrl + C`

#### 방법 B — Node.js `serve` 사용

```bash
npx serve -l 8000 .
```

- 접속 주소: **http://localhost:8000/**

#### 방법 C — VS Code 확장 Live Server

1. VS Code에서 저장소 폴더를 엽니다.
2. 확장 탭에서 **Live Server**(Ritwick Dey)를 설치합니다.
3. `index.html`을 우클릭 → **Open with Live Server** (또는 우측 하단 **Go Live**).
4. 브라우저가 자동으로 `http://127.0.0.1:5500/`으로 열립니다.

#### 방법 D — PHP 내장 서버

```bash
php -S localhost:8000
```

### 왜 `file://`로 직접 열지 말아야 하나요?

`index.html`을 파인더/탐색기에서 더블클릭해 `file:///.../index.html`로 열지 말고 **꼭 로컬 HTTP 서버로 띄워서** 확인하세요.

- 사이트의 자산은 모두 저장소 루트 기준 **상대 경로**입니다. (`repo_images/2026/...`, `images/aaf_dev.png` 등)
  GitHub Pages는 사이트를 `https://aafactory.github.io/` 루트에서 제공하므로, 같은 기준을 맞춰 주려면 HTTP 서버로 저장소 루트를 서빙해야 합니다.
  로컬에서 경로를 잘못 잡으면 이미지가 깨진 것처럼 보여 실제 배포 상태와 다른 결과를 보게 됩니다.
- 일부 브라우저는 `file://` 페이지에서 `localStorage`(한/영·테마 선택 저장)나 스크립트 로딩을 제한하거나 origin마다 따로 동작시켜, 언어·테마가 제대로 유지되지 않습니다.
  HTTP 서버(`http://localhost:8000`)에서는 배포 환경과 동일하게 동작합니다.
- 개인정보 처리방침 링크는 외부 페이지(`https://hanjoongcho.github.io/aaf-easydiary/PRIVACY`)로 새 창에서 열립니다. 기존 `policy/privacy-easydiary.md` 문서는 보존만 하며, 로컬에서 내용을 확인하려면 `http://localhost:8000/policy/privacy-easydiary.md`를 열면 됩니다.
- 브라우저 캐시·경로 문제를 피하는 것도 HTTP 서버의 장점입니다. 코드를 고친 뒤 새로고침만 하면 바로 반영됩니다.

### 접속 후 확인 포인트

`http://localhost:8000/`을 연 뒤 아래를 확인하세요.

| 확인 항목 | 방법 |
| --- | --- |
| **한/영 전환** | 상단 오른쪽 `KO` / `EN`을 눌러 프로젝트 이름·제목·설명·버튼·내비게이션·아카이브 문구가 모두 바뀌는지 확인. 프로젝트 이름은 `이지 다이어리 ↔ Easy Diary`, `구구단 게임 ↔ Times Table`, `단어장 ↔ VocaBook`, `옥토캣 워치페이스 ↔ Watchface Octocat`처럼 언어에 맞게 표시되고, Gugudan·Vocabook 스크린샷도 언어에 맞는 이미지(`en/`)로 바뀝니다. 선택은 새로고침 후에도 유지됩니다(`localStorage`). |
| **라이트/다크 모드** | 상단 오른쪽 해/달 아이콘 버튼으로 전환. OS가 다크 모드이면 첫 방문 시 자동으로 다크로 열립니다. 선택은 새로고침 후에도 유지됩니다. |
| **반응형 레이아웃** | 브라우저 창을 줄이거나 개발자 도구 기기 모드로 바꿔 모바일(390px 내외) — 태블릿 — 데스크톱(1440px)에서 카드·기능 목록·스크린샷 갤러리(가로 스크롤)가 깨지지 않는지 확인. 가로 스크롤바(overflow-x)가 생기지 않아야 합니다. |
| **이미지 로딩** | 모든 이미지가 표시되는지 확인. 콘솔에 404·에러가 없어야 합니다. |
| **내비게이션** | 상단의 `2026 ~ 현재`, `~ 2025 아카이브`로 빠른 이동. `Privacy Policy (Easy Diary)`는 `https://hanjoongcho.github.io/aaf-easydiary/PRIVACY`로 새 창에서 열립니다. `AAFactory ↗`, `hanjoongcho ↗`는 GitHub로 새 창에서 열립니다. |
| **아카이브 자산 보존** | `~ 2025 아카이브` 섹션에 기존 4개 앱과 `repo_images/` 이미지·GitHub/Releases 링크가 모두 남아 있는지 확인. |
| **스크린샷 갤러리** | 모바일·데스크톱에서 각 프로젝트 카드의 스크린샷 갤러리를 가로로 스크롤해 모든 이미지가 보이는지 확인. |

### 배포(머지 후) 미리보기

PR이 `master`에 머지되면 GitHub Pages가 자동으로 배포합니다(보통 1~2분).

- https://aafactory.github.io/
- https://hanjoongcho.github.io/aaf-easydiary/PRIVACY (개인정보 처리방침)

---

## English (local preview)

```bash
git clone https://github.com/AAFactory/aafactory.github.io.git
cd aafactory.github.io
git fetch origin && git checkout feat/modern-renewal-2026
python3 -m http.server 8000
# open http://localhost:8000/
```

Do **not** open `index.html` via `file://`. The page uses root-relative asset paths (`repo_images/...`, `images/...`), stores the KO/EN and light/dark choices in `localStorage`, and links the Easy Diary privacy policy at `https://hanjoongcho.github.io/aaf-easydiary/PRIVACY` (external, opens in a new tab). Serving the repository root over HTTP matches the deployed site; the legacy `policy/privacy-easydiary.md` text is still viewable at `http://localhost:8000/policy/privacy-easydiary.md`.

What to check:

- `KO` / `EN` toggle switches every heading, description, button, nav item and archive caption; Gugudan and Vocabook screenshots swap to the `en/` images.
- The sun/moon button switches light/dark (dark by default when the OS prefers dark); both choices persist on reload.
- Resize from 390px mobile to 1440px desktop: cards, feature grids and the horizontally scrollable screenshot galleries must not overflow.
- All images load with no console errors; `2026 ~ Present` and `~ 2025 Archive` anchors scroll correctly.
