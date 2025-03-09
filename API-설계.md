| 종류 | URL | method | 기능 | 설명 |
|---|---|---|---|---|
| 뷰 | / | GET | 루트페이지 | 게시판 페이지로 이동 |
|  | /error | GET | 에러페이지 |  |
|  | /login | GET | 로그인 페이지 |  |
|  | /sign-up | GET | 회원 가입 페이지 |  |
|  | /articles | GET | 게시판 페이지 |  |
|  | /articles/{article-id} | GET | 게시글 페이지 |  |
|  | /articles/search | GET | 게시판 검색 전용 페이지 |  |
|  | /articles/search-hashtag | GET | 게시판 해시태그 검색 전용 페이지 |  |

## API 엔드포인트 정리

| HTTP Method | URL | 설명 |
|------------|--------------------------------------------|----------------|
| **회원 관련** |  |  |
| `POST` | `/api/sign-up` | 회원 가입 |
| `GET` | `/api/login` | 로그인 요청 |
| **게시글 관련** |  |  |
| `GET` | `/api/articles` | 게시글 리스트 조회 |
| `GET` | `/api/articles/{article-id}` | 게시글 단일 조회 |
| `POST` | `/api/articles` | 게시글 추가 |
| `PUT, PATCH` | `/api/articles/{article-id}` | 게시글 수정 |
| `DELETE` | `/api/articles/{article-id}` | 게시글 삭제 |
| **댓글 관련** |  |  |
| `GET` | `/api/articleComments` | 댓글 리스트 조회 |
| `GET` | `/api/articleComments/{article-comment-id}` | 댓글 단일 조회 |
| `GET` | `/api/articles/{article-id}/articleComments` | 게시글에 연관된 댓글 리스트 조회 |
| `GET` | `/api/articles/{article-id}/articleComments/{article-comment-id}` | 게시글에 연관된 댓글 단일 조회 |
| `POST` | `/api/articles/{article-id}/articleComments` | 댓글 등록 |
| `PUT, PATCH` | `/api/articles/{article-id}/articleComments/{article-comment-id}` | 댓글 수정 |
| `DELETE` | `/api/articles/{article-id}/articleComments/{article-comment-id}` | 댓글 삭제 |


