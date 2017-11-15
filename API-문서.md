## 공통

API 이름 옆에 (@)가 붙은 항목은 인증 없이도 호출 가능합니다.

이외의 API는 헤더에 쿠키를 포함하며, 인증 정보가 만료되었거나 파기되면 403으로 응답합니다.

## 사용자

### 회원가입 (@)

- 경로 : POST /register
- 설명 : 회원 가입을 진행한다
- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| username | 로그인에 필요한 계정 이름 (소문자, 숫자, _ 허용, 최대 45자까지 허용) | string | O |
| password | 로그인에 필요한 패스워드 (최소 10자, 50자까지 허용) | string | O |

- 응답 - 201 : 회원가입 성공

```json
{
    "userId": 1,
    "account": "my_name"
}
```

- 응답 - 400 : 회원가입 실패 - 올바르지 않은 정보

```
-
```

- 응답 - 409 : 회원가입 실패 - 아이디 중복

```
-
```

### 로그인 (@)

- 경로 : POST /login
- 설명 : 로그인을 진행한다
- 요청 (타입 : application/x-url-form-encoded)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| username | 로그인에 필요한 계정 이름 (최소 1자) | string | O |
| password | 로그인에 필요한 패스워드 (최소 1자) | string | O |

- 응답 - 301 : 로그인 성공

```
메인 페이지로 이동
```

- 응답 - 301 : 로그인 실패

```
로그인 페이지로 이동
```

### 로그아웃

- 경로 : POST /logout
- 설명 : 로그아웃을 진행한다
- 응답 - 204 : 로그아웃 성공

```
메인 페이지로 이동
```

## 할 일

### 목록 조회

- 경로 : GET /todos?date={type=string, format='yyyymmdd', default='today'}
- 설명 : 할 일 목록을 조회한다
- 응답 - 200 : 조회 성공

```json
{
    "todos": [

        {
            "todoId": 1,
            "title": "할 일 내용",
            "done": false,
            "tag": 1,
            "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
            "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)",
            "totalTasks": 10,
            "doneTasks": 3
        }, ...
    ],
}
```

### 생성

- 경로 : POST /todos/
- 설명 : 할 일을 새로 추가한다
- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| title | 할 일에 대한 내용 (최소 1자, 최대 200자) | string | O |
| tag | 추가할 태그 (최소값 0 - 태그 없음, 최대값 12) | integer | X |

- 응답 - 201 : 등록 성공

```json
{
    "todoId": 1,
    "title": "할 일 내용",
    "done": false,
    "tag: 1,
    "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
    "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)"
}
```

- 응답 - 400 : 등록 실패

```
-
```

### 수정

- 경로 : PUT /todos/{todo-id}
- 설명 : 할 일을 수정한다
- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| title | 할 일에 대한 내용 (최소 1자, 최대 200자) | string | O |
| done | 완료 여부 | boolean | X |
| tag | 추가할 태그 (최소값 0 - 태그 없음, 최대값 12) | integer | X |

- 응답 - 200 : 수정 성공

```json
{
    "todoId": 1,
    "title": "할 일 내용",
    "done": false,
    "tag": 1,
    "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
    "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)",
    "totalTasks": 10,
    "doneTasks": 3
}
```

- 응답 - 400 : 수정 실패

```
-
```

- 응답 - 404 : 할 일 조회 실패

```
-
```

### 삭제

- 경로 : DELETE /todos/{todo-id}
- 설명 : 할 일 목록을 삭제한다
- 응답 - 204 : 삭제 성공

```
-
```

- 응답 - 400 : 삭제 실패

```
-
```

- 응답 - 404 : 할 일 조회 실패

```
-
```

### 상세 정보 조회

- 경로 : GET /todos/{todo-id}/detail
- 설명 : 할 일 목록을 조회한다
- 응답 - 200 : 상세 정보 조회 성공

```json
{
    "todo" : {
        "todoId": 1,
        "title": "할 일 내용",
        "done": false,
        "tag": 1,
        "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
        "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)",
        "totalTasks": 10,
        "doneTasks": 3
    },
    "subtasks": [
        {
            "taskId": 1,
            "title": "세부 항목",
            "done": true,
            "tag": 0,
            "star": true,
            "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
            "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)"
        }, ...
    ]
}
```

