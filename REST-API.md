<p>라이브 강의 로직 , 라이브 강의 시작</p>
<h3>/kakao/login</h3>
<ul>
<li>로그인, Front</li>
<li><a href="https://kauth.kakao.com/oauth/token">https://kauth.kakao.com/oauth/token</a></li>
</ul>
<h3>/kakao/logout</h3>
<ul>
<li>로그아웃, Front</li>
</ul>

구분 | URL | Method | Auth required | Request Body | Status Code / Response Body, Message | query parameters | be test | fe test
-- | -- | -- | -- | -- | -- | -- | -- | --
인증 인가 | /api/auth/signup |   |   |   |   |   |   |  
회원가입 여부 확인 | GET | None | None | 200 OK |   |   |   |  


<p><code>{     &quot;message&quot; : &quot;이미 가입된 회원입니다.&quot; }</code>
204 No Content</p>
<p><code>{     &quot;message&quot; : ”회원 기록이 없습니다” }</code>
400 Request Invalid
None | None |  |  |
|  | 회원가입 신청 | POST | None | <code>{     &quot;user_id&quot;: 카카오식별자,     &quot;nickname&quot;: &quot;사용자 닉네임 }</code>
”이미지 - formdata”</p>
<p><code>{   &quot;file&quot; : 이미지 }</code> | 201 Created
카카오식별자를 테이블 id를 활용</p>
<p><code>{     &quot;message&quot; : ”회원가입이 완료되었습니다” }</code>
400 Request Invalid</p>
<p><code>{     &quot;message&quot; : ”회원가입에 실패하였습니다” }</code> | None |  |  |
|  | 회원 탈퇴 | Delete | Include | None
“user_id 사용자 카카오 로그인 식별자로 조회” | 200 OK</p>
<p><code>{     &quot;message&quot; : ”회원탈퇴가 되었습니다” }</code>
-&gt; 삭제된 회원의 deleted_at 기록</p>
<p>401 Unauthorized
None</p>
<p>400 Request Invalid</p>
<p><code>{     &quot;message&quot; : ”회원탈퇴에 실패했습니다” }</code> | None |  |  |
| <strong>카카오 앱 키 발급</strong> | /api/auth/kakao/app-key | GET | None | None | 200 OK</p>
<p><code>{     &quot;appKey&quot; : ”카카오 Rest API 키” }</code> | None |  |  |
| <strong>카카오 인증 코드 처리 후 JWT 발급</strong> | /api/auth/kakao/callback | GET | None | None | 200 OK</p>
<p><code>{     &quot;accessToken&quot; : ”엑세스 토큰값”     &quot;refreshToken&quot; : ”리프레시 토큰값” }</code> | None |  |  |
| <strong>사용자 정보</strong> | /api/users
사용자의 모든 테이블 정보 불러오기 | GET | Include | None
“user_id 사용자 카카오 로그인 식별자로 조회” | 200 OK</p>
<p><code>{     &quot;nickname&quot;: &quot;사용자 닉네임&quot;,     &quot;profile_image&quot;: &quot;사용자 프로필 이미지 S3 경로&quot; }</code>
401 Unauthorized
None | None |  |  |
|  | 사용자 정보 수정
(프로필, 닉네임) | PATCH | Include | <code>{     &quot;nickname&quot;: &quot;사용자 닉네임&quot;,     &quot;profile_image&quot;: &quot;사용자 프로필 이미지 경로&quot; }</code>
“user_id 사용자 카카오 로그인 식별자로 조회”
”이미지 - formdata”</p>
<p><code>{   &quot;file&quot; : 이미지 }</code> | 200 OK</p>
<p><code>{     &quot;message&quot; : ”회원 정보가 수정되었습니다.” }</code> | None |  |  |
|  | /api/users/checkNickname?nickname={nickname}
닉네임 중복 검사 | GET | None | None | 200 OK</p>
<p><code>{     &quot;message&quot; : ”사용 가능한 닉네임입니다.” }</code>
409 Conflict</p>
<p><code>{     &quot;message&quot; : “중복된 닉네임입니다.” }</code> | • ?nickname={nickname}
◦ nickname : 사용자 닉네임 |  |  |
| <strong>강의 정보</strong> | /api/classes
전체 강의 정보 불러오기 | GET | None | None | 200 OK</p>
<p><code>{   &quot;classes&quot;: [     {       &quot;class_id&quot;: 1,        &quot;name&quot;: &quot;강의 제목&quot;,       &quot;banner_image&quot;: &quot;배너 이미지 경로&quot;,       &quot;instructor&quot;: &quot;강사 이름&quot;,        &quot;category&quot;: &quot;카테고리 이름&quot;     },     {       &quot;class_id&quot;: 2,        &quot;name&quot;: &quot;강의 제목&quot;,       &quot;banner_image&quot;: &quot;배너 이미지 경로&quot;,       &quot;instructor&quot;: &quot;강사 이름&quot;,        &quot;category&quot;: &quot;카테고리 이름&quot;     }   ] }</code></p>
<p>400 Request Invalid</p>
<p><code>{     &quot;message&quot;: “강의 정보를 불러오는데 실패했습니다.” }</code> | • ?target={target}
◦ target : 강의 종류 구분
live(라이브), enrolled(수강중), created(개설한), topten(상위10)
◦ target 없으면 전체 강의 조회
• ?target={target}&amp;category={categoryId}
◦ category 없으면 전체 카테고리</p>
<p>• &amp;page={page}
◦ page : 컨텐츠 10개 / 페이지
▪ 무한 스크롤 | 일반파라미터 |  |
|  | /api/classes
강의 생성하기 | POST | Include | <code>{     &quot;class_id&quot;: 1,      &quot;name&quot;: &quot;강의 제목&quot;,     &quot;banner_image&quot;: &quot;배너 이미지 경로&quot;,     &quot;instructor&quot;: &quot;강사 이름&quot;,      &quot;category&quot;: &quot;카테고리 이름&quot;,     &quot;object&quot; : &quot;강의 목표&quot;,     &quot;description&quot;: &quot;강의 소개&quot;,     &quot;instructor_info&quot;: &quot;강사 소개&quot;,     &quot;precourse&quot;: &quot;강의에 필요한 사전 지식 및 준비 안내&quot; }</code> | 201 Created | None |  |  |
| <strong>개별 강의 정보</strong> | /api/classes/{classId}
개별 강의 소개 페이지 정보 불러오기 | GET | None | None
“수강생 여부 확인은 /role api 활용”
“강사/수강생 구분은 /role api 활용” | 200 OK</p>
<p><code>{     &quot;class_id&quot;: 1,      &quot;name&quot;: &quot;강의 제목&quot;,     &quot;banner_image&quot;: &quot;배너 이미지 경로&quot;,     &quot;instructor&quot;: &quot;강사 이름&quot;,      &quot;category&quot;: &quot;카테고리 이름&quot;,     &quot;object&quot; : &quot;강의 목표&quot;,     &quot;description&quot;: &quot;강의 소개&quot;,     &quot;instructor_info&quot;: &quot;강사 소개&quot;,     &quot;precourse&quot;: &quot;강의에 필요한 사전 지식 및 준비 안내&quot; }</code>
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: “강의 정보를 불러오는데 실패했습니다.” }</code> | None | 삭제된 강의 조회할 때 예외 처리 필요 |  |
|  | 개별 강의 정보 수정 - 대시보드 | PATCH | Include | <code>{     &quot;name&quot;: &quot;강의 제목&quot;,     &quot;category_id&quot;: &quot;카테고리 아이디&quot;,     &quot;object&quot; : &quot;강의 목표&quot;,     &quot;description&quot;: &quot;강의 소개&quot;,     &quot;instructor_info&quot;: &quot;강사 소개&quot;,     &quot;precourse&quot;: &quot;강의에 필요한 사전 지식 및 준비 안내&quot;,     &quot;announcement&quot;: &quot;강의 공지&quot; }</code>
”이미지 - formdata”</p>
<p><code>{   &quot;file&quot; : 이미지 }</code> | 200 Ok</p>
<p><code>{     &quot;message&quot;: ”강의 정보가 수정되었습니다.” }</code>
401 Unauthorized
None
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: “강의 정보 수정을 실패했습니다.” }</code> | None |  |  |
|  | /delete
강의 삭제 | DELETE | Include | None
“강사/수강생 구분은 /role api 활용” | 200 OK</p>
<p><code>{     &quot;message&quot;: ”강의가 삭제되었습니다.” }</code>
401 Unauthorized
None
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: ”강의 삭제를 실패했습니다.” }</code> | None |  |  |
| <strong>강의 내 사용자 역할</strong> | /api/classes/{classId}/role
해당 강의의 사용자 역할 - 강사/수강생/관계없음 여부 확인 | GET | Include | None
“강사/수강생 구분은 /role api 활용” | 200 OK</p>
<p><code>{     &quot;role&quot;: &quot;강사/수강생/관계없음&quot;,  }</code>
401 Unauthorized
None
400 Request Invalid
None | None |  |  |
| <strong>강의 대시보드 정보</strong> | /api/classes/{classId}/dashboard
강의 대시보드 정보 불러오기 | GET | Include | None
“강사/수강생 구분은 /role api 활용” | 200 OK</p>
<p><code>{     &quot;class_id&quot;: 1,      &quot;name&quot;: &quot;강의 제목&quot;,     &quot;banner_image&quot;: &quot;배너 이미지 S3 경로&quot;,     &quot;instructor&quot;: &quot;강사 이름&quot;,       &quot;category&quot;: &quot;카테고리 이름&quot;,     &quot;object&quot; : &quot;강의 목표&quot;,     &quot;description&quot;: &quot;강의 소개&quot;,     &quot;instructor_info&quot;: &quot;강사 소개&quot;,     &quot;precourse&quot;: &quot;강의에 필요한 사전 지식 및 준비 안내&quot;     &quot;announcement&quot;: &quot;강의 공지&quot;,     &quot;schedules&quot;: [       {       &quot;schedule_id&quot;:1,       &quot;content&quot;:&quot;강의1&quot;,        &quot;start_time&quot;:&quot;13:00&quot;,        &quot;end_time&quot;:&quot;15:00&quot;       },       {       &quot;schedule_id&quot;:2,       &quot;content&quot;:&quot;강의2&quot;,        &quot;start_time&quot;:&quot;13:00&quot;,        &quot;end_time&quot;:&quot;15:00&quot;       }     ] }</code>
401 Unauthorized
None
400 Request Invalid
None | None |  |  |
| <strong>강의 수강생 정보</strong> | /api/classes/{classId}/dashboard/students
강의를 듣는 수강생 리스트 정보 불러오기 | GET | Include | None
“강사/수강생 구분은 /role api 활용” | 200 OK</p>
<p><code>{     &quot;students&quot;: [       {         &quot;profile_image&quot;: &quot;프로필 이미지 S3 경로&quot;,         &quot;nickname&quot;: &quot;수강생 닉네임&quot;,         &quot;created_at&quot;: &quot;24/07/29&quot;       },       {         &quot;profile_image&quot;: &quot;프로필 이미지 S3 경로&quot;,         &quot;nickname&quot;: &quot;수강생 닉네임&quot;,         &quot;created_at&quot;: &quot;24/07/29&quot;       }     ],     &quot;count&quot;: 10, }</code>
401 Unauthorized
None
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: &quot;수강생 정보를 불러오지 못했습니다.&quot; }</code> | None |  |  |
| <strong>강의 리스트</strong> | /api/classes/{classId}/schedule
강의 일정 불러오기 | GET | None | None | 200 OK</p>
<p><code>{     &quot;schedules&quot;: [       {         &quot;schedule_id&quot;:1,         &quot;content&quot;:&quot;강의1&quot;,          &quot;date&quot;: &quot;24/07/29&quot;,         &quot;start_time&quot;:&quot;13:00&quot;,          &quot;end_time&quot;:&quot;15:00&quot;       },       {         &quot;schedule_id&quot;:2,         &quot;content&quot;:&quot;강의2&quot;,          &quot;date&quot;: &quot;24/07/29&quot;,         &quot;start_time&quot;:&quot;13:00&quot;,          &quot;end_time&quot;:&quot;15:00&quot;       }     ] }</code>
401 Unauthorized
None
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: &quot;강의 일정을 불러오는데 실패했습니다.&quot; }</code> | None |  |  |
|  | 강의 일정 생성 | POST | Include | <code>{     &quot;content&quot;: &quot;강의1&quot;,      &quot;date&quot;: &quot;24/07/29&quot;,     &quot;start_time&quot;:&quot;13:00&quot;,      &quot;end_time&quot;:&quot;15:00&quot; }</code>
“강사/수강생 구분은 /role api 활용” | 201 Created</p>
<p><code>{     &quot;message&quot;: &quot;일정 생성에 성공하였습니다&quot;,     &quot;id&quot;: 3 }</code>
401 Unauthorized
None
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: &quot;강의 일정 추가를 실패했습니다.&quot; }</code> | None |  |  |
|  | 강의 일정 삭제 | DELETE | Include | <code>{     &quot;schedule_id&quot;: 3 }</code>
“강사/수강생 구분은 /role api 활용” | 200 OK</p>
<p><code>{     &quot;message&quot;: &quot;강의 일정이 삭제되었습니다&quot; }</code>
401 Unauthorized
None
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: &quot;강의 일정 삭제를 실패했습니다.&quot; }</code> | None |  |  |
| <strong>수강신청</strong> | /api/classes/{classId}/enroll | POST | Include | None
“수강생 여부 구분은 /role api 활용”
“user_id 사용자 카카오 로그인 식별자로 조회” | 201 Created</p>
<p><code>{     &quot;message&quot;: “수강신청이 완료되었습니다.” }</code>
401 Unauthorized
None
400 Request Invalid</p>
<p><code>{     &quot;message&quot;: ”수강신청을 실패했습니다.” }</code> | None |  |  |
| <strong>카테고리</strong> | /api/categories
카테고리 테이블 리스트 불러오기 | GET | None | None | 200 OK</p>
<p><code>{   &quot;categories&quot;: [     {       &quot;category_id&quot; : 1,       &quot;name&quot; &quot;카테고리 이름&quot;     },     {       &quot;category_id&quot; : 2,       &quot;name&quot; : &quot;카테고리 이름&quot;     }   ] }</code>
400 Request Invalid
None | None |  |  |</p>
<!-- notionvc: d6a98331-d8fd-4dc5-8494-212ace545354 -->