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
* **Stack**:  
<details>
<summary>👩‍💻 Contribution</summary>

+ **Action**
    + Action

</details>

## SeongHyeon
* **Role**: Team Member
* **Position**: FE(Front-End)
* **Stack**: 
<details>
<summary>👨‍💻 Contribution</summary>

+ **Action**
    + Action

</details>