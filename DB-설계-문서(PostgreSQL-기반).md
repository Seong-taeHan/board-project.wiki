## 1️⃣ 요구사항 정의

### 📌 주요 기능 요약
- 게시글 작성, 수정, 삭제
- 게시글 목록, 상세 조회
- 댓글 작성 및 삭제
- 회원가입 / 로그인
- 권한에 따른 접근 제어
- 게시글 당 이미지 업로드 가능 (0개 이상)

### 👤 사용자 유형
- 비회원: 게시글 열람만 가능
- 회원: 게시글 및 댓글 작성 가능
- 관리자: 모든 게시글 및 댓글 관리 가능

---

## 2️⃣ 개념적 설계 (ERD 설계)

### 📌 엔티티 도출
- `User` (회원)
- `Post` (게시글)
- `Comment` (댓글)
- `BinaryContent` (이미지 파일 등 첨부 데이터)

### 📌 엔티티 관계 (ERD 개념)
[User] 1 ──── N [Post]

[User] 1 ──── N [Comment]

[Post] 1 ──── N [Comment]

[Post] 1 ──── N [BinaryContent]

---

## 3️⃣ 논리적 설계 (속성과 관계 정의)

### 🧑‍💻 User

| 필드명     | 타입      | 설명           |
|------------|-----------|----------------|
| id         | PK, BIGINT| 사용자 ID      |
| email      | VARCHAR   | 이메일 (유니크) |
| password   | VARCHAR   | 비밀번호       |
| nickname   | VARCHAR   | 닉네임         |
| role       | ENUM      | USER / ADMIN   |
| created_at | TIMESTAMP | 가입 일자      |

---

### 📄 Post

| 필드명     | 타입      | 설명              |
|------------|-----------|-------------------|
| id         | PK, BIGINT| 게시글 ID         |
| title      | VARCHAR   | 제목              |
| content    | TEXT      | 내용              |
| author_id  | FK        | 작성자 (User ID)  |
| created_at | TIMESTAMP | 작성일시          |
| updated_at | TIMESTAMP | 수정일시          |

---

### 💬 Comment

| 필드명     | 타입      | 설명                |
|------------|-----------|---------------------|
| id         | PK, BIGINT| 댓글 ID             |
| content    | TEXT      | 댓글 내용           |
| author_id  | FK        | 작성자 (User ID)    |
| post_id    | FK        | 대상 게시글 ID      |
| created_at | TIMESTAMP | 작성일시            |

---

### 🖼️ BinaryContent (이미지)

| 필드명     | 타입       | 설명                     |
|------------|------------|--------------------------|
| id         | PK, BIGINT | 이미지 ID                |
| file_name  | VARCHAR    | 원본 파일명              |
| data       | BYTEA      | 이미지 binary 데이터     |
| mime_type  | VARCHAR    | MIME 타입 (image/png 등) |
| post_id    | FK         | 첨부 대상 게시글 ID      |
| uploaded_at| TIMESTAMP  | 업로드 일시              |

---

## 4️⃣ 물리적 설계 (PostgreSQL DDL 예시)

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    nickname VARCHAR(100) NOT NULL,
    role VARCHAR(20) CHECK (role IN ('USER', 'ADMIN')) DEFAULT 'USER',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE posts (
    id BIGSERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    author_id BIGINT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES users(id)
);

CREATE TABLE comments (
    id BIGSERIAL PRIMARY KEY,
    content TEXT NOT NULL,
    author_id BIGINT NOT NULL,
    post_id BIGINT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (author_id) REFERENCES users(id),
    FOREIGN KEY (post_id) REFERENCES posts(id)
);

CREATE TABLE binary_contents (
    id BIGSERIAL PRIMARY KEY,
    file_name VARCHAR(255),
    data BYTEA NOT NULL,
    mime_type VARCHAR(100),
    post_id BIGINT NOT NULL,
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (post_id) REFERENCES posts(id)
);


