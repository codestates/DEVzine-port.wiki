# 👌 `200OK` contributors
<table>
    <tr>
        <td align="center" width="130px" height="160px">
            <a href="https://github.com/vodkamitlime"><img height="100px" width="100px" src="https://avatars.githubusercontent.com/u/75682050?s=460&u=0988d14e9abb4f0105746182fca76a3c1e61de53&v=4" /></a>
            <br />
            <a href="https://github.com/vodkamitlime">vodkamitlime</a>
        </td>
       <td align="center" width="130px" height="160px">
            <a href="https://github.com/hyoogu"><img height="100px" width="100px" src="https://avatars.githubusercontent.com/u/40759230?v=4" /></a>
            <br />
            <a href="https://github.com/hyoogu">hyoogu</a>
        </td>
        <td align="center" width="130px" height="160px">
            <a href="https://github.com/jong-ah"><img height="100px" width="100px" src="https://avatars.githubusercontent.com/u/81145387?v=4" /></a>
            <br />
            <a href="https://github.com/jong-ah">jong-ah</a>
        </td>
         <td align="center" width="130px" height="160px">
            <a href="https://github.com/bmaner"><img height="100px" width="100px" src="https://avatars.githubusercontent.com/u/78008369?v=4" /></a>
            <br />
            <a href="https://github.com/bmaner">bmaner</a>
        </td>
    </tr>
    <tr>
      <td align="center">
        <a>Haeun</a>
       </td>
      <td align="center">
        <a>HyoSeung</a>
      </td>
      <td align="center">
           <a>JongAh</a>
        </td>
        <td align="center">
            <a>SeongHyeon</a>
        </td>
    </tr>
</table>

## Haeun
* **Role**: Team Member
* **Position**: BE(Back-End)
* **Stack**: Nodejs, Cheerio, Express, Mongoose, MongoDB, Node-schedule, Redis 
<details>
<summary>👩‍💻 Contribution</summary>

### Common
- API 문서 작성
- BackEnd SR 정리
- BackEnd 기능 Flowchart 작성 
- 팀 발표 Script 작성 

### Server
- **Setting**
    - 전체 Controllers & Routers 설치 
    - 로컬, 배포 서버와 DB 연결
- **Admin**
    - 전체 승인 기고글 조회 
- **Cache**
    - Redis 인스턴스 생성 및 서버 연결
    - Caching 설계도 작성
    - Articles Cache
        - 캐싱을 위한 최근 2주 기사 데이터 조회 함수 구현
        - 기존 캐시 삭제 이후 신규 캐시 등록 함수 구현
        - 전체 기사 캐시 존재 여부 함수 구현 
        - 개별 기사 캐시 존재 여부 함수 구현 
        - 개별 기사 캐시 조회수 업데이트 함수 구현
    - Contributions Cache
        - 캐싱을 위한 전체 승인 기고글 조회 함수 구현 
        - 기존 캐시 삭제 이후 신규 캐시 등록 함수 구현
        - 전체 기고글 캐시 존재 여부 함수 구현 
        - 개별 기고글 캐시 존재 여부 함수 구현
        - 개별 기고글 캐시 등록 함수 구현  
        - 개별 기고글 캐시 조회수 업데이트 함수 구현  
- **Crawler**
    - 크롤링 대상 사이트 (3개) 및 대상 키워드 (10개) 구상 
    - 3개 IT 매체의 기사 수집 크롤러 구현
        - 보안뉴스
        - It World
        - Coding World News
    - 최근 24시간 이내 기사 수집 크롤링 함수 구현
    - 최근 48시간 이내 기사 수집 크롤링 함수 구현
    - Node-schedule 를 활용한 기사 크롤링 자동화 (월-토 오전 6시)
- **Email**
    - 구독자 이메일 와이어프레임 제작 
    - Node-schedule 를 활용한 이메일 발송 자동화 (월-토 오전 7시)
- **Users**
    - 회원탈퇴 시 등록된 기고자명 'anonymous' 로 변경
- **Visual**
    - 통계 데이터 캐싱 여부 확인하는 미들웨어 구현
    - Articles 통계 
        - 전체 기간 기사 조회수 TOP 5         
        - 당일 수집된 기사 키워드 TOP 5
        - 최근 한 달 수집된 기사 키워드 TOP 5
        - 전체 기간 기사 키워드 TOP 5
    - Users 통계 
        - 회원가입한 유저 성별 집계
        - 회원가입한 유저 세대별 집계
        - 회원가입한 유저별/성별 분포도 
        - 회원가입한 유저 직무 TOP 5
        - 회원가입한 유저 사용 프로그래밍 언어 TOP 5

