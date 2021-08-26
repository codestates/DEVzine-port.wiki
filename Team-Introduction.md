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
* **Stack**: 
<details>
<summary>👩‍💻 Contribution</summary>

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
* **Stack**: JavaScript, React, Redux, Sass, Three.js, Figma
<details>
<summary>👩‍💻 Contribution</summary>

+ **UI 디자인(데스크탑/태블릿/모바일)**
    + UI디자인 (데스트탑) - 총 14개 page 제작
    + UI디자인 (태블릿) - 총 14개 page 제작
    + UI디자인 (모바일) - 총 14개 page 제작
+ **Landing Page 구현**
    + 인터렉션 적용 및 서비스 기능 설명
    + 구현된 인터렉션 적용 및 인터렉션 완료 후 화면 구현
    + 스크롤에 따라 핵심기능설명 이미지가 보임
    + 회원 수 0에서부터 시작하여 전체수가 보이게 인터렉션 적용
    + 버튼에 알맞은 링크 이동
    + header, footer 적용
    + 반응형 구현
+ **Article List Page 구현**
    + data를 DB에서 받아와 적용
    + 최신순, 조회순으로 12개 기사글 정렬 (default 최신순)
    + 기사 마우스오버 시, 기사글 색 변화
    + 기사 클릭 시, 해당 기사 보기 페이지로 이동
    + 더보기 버튼 누르면 12개씩 기사글 추가
    + header, footer 적용
    + 반응형 구현
+ **Contributions Page 구현**
    + 기고자로부터 기고하고자 하는 글의 제목, 미리보기 내용, 기고 글의 url, 기고 글의 keyword를 입력받아서 post요청
    + input태그 생성
    + 필수 정보를 입력 받아서 state로 저장
    + formdata 구성
    + axios로 post요청하게 만들기
+ **Contributions Update Page 구현**
    + 기존 기고 글의 정보를 받아와서 화면에 render
    + 수정한 기고 글의 정보를 post요청
    + ...
    + header, footer 적용
    + 반응형 구현
+ **Admin Page 구현**
    + 사용자의 기고 요청, 수정 요청, 삭제 요청을 승인/반려 할 수 있는 기능 구현
    + 승인된 글과 요청 중인 글을 구분하여 render 할 수 있게 구현
    + ...
    + header, footer 적용
    + 반응형 구현
+ **Subscribe Page 구현**
    + 비회원의 경우에 이메일을 입력 받아 구독신청 할 수 있게 구현
    + 회원일 경우 구독하기 버튼을 누르면 로그인한 메일로 구독할 수 있게 구현
    + 이미 구독한 경우 추가로 구독할 수 없게 구현
    + header, footer 적용
    + 반응형 구현
+ **Header 구현**
    + 매 페이지마다 고정 위치, 어느 창에서든 기능 가능하게 구현
    + 뉴스 갱신이 매일 am 7시에 이뤄짐으로 그에 맞춰 시간을 보여줌
    + 로그인 여부에 따라 문구 버튼 '여러분께' or 'OOO님께'
    + 로고를 누를 시 landing page로 이동
    + 로그인/로그아웃을 누를 시 관련 모달창으로 뜸
    + 구독 버튼을 누를 시 구독 페이지로 이동
    + header, footer 적용
    + 반응형 구현
+ **Footer 구현**
    + 매 페이지마다 고정 위치, 어느창에서든 기능 가능하게 구현
    + 좌측엔 팀 정보를 입력
    + 우측엔 '기고 신청'과 '핵심 데이터 보기' 버튼이 있음
    + 기고 신청, 핵심 데이터 보기 버튼을 누를 시 관련 페이지으로 이동
    + header, footer 적용
    + 반응형 구현
</details>

## SeongHyeon
* **Role**: Team Member
* **Position**: FE(Front-End)
* **Stack**: JavaScript, React, Redux, Sass, Three.js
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