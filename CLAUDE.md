# bakerydemo 업그레이드

레거시 bakerydemo를 새 판으로 올린다. 유저가 쓰는 기능은 그대로 둔다.

## 목표

- 목표 판: Wagtail 8.1 · Django 6 · Python 3.12
- 지킬 것은 `notes/request.md` 대로다. 문제 기록은 `notes/problems.md`에 있다.

## 폴더

| 폴더 | Claude 권한 |
|---|---|
| `notes/` | 묻지 않고 쓴다 |
| `tests/expected/` | 고치지 않는다 |
| `requirements/` · `.claude/` | 묻고 고친다 |

## 실행 환경

가상환경을 켜지 않고 가상환경의 Python을 직접 부른다. 명령은 이 폴더에서 실행한다.

| 하는 일 | 명령 |
|---|---|
| 앱 Python | `.\.venv\Scripts\python.exe` |
| 서버 | `.\.venv\Scripts\python.exe manage.py runserver 8040` |
| 테스트 | `.\.venv\Scripts\python.exe manage.py test` |

## 공통 규칙

- 목표 판으로 한 번에 올린다.
- 테스트가 실패하면 테스트와 기대값은 두고 멈춘다.
- 커밋과 태그는 참여자가 한다. 요청받지 않으면 `git commit` · `git tag`를 하지 않는다.

## 보고 형식

1. 결론 한 줄
2. 근거가 있는 표
3. 사람이 판단할 것

직접 확인하지 못한 것은 「추측」이라고 쓴다.