### DB
- MongoDB Atlas 설치 : 배포용, 개발용
- DB Schema 설계 : 9개 Collections
- DB Models 생성 : 8개 Models
- DB Options 정리 : 7개 세부 Field
- DB Seed Data 생성 및 추가 : 
    - Admin 1 개
    - Articles 120 개 
    - Contributions 15 개
    - Newsletter 3 개
    - Subscribers 4 개
    - Users 64 개

+ **서버 및 클라이언트 https 배포 완료***
    + s3, ec2 설치
    + 파이프라인 생성
    + 도메인 구매 및 인증서 발급
    + https 연결 확인
+ **뉴스 목록 조회**
    + 뉴스 최신 순으로 12개 조회
    + get '/articlelist'
+ **(연속)뉴스 목록 조회**
    + 더 보기 버튼을 눌러 요청을 받았을 때 그 다음 요청에 대한 결과 반환
    + get '/:curdata'
    + 연속 된 요청 처리
+ **passport 도입**
    + 새로운 스택 도입을 위한 공부
    + 전체적인 구조 이해
+ **signin 기능 추가**
    + 일반 사용자 로그인, db 조회
    + post '/signin'
    + 토큰 생성
+ **signout 기능 추가**
    + 로그아웃 처리 후 세션 삭제
    + post '/signout'
    + 로그인 정보가 담긴 세션 삭제
+ **signup 기능 추가**
    + 회원가입 시 사용자 정보 db 등록 
    + post /signup
    + passportjs 인증
+ **MyPage 정보 조회**
    + 마이페이지에서 유저 개인정보 조회
    + get '/mypage'
+ **MyPage 정보 수정**
    + 개인정보 수정 및 구독 유지 및 취소 기능
    + patch '/mypage'
+ **개별 기사 정보 조회 기능**
    + 개별 기사 정보 조회 및 조회수 1 추가
    + get /:article_id
    + 해당 기사 조회수 + 1
+ **구독 신청 기능**
    + 해당 유저의 구독 여부 전환
    + post '/subscribe'
+ **시각화를 위한 통계 자료**
    + 크롤링한 데이터 기초 통계 분석 후 결과 전달
    + get '/visual'
    + 유저 성별 통계
    + 현 시점으로부터 지난 한 달 간의 기사 분야별 갯수
    + 일별 기사 분야별 갯수
+ **기사 정보 크롤링**
    + 클라이언트에 보낼 뉴스 기사 정보를 가져오기 위한 크롤링
    + 검색 키워드 선정, url 선정
    + 사이트 크롤링 test
    + 사이트1 크롤링
    + 사이트2 크롤링
    + 사이트3 크롤링
+ **기고글에 대한 요청 기능**
    + 사용자가 요청한 기고한 글에 대한 게시 / 수정 / 삭제 요청
+ **마이페이지 기고 처리 현황 정보**
    + 요청한 기고 정보의 진행 상황 확인
    + get '/contribution'
+ **DB Seed Setting**
    + 설정된 스키마에 DB 시드 데이터 추가
    + DB 스키마에 맞게 dummy data 제작
    + DB Seed 추가
    + 각 테이블에서 자료 받아와지는지 test
+ **sign up 이메일 인증**
    + 회원가입 시 이메일 인증
    + 임시 DB 생성
    + nodemailer를 통한 인증 메일 발송
    + 링크 클릭 시 인증 완료
+ **관리자 권한 계정**
    + 관리자 계정 정보를 위한 DB 생성
    + 관리자 계정 DB 모델 정의
    + 일반 유저보다 높은 권한 부여 및 처리
</details>


## HyoSeung
* **Role**: Team Leader
* **Position**: BE(Back-End)
* **Stack**: 
<details>
<summary>👨‍💻 Contribution </summary>

+ **전체 회원 수 조회**
    + 회원 혹은 구독자 수 정보 전송
    + GET '/'
+ **DB Setting**
    + mongoDB 설치 
    + DB 연결
    + 데이터 모델 정의
+ **Deploy Test**
    + 배포 된 클라이언트 / 서버 / DB 연결 확인
    + 클라이언트에서 서버에 요청을 보내면 DB에서 받아온 정보를 반환하는 메시지 클라이언트에서 확인
