# 검증 기준 — bakerydemo를 새 판으로 올린다

- 검증 기준 = 올리기 전후에 바뀌면 안 되는 기능과, 「됐다」고 볼 기준의 목록이다. 요청은 `notes/request.md`, 지킬 기능 체크리스트는 `notes/keep.md`, 문제 기록은 `notes/problems.md`다. 이 문서는 그 셋과 `CLAUDE.md`를 묶는다.
- 기대값은 업무 규칙으로 계산한 값이 아니라 **2022년 원본이 실제로 낸 출력**이다(git 태그 `legacy-start`, 커밋 `e6ce35a`). 지금 원본에서 떠 둔 값이 기준이다.
- 기대값 파일은 `tests/expected/`에 둔다. Claude는 이 폴더를 읽기만 하고 쓰지 않는다(`CLAUDE.md` 「폴더」). 파일은 사람이 원본에서 떠 둔다. 지금은 `tests/` 폴더가 없다.
- 표의 번호(K1~K8)는 `notes/request.md`의 「유지할 기능」 순서와 같다. 「기능 한 줄 → 기대값 파일 → 확인」을 잇는 고리다.

## 목표

- 목표 판: Wagtail 8.1 · Django 6 · Python 3.12. 목표 판으로 한 번에 올린다(`CLAUDE.md` 「공통 규칙」).
- 원본 판: Wagtail 2.16.3 · Django 4.0.10 · Python 3.10.22(`.venv`, 고정 목록 `..\setup\lock-2022.txt`).
- 지킬 것: `notes/request.md`의 「유지할 기능」 8개. `notes/keep.md`에는 요청 밖의 항목(푸터 링크, sitemap, 검색어 기록 등)이 더 있다. 그 항목을 지킬지는 사람이 정하는 중이라 이 문서의 완료 기준에는 넣지 않았다.

## 유지할 기능 (원본의 출력)

원본 DB(`bakerydemodb`)를 읽기 전용으로 열어 본 값이다(2026-12-15). 값이 비어 있는 칸은 아직 원본에서 뜨지 않은 것이다.

| 번호 | 지킬 기능 (`request.md`) | 원본의 출력 | 기대값 파일(사람이 만든다) | 근거 |
|---|---|---|---|---|
| K1 | 메뉴: 홈과 위 메뉴로 모든 화면에 간다. 좁은 화면에서는 ☰ 단추로 메뉴가 열린다 | 위 메뉴 6개: Breads · Locations · Blog · Gallery · Contact Us · About. 홈은 메뉴에 없고 로고(`/`)로 간다 | `tests/expected/menu.html` | `bakerydemo/templates/includes/header.html:7-13`·`:23`, 메뉴는 `show_in_menus` 페이지 |
| K2 | 블로그: 글 목록의 순서가 그대로이고, 태그를 누르면 그 태그의 글만 남는다 | 글 6개, 태그 13개. 목록은 `date_published` 내림차순. 태그 화면은 정렬 지정이 없다 | `tests/expected/blog-list.html` · `blog-tag-<slug>.html` | `bakerydemo/blog/models.py:173`·`:206-210` |
| K3 | 빵: 빵마다 원산지와 종류가 보인다 | 빵 11개(한 페이지에 12개까지) | `tests/expected/breads.html` | `bakerydemo/templates/breads/breads_index_page.html:27-32`, `bread_page.html:32-43` |
| K4 | 매장: 영업시간과 영업 상태 문구가 보인다 | 매장 6개, 영업시간 행 42개. 열림/닫힘 문구는 현재 시각에 따라 바뀐다. 기대값을 뜰 때 시각을 적어 둔다 | `tests/expected/locations.html` | `bakerydemo/locations/models.py:185-186`, `location_page.html:22-26` |
| K5 | 검색: 검색하면 맞는 글 · 빵 · 매장이 나온다 | 검색어 목록은 아직 정하지 않았다 | `tests/expected/search-<검색어>.html` | `bakerydemo/search/views.py:23-33` |
| K6 | 문의: 문의를 보내면 감사 화면이 뜬다 | Contact Us 폼 1개, 지금 DB에 제출 1건. 제출하면 DB에 쓰이므로 사본 DB에서만 한다 | `tests/expected/contact-thanks.html` | `bakerydemo/templates/base/form_page_landing.html:10` |
| K7 | 외부 연동 API: `/api/v2/pages/` 응답의 항목 이름과 값이 그대로다 | `meta.total_count` 30. 항목 키 `id` · `meta{type, detail_url, html_url, slug, first_published_at, locale}` · `title`. URL 값의 호스트는 DB의 사이트 설정 `127.0.0.1:8000`이다 | `tests/expected/api-pages.json` | `bakerydemo/api.py:13` |
| K8 | 데이터: DB의 페이지와 이미지가 그대로다 | 페이지 31개(루트 포함, 라이브 30), 이미지 37개, 렌디션 16개 | `tests/expected/data-counts.json` | 셋업 기록 `..\.tools\state\data.json`(페이지 31 · 이미지 37) |

