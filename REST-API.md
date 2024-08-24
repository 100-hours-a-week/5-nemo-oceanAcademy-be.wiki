## 라이브 강의 로직

### /kakao/login
- 로그인, Front
- [https://kauth.kakao.com/oauth/token](https://kauth.kakao.com/oauth/token)

### /kakao/logout
- 로그아웃, Front

---

### API 명세

| 구분 | URL | Method | Auth required | Request Body | Status Code / Response Body, Message | Query Parameters | BE Test | FE Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 인증 인가 | /api/auth/signup | POST | None | `{ "user_id": 카카오식별자, "nickname": "사용자 닉네임" }` <br> "이미지 - formdata" | 201 Created<br>`{ "message": "회원가입이 완료되었습니다" }`<br>400 Request Invalid<br>`{ "message": "회원가입에 실패하였습니다" }` | None | None | None |
| 회원가입 여부 확인 | GET | None | None | 200 OK<br>`{ "message": "이미 가입된 회원입니다." }`<br>204 No Content<br>400 Request Invalid<br>`{ "message": "회원 기록이 없습니다" }` | None | None | None |
| 회원 탈퇴 | DELETE | Include | None<br>`user_id` 사용자 카카오 로그인 식별자로 조회 | 200 OK<br>`{ "message": "회원탈퇴가 되었습니다" }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "회원탈퇴에 실패했습니다" }` | None | None | None |
| 카카오 앱 키 발급 | /api/auth/kakao/app-key | GET | None | None | 200 OK<br>`{ "appKey": "카카오 Rest API 키" }` | None | None | None |
| 카카오 인증 코드 처리 후 JWT 발급 | /api/auth/kakao/callback | GET | None | None | 200 OK<br>`{ "accessToken": "엑세스 토큰값", "refreshToken": "리프레시 토큰값" }` | None | None | None |
| 사용자 정보 | /api/users | GET | Include | None<br>`user_id` 사용자 카카오 로그인 식별자로 조회 | 200 OK<br>`{ "nickname": "사용자 닉네임", "profile_image": "사용자 프로필 이미지 경로" }`<br>401 Unauthorized<br>400 Request Invalid | None | None | None |
| 사용자 정보 수정 (프로필, 닉네임) | PATCH | Include | `{ "nickname": "사용자 닉네임", "profile_image": "사용자 프로필 이미지 경로" }`<br>"이미지 - formdata" | 200 OK<br>`{ "message": "회원 정보가 수정되었습니다." }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "회원 정보 수정을 실패했습니다." }` | None | None | None |
| 닉네임 중복 검사 | /api/users/checkNickname | GET | None | None | 200 OK<br>`{ "message": "사용 가능한 닉네임입니다." }`<br>409 Conflict<br>`{ "message": "중복된 닉네임입니다." }` | `?nickname={nickname}`<br>nickname : 사용자 닉네임 | None | None | None |
| 강의 정보 불러오기 | /api/classes | GET | None | None | 200 OK<br>`{ "classes": [ { "class_id": 1, "name": "강의 제목", "banner_image": "배너 이미지 경로", "instructor": "강사 이름", "category": "카테고리 이름" } ] }`<br>400 Request Invalid<br>`{ "message": "강의 정보를 불러오는데 실패했습니다." }` | `?target={target}`<br>target: live, enrolled, created, topten<br>`?target={target}&category={categoryId}`<br>`&page={page}` | None | None |
| 강의 생성하기 | /api/classes | POST | Include | `{ "class_id": 1, "name": "강의 제목", "banner_image": "배너 이미지 경로", "instructor": "강사 이름", "category": "카테고리 이름", "object": "강의 목표", "description": "강의 소개", "instructor_info": "강사 소개", "precourse": "강의에 필요한 사전 지식 및 준비 안내" }` | 201 Created | None | None |
| 개별 강의 정보 불러오기 | /api/classes/{classId} | GET | None | None | 200 OK<br>`{ "class_id": 1, "name": "강의 제목", "banner_image": "배너 이미지 경로", "instructor": "강사 이름", "category": "카테고리 이름", "object": "강의 목표", "description": "강의 소개", "instructor_info": "강사 소개", "precourse": "강의에 필요한 사전 지식 및 준비 안내" }`<br>400 Request Invalid<br>`{ "message": "강의 정보를 불러오는데 실패했습니다." }` | None | None |
| 개별 강의 정보 수정 | PATCH | Include | `{ "name": "강의 제목", "category_id": "카테고리 아이디", "object": "강의 목표", "description": "강의 소개", "instructor_info": "강사 소개", "precourse": "강의에 필요한 사전 지식 및 준비 안내", "announcement": "강의 공지" }`<br>"이미지 - formdata" | 200 OK<br>`{ "message": "강의 정보가 수정되었습니다." }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "강의 정보 수정을 실패했습니다." }` | None | None |
| 강의 삭제 | /api/classes/{classId} | DELETE | Include | None | 200 OK<br>`{ "message": "강의가 삭제되었습니다." }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "강의 삭제를 실패했습니다." }` | None | None |
| 강의 내 사용자 역할 확인 | /api/classes/{classId}/role | GET | Include | None | 200 OK<br>`{ "role": "강사/수강생/관계없음" }`<br>401 Unauthorized<br>400 Request Invalid | None | None |
| 강의 대시보드 정보 | /api/classes/{classId}/dashboard | GET | Include | None | 200 OK<br>`{ "class_id": 1, "name": "강의 제목", "banner_image": "배너 이미지 경로", "instructor": "강사 이름", "category": "카테고리 이름", "object": "강의 목표", "description": "강의 소개", "instructor_info": "강사 소개", "precourse": "강의에 필요한 사전 지식 및 준비 안내", "announcement": "강의 공지", "schedules": [ { "schedule_id": 1, "content": "강의1", "start_time": "13:00", "end_time": "15:00" } ] }`<br>401 Unauthorized<br>400 Request Invalid | None | None |
| 강의 수강생 정보 | /api/classes/{classId}/dashboard/students | GET | Include | None | 200 OK<br>`{ "students": [ { "profile_image": "프로필 이미지 경로", "nickname": "수강생 닉네임", "created_at": "24/07/29" } ], "count": 10 }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "수강생 정보를 불러오지 못했습니다." }` | None | None |
| 강의 일정 불러오기 | /api/classes/{classId}/schedule | GET | None | None | 200 OK<br>`{ "schedules": [ { "schedule_id": 1, "content": "강의1", "date": "24/07/29", "start_time": "13:00", "end_time": "15:00" } ] }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "강의 일정을 불러오는데 실패했습니다." }` | None | None |
| 강의 일정 생성 | POST | Include | `{ "content": "강의1", "date": "24/07/29", "start_time": "13:00", "end_time": "15:00" }` | 201 Created<br>`{ "message": "일정 생성에 성공하였습니다", "id": 3 }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "강의 일정 추가를 실패했습니다." }` | None | None |
| 강의 일정 삭제 | DELETE | Include | `{ "schedule_id": 3 }` | 200 OK<br>`{ "message": "강의 일정이 삭제되었습니다." }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "강의 일정 삭제를 실패했습니다." }` | None | None |
| 수강신청 | /api/classes/{classId}/enroll | POST | Include | None | 201 Created<br>`{ "message": "수강신청이 완료되었습니다." }`<br>401 Unauthorized<br>400 Request Invalid<br>`{ "message": "수강신청을 실패했습니다." }` | None | None |
| 카테고리 리스트 불러오기 | /api/categories | GET | None | None | 200 OK<br>`{ "categories": [ { "category_id": 1, "name": "카테고리 이름" }, { "category_id": 2, "name": "카테고리 이름" } ] }`<br>400 Request Invalid | None | None |