+ **서버 및 클라이언트 https 배포 완료***
    + s3, ec2 설치
    + 파이프라인 생성
    + 도메인 구매 및 인증서 발급
    + https 연결 확인
+ **뉴스 목록 조회**
    + 뉴스 최신 순으로 12개 조회
    + get '/articlelist'
+ **(연속)뉴스 목록 조회**
    + 더 보기 버튼을 눌러 요청을 받았을 때 그 다음 요청에 대한 결과 반환
    + get '/:curdata'
    + 연속 된 요청 처리
+ **passport 도입**
    + 새로운 스택 도입을 위한 공부
    + 전체적인 구조 이해
+ **signin 기능 추가**
    + 일반 사용자 로그인, db 조회
    + post '/signin'
    + 토큰 생성
+ **signout 기능 추가**
    + 로그아웃 처리 후 세션 삭제
    + post '/signout'
    + 로그인 정보가 담긴 세션 삭제
+ **signup 기능 추가**
    + 회원가입 시 사용자 정보 db 등록 
    + post /signup
    + passportjs 인증
+ **MyPage 정보 조회**
    + 마이페이지에서 유저 개인정보 조회
    + get '/mypage'
+ **MyPage 정보 수정**
    + 개인정보 수정 및 구독 유지 및 취소 기능
    + patch '/mypage'
+ **개별 기사 정보 조회 기능**
    + 개별 기사 정보 조회 및 조회수 1 추가
    + get /:article_id
    + 해당 기사 조회수 + 1
+ **구독 신청 기능**
    + 해당 유저의 구독 여부 전환
    + post '/subscribe'
+ **시각화를 위한 통계 자료**
    + 크롤링한 데이터 기초 통계 분석 후 결과 전달
    + get '/visual'
    + 유저 성별 통계
    + 현 시점으로부터 지난 한 달 간의 기사 분야별 갯수
    + 일별 기사 분야별 갯수
+ **기사 정보 크롤링**
    + 클라이언트에 보낼 뉴스 기사 정보를 가져오기 위한 크롤링
    + 검색 키워드 선정, url 선정
    + 사이트 크롤링 test
    + 사이트1 크롤링
    + 사이트2 크롤링
    + 사이트3 크롤링
+ **기고글에 대한 요청 기능**
    + 사용자가 요청한 기고한 글에 대한 게시 / 수정 / 삭제 요청
+ **마이페이지 기고 처리 현황 정보**
    + 요청한 기고 정보의 진행 상황 확인
    + get '/contribution'
+ **DB Seed Setting**
    + 설정된 스키마에 DB 시드 데이터 추가
    + DB 스키마에 맞게 dummy data 제작
    + DB Seed 추가
    + 각 테이블에서 자료 받아와지는지 test
+ **sign up 이메일 인증**
    + 회원가입 시 이메일 인증
    + 임시 DB 생성
    + nodemailer를 통한 인증 메일 발송
    + 링크 클릭 시 인증 완료
+ **관리자 권한 계정**
    + 관리자 계정 정보를 위한 DB 생성
    + 관리자 계정 DB 모델 정의
    + 일반 유저보다 높은 권한 부여 및 처리

</details>

## JongAh
* **Role**: Team Member
* **Position**: FE(Front-End)
* **Stack**: JavaScript, React, Redux, SCSS, Figma
<details>
<summary>👩‍💻 Contribution</summary>

+ **Wireframe/UI Design 제작**
    + Figma, photoshop, Illustrator, freepick을 활용하여 Wireframe 및 UI Design(desktop) 제작
    + Wireframe - 18 page 제작
    + UI Design(desktop) - 13개 page 제작
+ **SCSS/Redux 셋팅**
    + SCSS의 variables, loop, mixin, placeholder를 활용하여 반복적으로 사용되는 CSS만들고 반응형을 구현
    + styles 폴더 안에 기능에 따라 base, constants, layout, mixins, modules로 폴더 분리
    + 편리한 수정을 위해 페이지마다의 SCSS은 components 폴더 안 해당 페이지 폴더 안에 저장 
    + Redux를 활용하여 효율적인 state 관리와 검색 기능 구현
    + _actions, _reducers, store 폴더를 만들고 기능에 따라 admin, article, user로 나눠 관리
    + Redux-persist로 새로고침해도 state 유지되게 함