## 완료 기준 (「됐다」의 조건)

아래를 모두 채우면 됐다. 하나라도 못 채우면 멈추고 알린다(`CLAUDE.md` 「공통 규칙」).

| 번호 | 조건 | 확인 수단 | 지금 가능한가 |
|---|---|---|---|
| D1 | 목표 판이 설치돼 있다: Python 3.12.x · Wagtail 8.1.x · Django 6.0.x | 새 가상환경의 `pip list` | 새 가상환경이 아직 없다 |
| D2 | 앱이 뜬다: `manage.py check`가 오류 없이 끝난다 | `.\.venv\Scripts\python.exe manage.py check`(새 가상환경으로) | 원본 판에서는 통과한다 |
| D3 | 마이그레이션이 비어 있다: `makemigrations --check --dry-run`이 "No changes"다 | `manage.py makemigrations --check --dry-run` | 목표 판에서 확인해야 한다 |
| D4 | 테스트가 돌고 모두 통과한다. `Ran 0 tests`는 통과로 세지 않는다. 테스트 수는 K1~K8을 모두 덮어야 한다(8개 이상) | `manage.py test`의 `Found N test(s)`와 끝 줄 | 지금은 테스트가 0개라 `OK`가 나온다 |
| D5 | K1~K8마다 원본의 출력(`tests/expected/`)과 같다 | 테스트가 기대값 파일과 견준 결과 | 기대값 파일이 아직 없다 |
| D6 | 데이터가 그대로다: 페이지 31 · 이미지 37, 본문이 비지 않는다 | 사본 DB를 연 앱에서 개수와 본문 확인 | 사본 DB가 아직 없다 |
| D7 | 원본이 그대로다: 원본 `.venv`의 패키지가 `lock-2022.txt`와 같고, 원본 `bakerydemodb`의 지문이 기록된 값과 같다 | `..\setup\check_setup.py`의 가상환경 줄, DB 지문 비교 | 지문이 아직 기록돼 있지 않다 |
| D8 | 사람이 화면에서 K1~K8을 확인했다 | 목표 판 서버(포트 8040)에서 직접 | — |

## 변경 범위

### 고칠 파일 (`notes/problems.md`의 문제에서 나온 것)

| 구분 | 파일 | 문제 |
|---|---|---|
| 배포 · 요구사항 | `requirements/base.txt` · `requirements/production.txt` · `runtime.txt` · `Dockerfile` (`requirements/`는 묻고 고친다) | PR-01 · PR-08 · PR-09 |
| 설정 | `bakerydemo/settings/base.py` · `dev.py` · `production.py` | PR-01 · PR-04 · PR-06 · PR-08 |
| 앱 코드 | `bakerydemo/urls.py` · `bakerydemo/base/blocks.py` · `base/models.py` · `base/wagtail_hooks.py` · `base/templatetags/navigation_tags.py` · `base/management/commands/load_initial_data.py` · `blog/models.py` · `breads/models.py` · `locations/models.py` · `search/views.py` | PR-02 · PR-04 · PR-05 · PR-12 |
| 마이그레이션 | `bakerydemo/base/migrations/` · `blog/migrations/` · `breads/migrations/` · `locations/migrations/`의 `wagtail.core.*` import | PR-03 · PR-10 |

고칠 파일은 문제마다 `notes/analysis-<문제 번호>.md`의 「수정 파일」에서 확정한다. 이 표는 후보다.

### 고치지 않을 파일

| 파일 | 이유 |
|---|---|
| `tests/expected/**` | 원본의 출력이 기준이다(`CLAUDE.md`) |
| `.venv/` | 원본 가상환경이다. 목표 판은 다른 이름의 새 가상환경에 설치한다(판단 필요, 아래 참고) |
| `bakerydemodb` | 원본 판이 쓴 작업본 DB다. 확인은 사본 DB로 한다(판단 필요) |
| `bakerydemo/templates/**` · `bakerydemo/static/**` | 유저가 보는 화면이다. 문제 기록에서 고칠 문제로 오른 것이 없다. 필요해 보이면 먼저 묻는다 |
| `bakerydemo/base/fixtures/**` · `bakerydemo/media/**` | 원본 데이터다 |
| `notes/problems.md` · `notes/request.md` | 무엇을 올릴지, 무엇을 지킬지는 사람이 정한다 |
| `.claude/settings.json` · `.claude/settings.local.json` | 권한 규칙이다. `fix-issue`가 수정 허용을 더하고 뺄 때만 `settings.local.json`을 고친다 |

- 판단 필요: `CLAUDE.md`는 앱 Python을 `.\.venv\Scripts\python.exe`로 적었다. 목표 판(Python 3.12)을 그 안에 설치하면 원본을 되돌릴 수 없다. 새 가상환경 이름과 DB 사본 위치를 정하고 `CLAUDE.md` 「실행 환경」에 적어야 한다.
