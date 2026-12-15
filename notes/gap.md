# 업그레이드 갭 정리 (Wagtail 8.1 · Django 6 · Python 3.12)

- 현재: Wagtail 2.16.3 / Django 4.0.10 / Python 3.10.22 (.venv)
- 목표: Wagtail 8.1.1은 Python 3.11 이상, Django 5.2 이상을 요구하고 Django 6.0·6.1을 지원한다(휠 메타데이터 확인).
- 근거 경로는 `bakerydemo/` 패키지 기준 `파일:줄`. 요구사항·배포 파일은 저장소 루트 기준.
- 표기: **확인** = Wagtail 8.1.1 휠을 직접 열어 본 것 / **추정** = 아직 실행으로 검증하지 않은 것
- 이 문서는 조사 결과이며 코드는 아직 아무것도 고치지 않았다.

## 1. 올리기를 막는 것

| # | 항목 | 근거 | 설명 |
|---|---|---|---|
| B1 | Python 버전 | `runtime.txt:1`(3.10.2), `Dockerfile:1`·`:33`(3.9) | 8.1은 3.11 이상이 필요하다. 두 파일 모두 3.12로 바꿔야 한다. |
| B2 | 버전 상한 | `requirements/base.txt:1`(Django<4.1), `:3`(wagtail<2.17), `:4`(fontawesome<1.2), `:5`(debug-toolbar<4) | 전부 상한에 막혀 8.1을 설치할 수 없다. |
| B3 | `wagtail.core` 삭제 | `base/blocks.py:3`, `base/models.py:16-17`, `blog/models.py:14-15`, `breads/models.py:10-11`, `locations/models.py:9`·`:11`, `base/templatetags/navigation_tags.py:3`, `search/views.py:5`, `urls.py:9`, `base/management/commands/load_initial_data.py:8`, `settings/base.py:60` | 8.1 휠에 `wagtail/core/`가 없다(확인). import를 `wagtail.*`로, 앱 등록을 `'wagtail'`로 바꿔야 한다. |
| B4 | 패널 모듈 삭제 | `wagtail.admin.edit_handlers`: `base/models.py:8`, `blog/models.py:13`, `breads/models.py:7`, `locations/models.py:10`. `wagtail.snippets.edit_handlers`: `blog/models.py:18`. `wagtail.images.edit_handlers`: `base/models.py:19`, `blog/models.py:16`, `breads/models.py:14`, `locations/models.py:13` | 앞의 두 모듈은 8.1에 없다. 이미지 쪽은 파일은 있어도 내용이 비교용 클래스뿐이다(확인). |
| B5 | 없어진 패널 클래스 | `ImageChooserPanel`, `StreamFieldPanel`, `SnippetChooserPanel`을 `base/models.py:60`·`:129`·`:253`·`:261`·`:265`·`:320`·`:356-357`, `blog/models.py:38`·`:82-83`·`:156`, `breads/models.py:126-128`·`:174`, `locations/models.py:123`·`:169-170` 등에서 씀 | 8.1에 정의가 없다(확인). `FieldPanel`로 바꿔야 한다. `PageChooserPanel`은 `wagtail.admin.panels`에 남아 있어 import만 바꾸면 된다. |
| B6 | 마이그레이션이 `wagtail.core.*`를 import | `base/migrations/0001_initial.py:8-9`, `0002_auto_20170329_0055.py:6-7`, `blog/migrations/0001_initial.py:10-11`, `blog/migrations/0003_auto_20170329_0055.py:6-7`, `breads/migrations/0001_initial.py:8-9`, `breads/migrations/0003_auto_20170329_0055.py:6-7`, `locations/migrations/0001_initial.py:9-10` | B3 때문에 `check`, `migrate`, `makemigrations`가 모두 ImportError로 멈춘다. 8.1은 `wagtailcore` 0032, `wagtailimages` 0018 같은 옛 마이그레이션 이름을 유지해서(확인) 기존 DB의 의존 경로 자체는 이어진다. |
| B7 | `modeladmin` 코어에서 삭제 | `settings/base.py:57`, `base/wagtail_hooks.py:1` | 8.1에 없다(확인). 별도 패키지 `wagtail-modeladmin 2.5.0`이 Wagtail 8과 Django 6 지원을 표기한다(확인). 앱 이름과 import 경로를 바꿔야 한다. |
| B8 | `Query` 위치 이동 | `search/views.py:6` | 8.1에서는 `wagtail.contrib.search_promotions.models`에 있다(확인). 그 앱은 `settings/base.py:44`에 이미 설치돼 있어 import만 바꾸면 된다. |
| B9 | Elasticsearch 5 백엔드 삭제 | `settings/production.py:51`(`RequestsHttpConnection`), `:54`(`elasticsearch5`), `requirements/production.txt:2`(`elasticsearch==5.5.3`) | 8.1에는 elasticsearch7/8/9, opensearch2/3만 있다(확인). 운영 검색 서버 버전도 함께 정해야 한다. |
| B10 | 저장소 설정 삭제 | `settings/production.py:92`(`STATICFILES_STORAGE`), `:101`(`DEFAULT_FILE_STORAGE` S3), `:110`(`DEFAULT_FILE_STORAGE` GCS) | 두 설정 이름은 Django 5.1에서 제거돼 Django 6에서는 `STORAGES`만 인식된다(추정: Django 릴리스 노트 기준). 그대로면 서버는 뜨지만 운영의 정적 파일 매니페스트와 S3/GCS 업로드가 조용히 로컬 기본 저장소로 바뀐다. 기능 확인은 R9와 함께 본다. |
| B11 | 오래된 의존성 고정 | `requirements/production.txt:4-15`(dj-database-url 0.4.1, uwsgi 2.0.17, psycopg2<3, whitenoise<5.1, boto3 1.9.189, google-cloud-storage 1.20, django-storages<1.9, botocore<1.13 등), `requirements/base.txt:2` | Python 3.12와 Django 6에서 설치나 동작이 되는지는 확인하지 않았다(추정: 다수가 안 됨). 예: psycopg2 2.7대는 3.12용 빌드가 없고, debug-toolbar 3.x는 Django 6 미지원일 가능성이 크다. |

