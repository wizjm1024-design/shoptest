# 유지할 기능 체크리스트 (Wagtail 8.1 · Django 6 · Python 3.12 업그레이드)

- 기준: 현재 레거시(Wagtail 2.16 / Django 4.0)의 동작
- 범위: 유저가 쓰는 화면과 외부 연동 API만. 관리자 화면, 테스트, 초기 데이터 로딩은 제외
- 근거 경로는 `bakerydemo/` 패키지 기준 `파일:줄`
- 사용법: 업그레이드 전에 현재 서버에서 항목을 눌러 기준값을 잡고, 업그레이드 후 같은 순서로 비교한다

## A. 외부 연동 API

- [ ] `GET /api/v2/pages/`(목록)와 `/api/v2/pages/{id}/`(상세)가 응답한다. `api.py:13`
- [ ] `GET /api/v2/images/`, `/api/v2/documents/`도 응답한다. `api.py:14-15`
- [ ] 응답은 기본 필드만 담는다. 모델에 `api_fields`가 없어 본문이나 커스텀 필드는 나오지 않으며, 이 현재 계약 그대로 유지한다.
- [ ] 응답 JSON 구조(`meta`, `items`, 필드 이름)가 이전과 같다.
- [ ] 필터, 정렬, `fields=`, 페이지네이션 파라미터가 이전과 같이 동작한다.
- [ ] `/sitemap.xml`이 라이브 페이지 URL을 정상 출력한다. `urls.py:22`
- [ ] `/documents/…` 다운로드 URL이 동작한다. `urls.py:18`
- [ ] 위치 상세에서 Google Maps JS API로 지도와 마커가 뜬다. `templates/locations/location_page.html:88-109`, `settings/base.py:176`
  - 키는 코드에 박힌 데모 키라서, 운영 키는 환경 설정으로 분리해야 한다.
- [ ] 위치 목록의 "Map" 버튼이 `google.com/maps/?q=<lat_long>`를 새 탭으로 연다. `templates/locations/locations_index_page.html:28`
- [ ] 임베드 블록(oEmbed, YouTube 등)이 본문에서 렌더링된다. `base/blocks.py`
- [ ] 문의 폼 제출 시 메일이 발송된다. 현재 dev와 production 모두 콘솔 백엔드다. `settings/dev.py:5`, `settings/production.py:31`
- [ ] 운영 검색(Elasticsearch)과 캐시 연동이 유지된다. `settings/production.py:45-90`

## B. 사용자 화면

### 공통 (모든 페이지)

- [ ] 상단 메뉴가 사이트 루트의 `in_menu` 자식 페이지로 구성되고, 하위가 있으면 드롭다운이 열린다.
- [ ] 현재 위치의 메뉴가 활성 표시된다.
- [ ] 브레드크럼이 표시된다. 홈(depth ≤ 2)에서는 숨겨진다. `base/templatetags/navigation_tags.py:81`
- [ ] 푸터 문구(`FooterText` 스니펫)가 표시된다. `templates/includes/footer.html:32`
- [ ] 푸터의 GitHub·Twitter·wagtail.org 아이콘 링크 3개가 있다. `templates/includes/footer.html:8`, `:16`, `:24`
- [ ] 로그인한 편집자에게 편집 툴바(`wagtailuserbar`)가 뜬다. `templates/base.html:8`
- [ ] `<title>`은 "Wagtail demo bakery" 접두어 뒤에 `seo_title`을 쓰고, 없으면 페이지 제목을 쓴다. `templates/includes/head.html:12-21`
- [ ] 메타 description은 `search_description`에서 나온다. `templates/includes/head.html:23`
- [ ] `<body>` 클래스가 `template-<페이지 종류>`로 붙는다. CSS가 의존할 수 있다. `templates/base.html:7`
- [ ] 알림 메시지 영역이 있다(태그 페이지 리다이렉트 안내가 여기에 나온다). `templates/base.html:18-20`, `templates/includes/messages.html`
- [ ] 404와 500 커스텀 페이지가 나온다.
- [ ] `/static/`, `/media/`가 서빙되고, 이미지 렌디션(`fill-1920x600` 등)이 생성된다.
- [ ] 페이지네이션 UI가 동작한다(이전/다음, 비활성, 현재 페이지 표시). `templates/includes/pagination.html:5-31`

### 홈 `/`

- [ ] 히어로(이미지, 문구, CTA 버튼과 링크)가 표시된다.
- [ ] 본문 StreamField가 렌더링된다.
- [ ] 추천 섹션 3개가 각각 제목과 자식 페이지 4개, 3개, 6개로 표시된다. `templates/base/home_page.html:43`, `:82`, `:108`
- [ ] 프로모 영역(이미지, 제목, 텍스트)이 표시된다.

### 본문 블록 (모든 페이지 공통)

- [ ] 제목 블록이 크기 선택(`size`)을 반영한다.
- [ ] 리치텍스트 단락이 렌더링된다.
- [ ] 이미지 블록이 이미지, 캡션, 출처를 표시한다.
- [ ] 인용 블록이 본문과 출처 이름을 표시한다.
- [ ] 임베드 블록이 표시된다.

### 일반 페이지 · 갤러리

- [ ] 일반 페이지가 헤더에 이미지(너비 500)와 제목을 표시하고 본문을 렌더링한다. `templates/base/standard_page.html:5-10`
- [ ] 갤러리가 선택한 Collection의 이미지를 격자로 보여주고, 각 이미지 아래에 제목 캡션이 뜬다. `templates/tags/gallery.html:8`

### 빵 (`BreadsIndexPage` / `BreadPage`)

