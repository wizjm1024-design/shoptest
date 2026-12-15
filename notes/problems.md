# 문제 기록 초안 (Wagtail 8.1 · Django 6 · Python 3.12 업그레이드)

이 문서는 초안이다. 무엇을 올릴지는 직접 고른다. 코드는 고치지 않았다.

- 기준 문서: `notes/gap.md`(차이 분석), `notes/keep.md`(지킬 기능). `notes/request.md`는 0바이트라 읽을 내용이 없었다.
- 문제로 올린 줄: 올리기를 막는 줄, 그리고 `keep.md`의 기능을 깨뜨릴 수 있는 줄.
- 출처 표기: `gap.md B3`처럼 쓴 것은 `gap.md`의 해당 줄이다. "후속 조사"는 `gap.md`를 쓴 뒤 공식 문서와 Wagtail 8.1.1 휠을 다시 읽어서 나온 줄이고 `gap.md`에는 없다. 아래 별도 구역(PR-13~PR-17)에 모았다.
- 확인 표기: **확인** = 8.1.1 휠이나 공식 문서에서 직접 본 것, **추측** = 직접 확인하지 못한 것.
- 근거 경로는 `bakerydemo/` 패키지 기준이고, 요구사항·배포 파일은 저장소 루트 기준이다.
- 확인 방법의 주소는 현재 실행 중인 레거시 서버(`http://127.0.0.1:8040`)와 업그레이드 후 같은 주소를 비교하는 것을 전제로 한다. 전후 비교용 기준은 업그레이드 전에 먼저 떠 둔다.

## 얽힌 묶음 (함께 풀어야 하는 문제)

| 묶음 | 문제 | 왜 얽혔나 |
|---|---|---|
| A. 앱이 뜨기 위한 최소 조건 | PR-01, PR-02, PR-03, PR-04 | 패키지를 올리면 `wagtail.core` import가 코드와 마이그레이션 양쪽에서 동시에 실패한다. 한쪽만 고치면 `manage.py check`가 계속 멈춘다. |
| B. 검색 | PR-05, PR-06, PR-07 | 같은 `search/views.py`와 검색 백엔드 설정을 건드린다. 운영 검색 서버 버전(ES/OpenSearch)을 정해야 PR-07의 색인 문제와 PR-06의 백엔드 이름이 같이 정해진다. |
| C. 운영 저장소·의존성 | PR-08, PR-09 | `STORAGES` 설정은 whitenoise와 django-storages의 버전이 맞아야 동작한다. 패키지만 올리면 설정이 조용히 무시된다. |
| D. 본문 데이터 | PR-10 (+ PR-01, PR-03) | 문서는 한 번에 한 feature release씩 올리라고 권한다. 그 중간 단계마다 마이그레이션이 필요해서 PR-03과 PR-01의 순서가 PR-10에 영향을 준다. |

## 문제 목록

### PR-01. 실행 환경과 버전 상한이 8.1을 막는다 (막음, 묶음 A·D)
- 출처: `gap.md B1`, `B2`
- 근거
  - `runtime.txt:1`(3.10.2), `Dockerfile:1`·`:33`(3.9). `.venv`는 Python 3.10.22.
  - `requirements/base.txt:1`(Django<4.1), `:3`(wagtail<2.17), `:4`(wagtailfontawesome<1.2), `:5`(debug-toolbar<4).
  - wagtail 8.1.1은 Python ≥3.11, Django ≥5.2를 요구한다(휠 메타데이터, 확인). 지원 표는 Django 5.2/6.0/6.1, Python 3.11~3.15(`upgrading.html`). Django 6.0은 Python 3.12~3.14(Django 6.0 노트).
  - 이 PC에는 Python 3.12가 없다(`py -0`에 3.13만 보임, 확인). `py -3.12 ..\setup\kituv.py ...`는 지금 그대로는 실행되지 않는다.
- 영향 기능: 전체
- 얽힘: 묶음 A. 문서는 Django/Python 업그레이드를 Wagtail와 별도 단계로 하라고 권한다(`upgrading.html`). 단계 순서를 이 문제에서 정해야 PR-10도 정해진다.
- 완료 상태: `.venv`가 Python 3.12.x이고 `pip list`에 wagtail 8.1.x, django 6.0.x가 보인다. `runtime.txt`와 `Dockerfile`이 3.12를 가리키고, `requirements`에 8.1을 막는 상한이 남아 있지 않다.
- 직접 확인
  1. `py -0`에 3.12가 있는지 본다(없으면 설치가 선행 조건).
  2. `.\.venv\Scripts\python.exe -c "import sys,wagtail,django;print(sys.version,wagtail.__version__,django.__version__)"`
  3. `py -3.12 ..\setup\kituv.py pip check -p .venv`가 충돌 없이 끝나는지 본다.

