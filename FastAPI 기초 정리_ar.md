# FastAPI 기초 정리

## 1. 서버와 FastAPI

컴퓨터는 스스로 알아서 하지 못한다. 코드로 설정을 해줘야 한다.

따라서 클라이언트의 요청(HTTP 메시지)을 처리하기 위해 컴퓨터(서버)가 해야 될 일을 코드로 정의한다. FastAPI의 경우 파이썬 언어를 쓰고, FastAPI 프레임워크를 사용한다.

FastAPI는 프레임워크이다. 파이썬 코드에서 프레임워크를 통해 API 관리를 용이하게 할 수 있다.

**FastAPI의 장점**
1. 실행이 빠르다.
2. 코드가 간략하다. (타입힌트 등으로 선언형이다)

## 2. 클라이언트의 요청 종류

서버가 클라이언트에게 받을 수 있는 요청은 다음과 같다.

| 요청 | 의미 |
|---|---|
| GET | 조회 |
| POST | 생성 |
| PUT | 전체 수정 |
| PATCH | 부분 수정 |
| DELETE | 삭제 |

각 요청마다 해당 API가 존재하고, 클라이언트는 서버의 API 형식에 따라 작성하여 서버에 요청한다.

## 3. FastAPI 앱 만들기

```python
from fastapi import FastAPI

app = FastAPI(title="My Blog")
```

- `fastapi` 라이브러리에서 `FastAPI` 클래스를 가져온다.
- `FastAPI()` 인스턴스를 `app` 변수에 할당한다. (`app`이라는 이름은 관례로 많이 쓰는 이름이다.)
- `FastAPI()`에 `title`을 넘기면 Swagger(`/docs`)에서 서버 API의 전체 제목으로 볼 수 있다.

## 4. 데이터 저장 (DB 없이)

DB에 저장하지 않고 파이썬 메모리에 저장할 수 있다. 여러 개의 게시물은 리스트 안에 딕셔너리로 작성한다.

```python
posts = [
    {"id": 1, "title": "첫 번째 게시물", "content": "안녕하세요"},
    {"id": 2, "title": "두 번째 게시물", "content": "잘 부탁드립니다"},
]
```

형태: `[{키1: 밸류1, ...}, {키1: 밸류1, ...}, ... ]`

## 5. 데코레이터와 경로

데코레이터는 함수가 두 개 있을 때, 하나의 함수가 다른 함수를 감싸서 그 함수의 앞뒤에 영향을 미치는 것이다.

게시물 API의 진행 순서는 다음과 같다.

**클라이언트 요청 → 경로 조회 → 해당 API 함수 실행 → 응답**

그래서 경로 조회 함수를 데코레이터(`@app`)로 지정해서, 실제 API 처리 함수에 영향을 미치게 한다.

```python
@app.get("/posts", summary="게시물 목록 조회")
def get_posts_handler():
    return posts
```

- `app.get("/")`에서 `"/"`는 경로이다.
- 전체 게시물 조회는 경로를 `/posts`, 상세 페이지는 `/posts/{post_id}`로 한다.
- `summary`는 해당 API의 제목이다. (Swagger에서 보인다.)
- `title`은 서버 API 전체의 제목이고, `summary`는 각 API 하나하나의 제목이다.

## 6. 경로 매개변수 `{post_id}`

```python
@app.get("/posts/{post_id}")
def get_post_handler(post_id: int):
    return posts[post_id - 1]
```

- 경로의 `{post_id}`는 FastAPI에서 허용하는 문법이다. 주소에 들어온 값을 꺼내서, 같은 이름의 함수 매개변수 `post_id`에 넣어준다.
- 이 기능 덕분에 게시물의 id로 조회할 수 있고, 코드가 간결해진다.
- 경로의 `{post_id}`와 함수의 `post_id`는 이름이 같아야 한다.

## 7. 경로 매개변수 검증 (타입과 범위)

```python
from fastapi import Path

@app.get("/posts/{post_id}")
def get_post_handler(post_id: int = Path(ge=1, lt=3)):
    return posts[post_id - 1]
```

여기서 `post_id`를 선언형으로 정의해 둔다.

1. `int`: 타입힌트를 `int`로 두어 `post_id`의 타입을 정수로 설정한다.
2. `Path` 클래스를 써서 범위(range)를 설정할 수 있다.
   - `ge`: 이상 / `gt`: 초과 / `le`: 이하 / `lt`: 미만
   - 위 코드는 1 이상 3 미만, 즉 `post_id`가 1 또는 2일 때만 통과한다.
