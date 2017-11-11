## 사용자

### 가입

- 경로 : POST /users/register
- 설명 : 회원 가입을 진행한다

- 헤더

| 이름 | 설명 | 타입 | 필수 | 
| --- | --- | --- | --- |
| - | - | - | - |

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

- 응답 - 400 : 회원가입 실패 - 정보 부족

```json
{
    "message" : "아이디 혹은 암호의 형식이 올바르지 않습니다."
}
```

- 응답 - 409 : 회원가입 실패 - 아이디 중복

```json
{
    "message" : "이미 사용중인 아이디입니다."
}
```

### 로그인

- 경로 : POST /users/login
- 설명 : 로그인을 진행한다.
- 헤더

| 이름 | 설명 | 타입 | 필수 | 
| --- | --- | --- | --- |
| - | - | - | - |

- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| username | 로그인에 필요한 계정 이름 (소문자, 숫자, _ 허용, 최대 45자까지 허용) | string | O |
| password | 로그인에 필요한 패스워드 (최소 10자, 50자까지 허용) | string | O |

- 응답 - 201 : 로그인 성공

```json
{
    "userId": 1,
    "account": "my_name"
}
```

- 응답 - 400 : 로그인 실패 - 정보 부족

```json
{
    "message" : "아이디 혹은 암호의 형식이 올바르지 않습니다."
}
```

### 로그아웃

- 경로 : POST /users/logout
- 설명 : 로그아웃을 진행한다.
- 헤더

| 이름 | 설명 | 타입 | 필수 | 
| --- | --- | --- | --- |
| - | - | - | - |

- 요청 (타입 : application/json)

| 이름 | 설명 | 타입 | 필수 |
| --- | --- | --- | --- |
| username | 로그인에 필요한 계정 이름 (소문자, 숫자, _ 허용, 최대 45자까지 허용) | string | O |
| password | 로그인에 필요한 패스워드 (최소 10자, 50자까지 허용) | string | O |

- 응답 - 201 : 로그아웃 성공

```json
{
    "userId": 1,
    "account": "my_name"
}
```

## 할 일

### 목록 조회

- 경로 : GET /todos/

### 생성

- 경로 : POST /todos/

### 수정

- 경로 : PUT /todos/{todo-id}

### 삭제

- 경로 : DELETE /todos/{todo-id}

### 상세 정보 조회

- 경로 : GET /todos/{todo-id}

### 완료

- 경로 : GET /todos/{todo-id}/checked

### 완료 취소

- 경로 : GET /todos/{todo-id}/unchecked

## 세부 항목

### 생성

- 경로 : POST /tasks/

### 수정

- 경로 : PUT /tasks/{task-id}

### 삭제

- 경로 : DELETE /tasks/{task-id}

### 완료

- 경로 : GET /tasks/{task-id}/checked

### 완료 취소

- 경로 : GET /tasks/{task-id}/unchecked

### 중요도

- 경로 : GET /tasks/{task-id}/star

### 중요도 취소

- 경로 : GET /tasks/{task-id}/unstar