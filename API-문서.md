## 사용자

### 가입

- 경로 : POST /users/register

### 로그인

- 경로 : POST /users/login

### 로그아웃

- 경로 : POST /users/logout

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

### 중요도

- 경로 : GET /todos/{todo-id}/star

### 중요도 취소

- 경로 : GET /todos/{todo-id}/unstar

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