## 2. 올리면 깨질 수 있는 기능

| # | 기능 | 근거 | 위험 | 확인법 |
|---|---|---|---|---|
| R1 | 본문(StreamField) 데이터 | `base/models.py:124`·`:174`·`:306`·`:350`, `blog/models.py:70`, `breads/models.py:101`, `locations/models.py:142` | 8.1은 `use_json_field`를 무시하고 항상 JSON으로 저장한다(확인). 2.16의 텍스트 저장 데이터를 한 번에 올리면 본문이 깨질 수 있다(추정: 공식 업그레이드 노트는 중간 버전에서 변환하라고 안내). | 현재 DB 사본으로 단계별 업그레이드를 먼저 시험한다. |
| R2 | 검색 결과 | `settings/base.py:179-184`(DB 백엔드), `search/views.py:21`·`:26-33` | 8.1의 DB 검색은 `IndexEntry` 색인 표를 쓰는 구조다(확인). 마이그레이션 후 `update_index`를 안 하면 결과가 0건일 수 있다(추정). | "bread"와 매장 주소로 검색해 전후를 비교한다. |
| R3 | 검색어 기록 | `search/views.py:38`·`:41` | B8로 import만 고치면 되지만, 기록 표가 `search_promotions` 앱 소속이라 마이그레이션 이력을 봐야 한다. | 검색 후 `Query` 행이 쌓이는지 본다. |
| R4 | 관리자 "Bread Categories"·"People"·"Footer Text" 메뉴 | `base/wagtail_hooks.py:1` | B7 교체 과정에서 메뉴가 사라지거나 위치가 바뀔 수 있다. | 관리자 메뉴를 확인한다. |
| R5 | 페이지/이미지/문서 API 응답 | `api.py:13-15`, `settings/base.py:62` | `api_fields`가 없어 기본 필드만 나온다. 8.1 휠에 v2 라우터는 있으나(확인) 의존성이 DRF 3.18+, django-ninja, pydantic으로 바뀌었다(확인). 응답이 달라졌는지는 비교해야 한다. | 전후 `/api/v2/pages/`, `/images/`, `/documents/`를 diff한다. |
| R6 | 블로그 미리보기 | `blog/models.py:200` | 8.1에서 `serve_preview`는 `wagtail/models/preview.py`에 있다(확인). 재정의가 아직 맞는지는 안 봤다. | 관리자에서 미리보기를 연다. |
| R7 | 매장 열림/닫힘 문구 | `locations/models.py:185-186`(`datetime.now()`), `settings/base.py:154`(`USE_TZ=True`) | Django 6의 시간대 처리 차이를 확인해야 한다(추정). | 전후 문구를 비교한다. |
| R8 | 설정 잔재 | `settings/base.py:152`(`USE_L10N`) | Django 5에서 제거된 설정이다. 무시되므로 영향은 없고 정리 대상이다. | 없음 |
| R9 | 운영 정적 파일과 업로드 이미지 | `settings/production.py:91-92`(WhiteNoise), `:94-110`(S3/GCS), `:100`(`MEDIA_URL`) | B10이 적용되면 정적 파일 해시 URL이 사라지고, 업로드가 버킷이 아니라 로컬 디스크로 간다. API가 내놓는 이미지와 문서 URL도 달라진다. 대부분의 화면이 이미지를 쓰므로 영향이 크다. | 환경변수 `AWS_STORAGE_BUCKET_NAME`/`GS_BUCKET_NAME`을 켠 채 업로드와 이미지 URL을 확인한다. |

## 3. 문제없다고 확인한 것

- 브레드크럼이 쓰는 `self`(`base/templatetags/navigation_tags.py:81`)는 8.1 `wagtail/models/pages.py`에서도 컨텍스트에 그대로 들어간다(확인).
- 8.1에 그대로 있는 것: `routable_page`, `forms`, `redirects`, `sitemaps`, `embeds`, `simple_translation`, `locales`, `Site.find_for_request`, `wagtailuserbar` 태그(확인).
- `wagtailfontawesome 1.2.1`은 Wagtail 상한이 없어서 `requirements/base.txt:4`의 `<1.2`만 풀면 된다(확인).

## 4. 순서 제안

B1 → B2 → B3·B4·B5 → B6 → B7·B8·B9 → B10 → B11 → R1(DB 사본 시험) → R2~R9

코드를 고치기 전에 R1부터 시험하는 것을 권한다. 본문 데이터 손상은 되돌리기 어렵다.