### PR-02. `wagtail.core`·패널 모듈이 사라져 모델이 로딩되지 않는다 (막음, 묶음 A)
- 출처: `gap.md B3`, `B4`, `B5`
- 근거
  - `wagtail.core` import: `base/blocks.py:3`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9`·`:11`, `base/templatetags/navigation_tags.py:3`, `search/views.py:5`, `urls.py:9`, `base/management/commands/load_initial_data.py:8`, `settings/base.py:60`.
  - `edit_handlers` import: `base/models.py:8`·`:19`, `blog/models.py:13`·`:16`·`:18`, `breads/models.py:7`·`:14`, `locations/models.py:10`·`:13`.
  - 없어진 패널 클래스 사용: `ImageChooserPanel`, `StreamFieldPanel`, `SnippetChooserPanel`(`base/models.py:60`·`:129`·`:253`·`:261`·`:265`·`:320`·`:356-357`, `blog/models.py:38`·`:82-83`·`:156`, `breads/models.py:126-128`·`:174`, `locations/models.py:123`·`:169-170` 등).
  - 8.1.1 휠에 `wagtail/core/`, `wagtail/admin/edit_handlers`, `wagtail/snippets/edit_handlers`가 없고 이미지 쪽은 비교용 클래스뿐이다(확인). 문서상 `wagtail.core`·`edit_handlers`·chooser panel은 5.0에서 제거됐다(5.0 노트).
- 영향 기능: 전체(앱이 기동하지 않음)
- 얽힘: 묶음 A. PR-03(마이그레이션)과 같은 경로 문제라서 둘 다 풀려야 `check`가 통과한다.
- 완료 상태: 저장소 안에서 `wagtail.core`, `edit_handlers`, `ImageChooserPanel`, `StreamFieldPanel`, `SnippetChooserPanel`이 더는 검색되지 않고, `manage.py check`가 모델 로딩 단계에서 멈추지 않는다.
- 직접 확인
  1. 저장소에서 위 이름들을 검색해 남은 곳이 없는지 본다(`migrations/` 제외, 마이그레이션은 PR-03).
  2. `.\.venv\Scripts\python.exe manage.py check`

### PR-03. 기존 마이그레이션이 `wagtail.core.*`를 import한다 (막음, 묶음 A·D)
- 출처: `gap.md B6`
- 근거: `base/migrations/0001_initial.py:8-9`, `0002_auto_20170329_0055.py:6-7`, `blog/migrations/0001_initial.py:10-11`, `blog/migrations/0003_auto_20170329_0055.py:6-7`, `breads/migrations/0001_initial.py:8-9`, `breads/migrations/0003_auto_20170329_0055.py:6-7`, `locations/migrations/0001_initial.py:9-10`. 8.1.1 휠은 `wagtailcore` 0032, `wagtailimages` 0018 같은 옛 마이그레이션 이름을 유지하므로 기존 DB와의 연결 자체는 이어진다(확인).
- 영향 기능: 전체(`check`, `migrate`, `makemigrations`가 모두 ImportError로 멈춤)
- 얽힘: 묶음 A(PR-02와 동시에), 묶음 D(PR-10의 변환은 이 마이그레이션 위에서 돌아간다).
- 완료 상태: 현재 DB 사본에 `migrate`가 오류 없이 끝나고, 같은 사본에 `makemigrations --check`가 "No changes"를 낸다.
- 직접 확인: 운영 DB를 쓰지 말고 `bakerydemodb`(SQLite, `settings/base.py:116-120`) 사본으로 `migrate`와 `makemigrations --check`를 돌린다.

### PR-04. `modeladmin`이 코어에서 제거돼 관리자 메뉴가 사라진다 (막음, 묶음 A)
- 출처: `gap.md B7`, `R4`
- 근거: `settings/base.py:57`, `base/wagtail_hooks.py:1`. 6.0에서 `wagtail.contrib.modeladmin` 제거(6.0 노트), 8.1.1 휠에 없음(확인). 대체 `wagtail-modeladmin 2.5.0`은 Wagtail 7·8, Django 5.2~6.1 지원을 표기한다(휠 메타데이터, 확인).
- 영향 기능: 유저 화면 기능은 아님. 관리자 메뉴 "Bread Categories", "People", "Footer Text"가 해당한다. `Footer Text`는 푸터 문구(`keep.md` 공통)의 편집 경로다.
- 얽힘: 묶음 A(앱 등록과 import가 한꺼번에 바뀜).
- 완료 상태: 관리자 왼쪽 메뉴에 위 세 항목이 이전처럼 보이고, 각 항목에서 목록과 편집이 열린다.
- 직접 확인: `/admin/`에 로그인해 메뉴를 열고 세 항목을 눌러 본다. 푸터 문구를 고쳐 푸터에 반영되는지도 본다.

### PR-05. `Query` 위치 이동과 검색어 이력 (막음, 묶음 B)
- 출처: `gap.md B8`, `R3`
- 근거: `search/views.py:6`(`from wagtail.search.models import Query`), `:38`·`:41`(`Query.get`, `add_hit`). 8.1에서는 `wagtail.contrib.search_promotions.models`에 있고(휠, 확인) `settings/base.py:44`에 그 앱이 이미 설치돼 있다. 문서는 5.0에서 이동했고 기존 기록은 `copy_daily_hits_from_wagtailsearch`로 옮기라고 안내한다(5.0 노트).
- 영향 기능: 검색 — "검색어 이력(`Query.get`, `add_hit`)이 기록된다"
- 얽힘: 묶음 B. 이력이 어느 테이블에 쌓이는지는 PR-07의 검색 구성과 함께 확인한다.
- 완료 상태: `/search/?q=...`가 오류 없이 열리고, 검색할 때마다 `Query` 행이 쌓이며 업그레이드 전의 기록도 남아 있다.
- 직접 확인: `manage.py shell`에서 `Query.objects.count()`를 전후로 비교한다(import 경로는 레거시 `wagtail.search.models`, 8.1 `wagtail.contrib.search_promotions.models`). 검색 한 번 뒤에 `count`가 늘고 `hits`가 올라가는지 본다.

### PR-06. Elasticsearch 5 백엔드가 제거돼 운영 검색이 안 뜬다 (막음, 묶음 B·C)
- 출처: `gap.md B9`
- 근거: `settings/production.py:51`(`RequestsHttpConnection`), `:54`(`wagtail.search.backends.elasticsearch5`), `requirements/production.txt:2`(`elasticsearch==5.5.3`). ES5/6 백엔드는 6.0에서 제거(6.0 노트), 8.1.1 휠에는 elasticsearch7/8/9, opensearch2/3만 있다(확인). `RequestsHttpConnection`이 새 ES 클라이언트에도 있는지는 추측. `search/views.py:17`은 백엔드 이름에 "elasticsearch"가 들어 있는지로 분기해서, opensearch 백엔드를 고르면 DB 검색 경로로 빠질 수 있다(추측).
- 영향 기능: 검색 — "Elasticsearch 설정 시에는 모든 라이브 페이지가 검색된다", 운영 검색 연동
- 얽힘: 묶음 B(PR-07), 묶음 C(운영 환경 변수와 AWS 인증 설정이 같이 있음).
- 완료 상태: 운영 검색 서버 종류와 버전이 정해져 있고, 그 서버를 향한 검색에서 `keep.md`의 "모든 라이브 페이지 검색" 동작이 재현된다.
- 직접 확인: 운영과 같은 ES/OpenSearch 인스턴스를 연결한 환경에서 `/search/?q=<일반 페이지 제목>`을 검색해 블로그·빵·매장이 아닌 페이지도 나오는지 본다. 인스턴스가 없으면 이 문제는 "정해지지 않음"으로 남는다.

### PR-07. DB 검색 결과가 비어 보일 수 있다 (위험, 묶음 B)
- 출처: `gap.md R2`
- 근거: `settings/base.py:179-184`(`wagtail.search.backends.database`), `search/views.py:21`·`:26-33`. 8.1.1 휠에는 `wagtail/search/models.py`에 `IndexEntry` 모델이 있다(확인). 마이그레이션 후 색인을 다시 만들어야 하는지는 공식 문서에서 못 찾았다. 결과가 비어 보일 수 있다는 점은 추측.
- 영향 기능: 검색 — DB 백엔드의 대상(블로그·빵·매장), 검색 필드(제목·본문·주소), 결과 개수·페이지네이션
- 얽힘: 묶음 B(어느 백엔드를 쓰는지에 따라 달라짐).
- 완료 상태: 업그레이드 전후로 같은 검색어의 결과 건수와 순서가 같다(순서가 달라지면 이유를 설명할 수 있다).
- 직접 확인: 업그레이드 전에 `/search/?q=bread`, 매장 주소 일부, 블로그 본문 단어로 검색한 결과 건수를 적어 둔다. 업그레이드 후 같은 검색어를 돌려 비교한다.

### PR-08. 저장소 설정 이름이 제거돼 운영 정적 파일·업로드 설정이 조용히 무시된다 (막음, 묶음 C)
- 출처: `gap.md B10`, `R9`
- 근거: `settings/production.py:91-92`(WhiteNoise, `STATICFILES_STORAGE`), `:94-101`(S3, `DEFAULT_FILE_STORAGE`), `:103-110`(GCS, `DEFAULT_FILE_STORAGE`), `:100`(`MEDIA_URL`). 두 설정은 Django 5.1에서 제거됐고 `STORAGES`로 대체됐다(Django 5.1 노트, 확인). 서버가 안 뜨는 것은 아니라서 눈에 띄지 않는다.
- 영향 기능: 운영의 정적 파일 서빙, 업로드 이미지와 문서 URL(API 응답 포함), 이미지 렌디션(대부분의 화면)
- 얽힘: 묶음 C. PR-09의 whitenoise·django-storages 버전이 `STORAGES`를 받아야 한다.
- 완료 상태: 환경변수 `AWS_STORAGE_BUCKET_NAME` 또는 `GS_BUCKET_NAME`을 켠 환경에서 새 업로드가 버킷에 저장되고 이미지 URL이 이전과 같은 도메인 형태를 유지한다. 정적 파일은 해시 이름으로 서빙된다.
- 직접 확인: 운영과 같은 환경변수로 이미지를 새로 올려 본다. 올린 이미지의 URL이 버킷 도메인인지, 로컬 `/media/`인지 `/api/v2/images/` 응답과 화면에서 본다. `collectstatic`을 돌린 뒤 정적 파일 URL에 해시가 붙는지 본다.

### PR-09. 오래된 운영 의존성이 Python 3.12·Django 6에서 동작하는지 모른다 (막음 추정, 묶음 C)
- 출처: `gap.md B11`
- 근거: `requirements/production.txt:4`(dj-database-url 0.4.1), `:5`(uwsgi>=2.0.17,<2.1), `:6`(psycopg2>=2.7,<3.0), `:7`(whitenoise>=5.0,<5.1), `:8`(boto3==1.9.189), `:9`(google-cloud-storage==1.20.0), `:10`(django-storages<1.9), `:12`(botocore<1.13), `:14`(django-redis==5.2.0), `:15`(django_cache_url==2.0.0), `base.txt:2`(django-dotenv). PyPI에서 확인한 최신판의 표기: whitenoise 6.12.0은 Django 5.0~6.0, django-redis 7.0.0은 Django ≥5.2, django_cache_url 3.4.6은 Django 6.0, dj-database-url 3.1.2는 Django 6, django-storages 1.14.6은 Django 5.1까지. Django 6.0 노트는 psycopg2 2.9.9부터 Python 3.12 호환으로 적었다. 위 고정판이 실제로 동작하지 않는다는 것은 추측이다.
- 영향 기능: 운영 DB 연결, 캐시, 정적 파일, 업로드(→ PR-08)
- 얽힘: 묶음 C.
- 완료 상태: 운영 의존성이 Python 3.12·Django 6에서 설치되고 `manage.py check --deploy`가 의존성 때문에 실패하지 않는다. 운영과 같은 설정으로 한 번 기동해 DB, 캐시, 정적 파일이 동작한다.
- 직접 확인: 새 가상환경에 `requirements/production.txt`를 설치해 오류가 나는 줄을 본다(이 확인은 설치를 수반하므로 그때 직접 판단해서 실행한다). 운영과 같은 환경변수로 `DJANGO_SETTINGS_MODULE=bakerydemo.settings.production`을 켜고 `manage.py check --deploy`.

### PR-10. 본문(StreamField) 데이터 변환 경로가 정해지지 않았다 (위험 최대, 묶음 D)
- 출처: `gap.md R1`
- 근거: `base/models.py:124`·`:174`·`:306`·`:350`, `blog/models.py:70`, `breads/models.py:101`, `locations/models.py:142`. 문서: 3.0에서 `use_json_field=True`를 붙이고 마이그레이션하라고 안내했고, 5.0에서 필수가 됐으며 6.0에서 불필요해졌다(3.0·5.0·6.0 노트). 기존 텍스트 저장 데이터를 변환하는 절차는 읽은 문서에서 못 찾았다. 8.1.1 `StreamField`는 `use_json_field`를 무시한다(휠, 확인). 문서는 한 번에 한 feature release씩 올리라고 권하므로 2.16에서 8.1로 한 번에 가는 경로는 권장되지 않는다(`upgrading.html`).
- 영향 기능: 본문이 있는 모든 화면(홈, 일반, 갤러리, 빵 상세, 블로그 상세, 매장 상세, 문의 폼) — 제목 블록, 리치텍스트, 이미지, 인용, 임베드
- 얽힘: 묶음 D. PR-01(단계 순서), PR-03(마이그레이션)과 순서를 맞춰야 한다. 실패하면 되돌리기 어려운 데이터 손상이다.
- 완료 상태: 업그레이드한 DB 사본에서 모든 페이지의 본문 블록 5종이 업그레이드 전과 같은 내용으로 렌더링된다.
- 직접 확인
  1. `bakerydemodb`를 복사해 둔다.
  2. 업그레이드 전에 홈, 일반 페이지, 갤러리, 빵·블로그·매장 상세, 문의 폼의 HTML을 저장한다(`curl`로 받아서 파일로).
  3. 복사본으로 업그레이드를 진행한 뒤 같은 주소의 HTML을 받아 비교한다. 본문 블록이 비거나 이스케이프되어 보이면 실패다.

### PR-11. 외부 API(`/api/v2/…`) 응답 구조가 달라질 수 있다 (위험)
- 출처: `gap.md R5`
- 근거: `api.py:13-15`(pages, images, documents 등록), `settings/base.py:62`(`rest_framework`). 모델에 `api_fields`가 없어 기본 필드만 나온다. 8.1에서 v2는 변경이 없다고 문서에 있지만, 의존성은 DRF ≥3.18, django-ninja, pydantic으로 바뀌었다(휠, 확인). v2는 8.2부터 deprecation 경고, 9.0에서 제거 예정이다(8.1 노트).
- 영향 기능: 외부 연동 API 전부(pages 목록·상세, images, documents, 필터·정렬·`fields=`·페이지네이션)
- 얽힘: PR-08(이미지·문서 URL이 응답에 들어감).
- 완료 상태: 업그레이드 전후 같은 요청의 JSON 구조가 같다. 달라지는 점이 있으면 이유와 영향이 기록돼 있다.
- 직접 확인: 업그레이드 전에 `/api/v2/pages/`, `/api/v2/pages/<id>/`, `/api/v2/images/`, `/api/v2/documents/`와, 필터·정렬·`fields=` 쿼리를 붙인 요청 몇 개의 JSON을 파일로 저장한다. 업그레이드 후 같은 요청을 받아 `diff`한다.

### PR-12. 블로그 관리자 미리보기가 맞는지 모른다 (위험 추측)
- 출처: `gap.md R6`
- 근거: `blog/models.py:200`(`serve_preview` 재정의). 4.0에서 `serve_preview`가 `PreviewableMixin`으로 분리됐고(4.0 노트) 8.1.1 `RoutablePageMixin`에도 `serve_preview`가 있다(휠, 확인). 재정의가 아직 맞는지는 추측.
- 영향 기능: 블로그 — "관리자 미리보기(`serve_preview`)가 동작한다"
- 얽힘: 없음.
- 완료 상태: 관리자에서 블로그 인덱스와 글의 Preview가 열리고 실제 화면과 같은 목록·본문이 보인다.
- 직접 확인: `/admin/`에서 블로그 목록 페이지와 글 하나의 편집 화면으로 가 Preview를 눌러 전후를 비교한다.

## 후속 조사에서 나온 줄 (gap.md에는 없음)

이전 줄들과 같은 형식이다. 올릴지는 직접 정한다.

### PR-13. sitemap 항목이 늘 수 있다 (위험)
- 출처: 후속 조사(8.1 노트)
- 근거: `urls.py:22`(`sitemap`), `settings/base.py:189`(`WAGTAIL_I18N_ENABLED = True`). 8.1에서 i18n이 켜져 있으면 sitemap이 모든 로케일을 포함하고 alternate 링크를 붙인다(8.1 노트, 확인).
- 영향 기능: 외부 연동 — "`/sitemap.xml`이 라이브 페이지 URL을 정상 출력한다"
- 얽힘: 없음.
- 완료 상태: 의도한 URL 집합이 `/sitemap.xml`에 들어 있다. 늘어난 항목이 있으면 의도한 것이라고 판단한 기록이 있다.
- 직접 확인: 전후 `/sitemap.xml`의 `<url>` 개수와 `alternate` 링크 유무를 비교한다.

### PR-14. 페이지 이동 시 리다이렉트 자동 생성이 달라진다 (위험)
- 출처: 후속 조사(8.1 노트)
- 근거: `settings/base.py:46`(`wagtail.contrib.redirects`), `:87`(`RedirectMiddleware`). 8.1에서 자동 생성은 라이브 페이지 이동·이름 변경에만 한정되고, 예전 동작은 `WAGTAILREDIRECTS_AUTO_CREATE='always'`로 복원한다(8.1 노트).
- 영향 기능: 리다이렉트 — 관리자가 등록한 리다이렉트는 유지되어야 하고, 자동 생성분은 동작이 바뀔 수 있다.
- 얽힘: 없음.
- 완료 상태: 이미 등록된 리다이렉트가 이전처럼 동작하고, 자동 생성이 필요한 경우의 기대 동작이 정해져 있다.
- 직접 확인: 업그레이드 전 등록된 리다이렉트 주소 몇 개를 적어 두고 전후로 접속해 이동하는지 본다. 사본 DB에서 라이브 페이지의 주소(slug)를 바꾸고 옛 주소가 이동하는지도 본다.

### PR-15. 이미지 렌디션 형식이 달라질 수 있다 (위험)
- 출처: 후속 조사(8.0 노트)
- 근거: `{% image %}` 사용처 전반(예: `templates/base/home_page.html:7`, `templates/blocks/image_block.html:4`, `templates/breads/breads_index_page.html:20`). 8.0에서 AVIF/WebP가 PNG로 변환되지 않는 것이 기본으로 바뀌었다. 예전처럼 하려면 `WAGTAILIMAGES_FORMAT_CONVERSIONS`로 복원한다(8.0 노트).
- 영향 기능: 이미지가 나오는 모든 화면(홈 히어로, 빵·블로그·매장 카드와 상세, 갤러리, 이미지 블록)
- 얽힘: PR-08(저장소 URL).
- 완료 상태: 이미지가 모든 화면에서 깨지지 않고 보이고, 확장자가 달라졌다면 의도한 것이다.
- 직접 확인: 업그레이드 전후로 홈 히어로와 빵 목록 카드의 `<img>` URL 확장자를 비교한다. WebP/AVIF 원본이 데이터에 있는지도 본다.

### PR-16. 문의 폼의 입력 검증과 제출 데이터 (위험)
- 출처: 후속 조사(3.0 노트, Django 6.0 노트)
- 근거: `base/models.py:330-363`(`FormField`, `FormPage`). 3.0부터 `AbstractEmailForm`이 from/to 주소를 검증한다(3.0 노트). Django 6.0에서 `forms.URLField` 기본 스킴이 `https`로 바뀌었다(Django 6.0 노트). 문의 폼 URL 필드에 영향이 있는지는 추측. 3.0 노트는 폼 제출 데이터 때문에 3.0으로 가기 전에 2.10~2.16에서 마이그레이션을 적용하라고 안내한다.
- 영향 기능: 문의 폼 — 필드 렌더링, 메일 발송, 감사 페이지, 제출 데이터 저장·조회
- 얽힘: 묶음 D(데이터 마이그레이션 순서).
- 완료 상태: 현재 DB에 마이그레이션이 모두 적용돼 있고, 업그레이드 후 폼 제출이 성공하며 메일이 발송되고 제출 데이터가 관리자에서 조회된다.
- 직접 확인: `manage.py showmigrations`로 `wagtailforms`와 `base` 앱에 미적용이 없는지 본다. 폼 페이지에서 한 번 제출해 콘솔 메일 출력, 감사 페이지, 관리자 Forms 목록을 확인한다.

### PR-17. 아이콘이 나오는지 모른다 (위험 추측)
- 출처: 후속 조사
- 근거: `templates/includes/head.html:30-31`(`{% fontawesome_css %}`), `templates/includes/footer.html:10-27`, `templates/tags/breadcrumbs.html:11`. 관리자 아이콘 이름은 `base/wagtail_hooks.py:43`·`:51`·`:64`(`fa-suitcase`, `fa-users`, `fa-cutlery`)와 `base/blocks.py:48`·`:59`·`:66`(`fa-quote-left`, `fa-paragraph`, `fa-s15`). `wagtailfontawesome 1.2.1`은 wagtail ≥1.4만 요구하고 Wagtail 8 지원 표기는 없다(PyPI). Wagtail 4.0 이후 아이콘 방식이 바뀐 뒤에도 먹는지는 추측.
- 영향 기능: 푸터 아이콘 링크 3개, 브레드크럼 홈 아이콘, 관리자 메뉴·블록 아이콘
- 얽힘: PR-01(패키지 상한 `<1.2`).
- 완료 상태: 푸터와 브레드크럼의 아이콘이 이전처럼 표시된다. 관리자 아이콘이 안 나오면 의도한 것으로 기록돼 있다.
- 직접 확인: 아무 페이지의 푸터와 브레드크럼, `/admin/` 메뉴를 눈으로 비교한다.

## 올리지 않은 줄

| 출처 | 줄 | 올리지 않은 이유 |
|---|---|---|
| `gap.md R7` | 매장 열림/닫힘 문구 | 문서에서 관련 변경을 못 찾았고 코드가 그대로면 동작도 같을 것으로 추정된다. 위험이 낮아서 따로 문제로 두지 않았다. 필요하면 `keep.md`의 매장 항목으로 전후 비교하면 된다. |
| `gap.md R8` | `USE_L10N` 잔재 | Django 5.0에서 제거돼 설정이 무시될 뿐이라 기능에 영향이 없다(Django 5.0 노트). |
| `gap.md §3` | 브레드크럼 `self` | 8.1 `wagtail/models/pages.py`가 `self`를 컨텍스트에 그대로 넣는다(휠, 확인). |
| `gap.md §3` | `routable_page`, `forms`, `redirects`, `sitemaps`, `embeds`, `simple_translation`, `locales`, `Site.find_for_request`, `wagtailuserbar` | 8.1 휠에 그대로 있다(확인). 동작 차이가 걸린 부분(sitemap, 리다이렉트)만 PR-13·PR-14로 올렸다. |
| `gap.md §3` | `wagtailfontawesome 1.2.1` 상한 | 상한 해제는 PR-01에 포함되고, 아이콘 표시 여부는 PR-17로 올렸다. |
| 후속 조사 | `DEFAULT_AUTO_FIELD` 기본값 변경(Django 6.0) | `settings/base.py:91`에서 `AutoField`로 고정돼 있어 값이 바뀌지 않는다. |
| 후속 조사 | 블록·페이지 템플릿의 `self`, `richtext`, `pageurl`, `Rendition.alt`, `get_verbose_name` | 8.1.1 휠에 있다(확인). |
| 후속 조사 | `format_html`/`index_together`/`timezone.utc` 호출 | 저장소에서 검색되지 않는다. |
| 후속 조사 | jQuery 1.12.4·Bootstrap 3 | 로컬 정적 파일이라 Wagtail/Django 버전과 무관하다(`templates/base.html:41-43`). |
| 후속 조사 | Paginator, SQLite 최소 버전 | `Paginator(…, 12)`와 `Paginator(…, 10)`은 변경된 동작을 쓰지 않는다. SQLite 최소 버전(3.31)은 추측이라 PR-03의 사본 `migrate` 확인에 흡수된다. |
| 후속 조사 | Django 6.1 `MAILERS` 전환 | 목표가 Django 6.0이고 6.1은 대상이 아니다. |

## 한계

- 의존성 호환은 PyPI 표기만 본 것이다. 실제 설치·실행으로 확인하지 않았다(PR-09, PR-17).
- Wagtail 2.16, 4.x/5.x 중간 릴리스 노트는 읽지 않았다. PR-10의 데이터 변환 절차는 "문서에서 못 찾음"으로만 말할 수 있다.
- Django 4.1, 5.0, 6.1 노트는 문서 도구가 일부만 요약했다. 거기서 "못 찾음"이라고 한 항목은 문서에 없다는 뜻이 아닐 수 있다.