- [ ] 목록이 최신 게시 순으로 정렬되고 12개씩 페이지가 나뉜다. `breads/models.py:195-205`
  - 숫자가 아닌 `?page=`는 1페이지로 처리된다.
  - 범위를 넘으면 마지막 페이지로 처리된다.
- [ ] 목록 카드에 180×180 썸네일, 원산지, 종류가 표시된다. `templates/breads/breads_index_page.html:20-32`
- [ ] 페이지네이션 막대는 항목이 2개 이상일 때 나온다. `templates/breads/breads_index_page.html:41`
- [ ] 상세에 원산지, 종류, 재료 목록이 표시된다. `templates/breads/bread_page.html:32-57`

### 블로그 (`BlogIndexPage` / `BlogPage`)

- [ ] 목록이 `date_published` 내림차순이다. `blog/models.py:170-175`
- [ ] 상세에 부제목, 게시일, 저자(이름과 50×50 아바타), 태그가 표시된다. `templates/blog/blog_page.html:17-40`
- [ ] 태그 URL `…/tags/<slug>/`가 해당 태그 글만 보여준다. `blog/models.py:181-182`
- [ ] 없는 태그로 접근하면 안내 메시지를 띄우고 목록으로 리다이렉트된다.
- [ ] `…/tags/`(slug 없음)는 목록으로 리다이렉트된다.
- [ ] 목록 상단에 태그 목록이 표시된다. `blog/models.py:213`
- [ ] 관리자 미리보기(`serve_preview`)가 동작한다. `blog/models.py:200`

### 매장 (`LocationsIndexPage` / `LocationPage`)

- [ ] 목록이 제목순으로 정렬되고 카드에 주소와 "Map" 버튼이 있다. `templates/locations/locations_index_page.html:27-28`
- [ ] 상세에 주소가 줄바꿈을 살려 표시된다. `templates/locations/location_page.html:70`
- [ ] 영업시간이 요일별로 표시된다. 휴무 요일은 "Closed", `<time itemprop>` 마크업 포함. `templates/locations/location_page.html:45-58`
- [ ] "currently open / currently closed" 문구가 맞게 나온다. `templates/locations/location_page.html:22-26`
- [ ] `is_open`은 서버 현지 시각(naive)으로 판단하고 `closed` 플래그는 보지 않는다. 이 결과를 업그레이드 후에도 같게 유지한다. `locations/models.py:185-186`
- [ ] `lat_long`(쉼표 구분)을 좌표로 쓴다. `locations/models.py:203-204`

### 검색 `/search/?q=`

- [ ] 헤더 검색창이 `/search`(슬래시 없음)로 GET 요청하고 파라미터 이름은 `q`다. 슬래시 보정 리다이렉트 후에도 `?q=`가 유지돼야 한다. `templates/includes/header.html:15`, `urls.py:20`
- [ ] DB 백엔드에서는 블로그, 빵, 매장만 검색된다. `search/views.py:23-33`
- [ ] Elasticsearch 설정 시에는 모든 라이브 페이지가 검색된다. `search/views.py:17-21`
- [ ] 검색 필드가 맞다.
  - 블로그와 빵: 제목과 본문. `blog/models.py:91`, `breads/models.py:143`
  - 매장: 제목, 주소, 본문. `locations/models.py:160-163`
- [ ] 결과가 10개씩 페이지가 나뉘고, 숫자가 아니거나 범위를 넘는 `?page=`도 안전하게 처리된다.
- [ ] 결과 라벨이 "Blog post / Location / Bread"로 구분된다(그 외 종류는 "Bread").
- [ ] 검색어가 없으면 "You didn't search for anything!", 결과가 없으면 "No results found"가 나온다.
- [ ] 검색어 이력(`Query.get`, `add_hit`)이 기록된다. `search/views.py:38`, `:41`

### 문의 폼 (`FormPage`)

- [ ] 관리자가 정의한 필드가 렌더링되고, 필수 표시와 오류 메시지가 나온다. `templates/base/form_page.html`
- [ ] CSRF가 적용된다.
- [ ] 제출 시 이메일이 발송된다(from, to, subject 설정값).
- [ ] 제출 후 감사 페이지(`thank_you_text`)가 표시된다. `templates/base/form_page_landing.html:10`
- [ ] 제출 데이터가 저장되고 관리자에서 조회된다.

### 리다이렉트

- [ ] 관리자가 등록한 리다이렉트가 동작한다(`RedirectMiddleware`). `settings/base.py:87`

## C. 목록에서 뺀 것

- `/django-admin/`, `/admin/`: 유저 화면이 아니라서 제외
- `templates/search/search_box.html`(파라미터 `query`), `templates/tags/sidebar_menu.html`, `templates/tags/table_of_contents_menu.html`: 어디서도 쓰지 않는 죽은 코드
- `favicon.ico`, `/test404/`, `/test500/`: `DEBUG`일 때만 열림. `urls.py:39-48`
- `wagtail.contrib.search_promotions`: 설치돼 있지만 화면 코드에서는 쓰지 않음. `settings/base.py:44`
- "언어 3개(en/de/ar)와 RTL": 언어 전환 UI, 언어별 URL, `dir=`가 코드에 없어 제외

## D. 확인이 필요한 곳

- 코드를 읽어 만든 목록이라, 실제 화면에서 한 번씩 눌러 보며 기준을 잡는다. 특히 매장의 열림/닫힘 문구와 `/search` 리다이렉트는 코드만으로는 결과가 보이지 않는다.
- 목록에 넣을지 뺄지는 화면에서 보고 정한다.