+ **Landing Page 구현**
    + 메인(홈) 화면인 서비스 기능 설명 및 반응형 구현
    + scroll 위치에 따라 회원 수 0에서부터 시작하여 전체수가 보이게 인터렉션 적용
+ **Article List/Contribution List Page 구현**
    + 매거진 보기 클릭 시 화면과 회원이 전달하는 소식 모두 보기 클릭 시 화면 구현
    + data를 DB에서 받아와 redux store 저장 검색(키워드/제목/순서) 기능과 더보기 버튼 구현 
    + 저장된 store Data를 사용하기 때문에 자연스럽게 끊김없는 검색결과 화면을 보여줌
    + 검색한 내용을 알 수 있게 키워드와 제목에 검색 내용을 보여주고, 선택한 순서는 굵게 표시함
    + 초기화 버튼으로 모든 검색 결과를 초기화 할 수 있음
    + 소식 마우스 오버 시 그림자 효과를 줬고, 클릭하면 해당 기사 보기 페이지로 이동
    + 더보기 버튼 누르면 12개씩 기사글 추가
    + react-multi-carousel를 적용함으로 자연스러운 carousel 구현
    + 반응형에 따라 가로의 기사 수가 4개 → 3개 → 1개로 변하고 검색 영역도 가로 → 세로로 변함
+ **Contributions/Contribution Update Page 구현**
    + 하단 DEVzine 기고 신청하기와 마이페이지 기고현황 수정 클릭 시 보이는 화면 구현
    + 로그인할 때 redux store에 저장한 회원정보를 활용해 회원이름을 보이게 함
    + 키워드를 선택하고, 제목과 8자 이상, 200자 이상 입력해야지 기고신청할 수 있게 함
    + 입력된 글자 수는 바로 확인할 수 있고, 조건은 만족하면 노란색으로 변함
    + 내용의 경우, 줄바꿈되는 조건을 만족해야지 줄바꿈이 가능함
    + contribution Update의 경우 Link chilren로 받아온 id를 통해 정보를 요청해 기존 정보를 보여줌
+ **Subscribe Page 구현**
    + 상단 구독하기를 누르면 보이는 화면
    + 비회원일 경우, 이메일 입력 창과 회원가입 유도 버튼이 있음
    + 이메일을 바르게 입력하지 않을 시, 경고문이 보임 
    + 회원일 경우, 로그인할 때 redux store에 저장한 회원정보를 활용해 회원가입한 이메일을 구독하게 함
    + 중복 구독일 경우(구독한 이메일 정보가 있을 경우) 서버에서 오류코드를 전송하고 모달로 '(회원)현재 구독 중입니다 or (비회원)현재 구독 중인 이메일입니다'를 알림
+ **Admin Page 구현**
    + 하단 관리자 로그인 성공 후에 나오는 화면
    + data를 DB에서 받아와 redux store에 저장하여 요청별, 닉네임 검색 기능 구현
    + 승인된 글과 요청 중인 글을 구분하여 render 할 수 있게 구현
    + Link chilren로 id를 보내 제목을 누르면 개별 기고 페이지로 이동하여 해당 내용을 볼 수 있게 구현 (요청건의 경우, 관리자만 확인 가능)
    + 승인 또는 거부를 선택하여 결과를 전송하고 반영된 결과는 admin 승인 목록, 기사 리스트의 carousel, 기고 리스트, 마이페이지에서 확인 가능
+ **Header/Footer 구현**
    + 매 페이지마다 상단과 하단에 고정 위치
    + new Date, setInterval를 활용해 뉴스 갱신 이뤄지는 am 7시에 맞춰 시간을 보여줌
    + 홈(로고), 매거진, 구독, 마이페이지, 로그인(or 로그아웃), 기고 신청, 핵심 데이터으로 이동
    + 모바일인 경우 sidebar가 추가되어 페이지 이동 기능을 함
    + state를 활용해 권한과 조건을 확인하고 header 문구를 변경함 (로그인 여부, 회원/관리자 여부, 요일 여부)
    + 비회원일 경우 '여러분께', 회원일 경우 '${username}께'
    + 일요일 아닐 경우 '새로운 소식을 만들기까지 남은 시간', 일요일일 경우 '전달할 새로운 소식을 차곡차곡 모으는 중입니다'
    + 관리자 & 일요일 아닐 경우 '새로운 소식을 만들기까지 남은 시간', 관리자 & 일요일일 경우 '일요일엔 본능적으로 쉬고, 그 외에는 이성적으로 업무합니다'