- 응답 - 400 : 상세 정보 조회 실패

```
-
```

- 응답 - 404 : 할 일 조회 실패

```
-
```

### 완료

- 경로 : GET /todos/{todo-id}/checked
- 설명 : 할 일 목록을 완료한다
- 응답 - 204 : 할 일 목록 완료

```
-
```

- 응답 - 400 : 완료 실패

```
-
```

- 응답 - 404 : 할 일 조회 실패

```
-
```

### 완료 취소

- 경로 : GET /todos/{todo-id}/unchecked
- 설명 : 할 일 목록 완료를 취소한다
- 응답 - 200 : 취소 성공

```json
-
```

- 응답 - 400 : 취소 실패

```
-
```

- 응답 - 404 : 할 일 조회 실패

```
-
```

### 할 일 검색

- 경로 : GET /todos/search?query={query}
- 설명 : 할 일을 검색한다
- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| query | 검색할 내용 (최소 1자, 최대 200자) | string | O |

- 응답 - 200 : 검색 정보 제공

```json
{
    "todo" : {
        "todoId": 1,
        "title": "할 일 내용",
        "done": false,
        "tag": 1,
        "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
        "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)",
        "totalTasks": 10,
        "doneTasks": 3
    },
    "subtasks": [
        {
            "taskId": 1,
            "title": "세부 항목",
            "done": true,
            "tag": 0,
            "star": true,
            "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
            "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)"
        }, ...
    ]
}
```

## 세부 항목

### 생성

- 경로 : POST /todos/{todo-id}/tasks/
- 설명 : 세부 항목을 새로 추가한다
- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| title | 세부 항목의 내용 (최소 1자, 최대 80자) | string | O |

- 응답 - 201 : 등록 성공

```json
{
    "taskId": 1,
    "title": "세부 항목",
    "done": true,
    "star": true,
    "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
    "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)"
}
```

- 응답 - 400 : 등록 실패

```
-
```

### 수정

- 경로 : PUT /tasks/{task-id}
- 설명 : 세부 항목을 수정한다
- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| title | 세부 항목의 내용 (최소 1자, 최대 80자) | string | O |
| done | 완료 여부 | boolean | X |

- 응답 - 200 : 수정 성공

```json
{
    "taskId": 1,
    "title": "세부 항목",
    "done": true,
    "star": true,
    "created": "Sun Nov 11 2017 15:00:00 GMT+0900 (KST)",
    "lastModified": "Sun Nov 12 2017 7:45:00 GMT+0900 (KST)"
}
```

- 응답 - 400 : 수정 실패

```
-
```

- 응답 - 404 : 세부 항목 조회 실패

```
-
```

### 삭제

- 경로 : DELETE /tasks/{task-id}
- 설명 : 할 일 목록을 삭제한다
- 응답 - 204 : 삭제 성공

```
-
```

- 응답 - 400 : 삭제 실패

```
-
```

- 응답 - 404 : 세부 항목 조회 실패

```
-
```

### 완료

- 경로 : GET /tasks/{task-id}/checked
- 설명 : 세부 항목을 완료로 변경한다
- 응답 - 204 : 완료 성공

```
-
```

- 응답 - 400 : 완료 실패

```
-
```

- 응답 - 404 : 세부 항목 조회 실패

```
-
```

### 완료 취소

- 경로 : GET /tasks/{task-id}/unchecked
- 설명 : 세부 항목 완료를 취소한다
- 응답 - 200 : 취소 성공

```
-
```

- 응답 - 400 : 취소 실패

```
-
```

- 응답 - 404 : 세부 항목 조회 실패

```
-
```

### 중요도

- 경로 : GET /tasks/{task-id}/star
- 설명 : 세부 항목에 중요도를 표시한다
- 응답 - 204 : 표시 성공

```
-
```

- 응답 - 400 : 표시 실패

```
-
```

- 응답 - 404 : 세부 항목 조회 실패

```
-
```

### 중요도 취소

- 경로 : GET /tasks/{task-id}/unstar
- 설명 : 세부 항목에 표시한 중요도를 취소한다
- 응답 - 204 : 표시 취소 성공

```
-
```

- 응답 - 400 : 표시 취소 실패

```
-
```

- 응답 - 404 : 세부 항목 조회 실패

```
-
```