+ **Loading/Error page 구현**
    + (loading) 랜딩, 기사 리스트, 기고글 리스트, 핵심 데이터 페이지 전에 1.5초간 로딩을 넣음
    + suspense, lazy 활용
    + animation 효과 활용 (그라데이션 색 변화)
    + viewport에 맞춰 사이즈 조절
    + (error) 잘못된 링크 입력하거나 잘못된 기사, 기고글 보기 페이지로 갔을 경우 3.5초간 나옴
    + setTimeout을 활용
    + 3초에서 -1초씩 줄어들고, 0초가 되었을 경우 랜딩으로 이동
+ **Console, Auth, CustromAxios, Ejs 이메일 CSS 구현**
    + (console) index.html script 활용 200ok만의 console 정보를 확인 할 수 있음
    + (Auth) 각 페이지의 로그인 여부와 회원/관리자 여부를 확인할 수 있게 함
    + (customAxios) axios 모듈화함으로 반복적인 코드를 줄임
    + (ejs email) ejs 파일 안의 inline CSS 구현
</details>

## SeongHyeon
* **Role**: Team Member
* **Position**: FE(Front-End)
* **Stack**: JavaScript, React, Redux, SCSS, Three.js
<details>
<summary>👨‍💻 Contribution</summary>

+ **Implement landing page interaction with animation**
    + implement landing page interaction with Three.js
    + scroll 값에 따른 Three.js의 카메라 객체 position 조작
    + smooth scroll 구현
    + mesh에 click event 발생 시 react-spring으로 animation 처리
+ **Implement touch event function in landing page**
    + 스마트폰에서 사용자가 touch로 Three.js의 카메라 객체 position을 조작할 수 있게 구현
+ **Implement visual page with animating chart**
    + implement chart of visual page and scroll reveal effect
    + data를 DB로부터 받아와 data 변동 시 chart가 유동적으로 변할 수 있도록 axios 요청 결과 값 반영
    + scroll reveal 효과를 적용
    + 반응형 구현
+ **Implement SignIn Modal**
    + header에서 로그인 버튼을 누르면 모달창이 뜨게 구현
    + 이메일, 비밀번호 input
    + 로그인 버튼을 누르면 작성된 이메일, 비밀번호 post 요청
    + 로그인 버튼 구현
    + 반응형 구현
+ **Implement Admin SignIn Modal**
    + Footer에서 관리자 로그인 버튼을 누르면 모달창이 뜨게 구현
    + 이메일, 비밀번호 input
    + 로그인 버튼을 누르면 작성된 이메일, 비밀번호 post 요청
    + 반응형 구현
+ **Implement SignUp Page**
    + 입력받은 사용자 정보를 유효성 검사 및 Post 요청
    + 필수로 이메일, 비밀번호, 비밀번호 확인, 닉네임을 입력하게 함
    + 옵션으로 성별, 나이, 직무(단일선택), 언어(중복선택)을 입력하게 함
    + 유효성을 검사하여 제대로 작성되지 않을 시, 다시 작성하게 함
    + 회원가입 버튼을 누르면 작성된 내용을 post 요청
    + 반응형 구현
+ **Implement MyPage**
    + 입력받은 사용자 정보를 가져오고, 수정하여 전달
    + 기존에 작성된 회원정보를 get 요청
    + 수정된 내용을 patch 요청
    + 로그인이 됐을 때만 마이페이지에 들어올 수 있음
    + 이메일 정보는 수정되지 않으며 그 외 정보는 수정 가능 (회원가입에서 기입한 정보)
    + 구독여부와 게시여부를 마이페이지에서 확인 가능
    + 구독취소 가능
    + 자신의 신청한 기고글과 게시 여부를 확인 가능함 (대기, 승인, 거절)
    + 반응형 구현
+ **Implement ArticleView Page**
    + useParams로 열람하기 원하는 카테고리 및 컨텐츠 ID를 axios get 요청에 반영하여 다양한 카테고리를 하나의 component 안에서 볼 수 있게 구현
    + 개별 기사, 기고 글의 정보 get 요청
    + 리스트 버튼을 누르면 Article List Page로 이동
    + 로그인 전이라면 로그인/회원가입 버튼을 클릭하면 로그인 모달창 뜸
    + 로그인 후라면 전체 게시글 보기 버튼을 클릭하면 해당 게시글 링크로 이동하고 기고글은 전체를 보여주기
    + 반응형 구현

</details>