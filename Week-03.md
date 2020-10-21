<details>
<summary> Week3 Stand up Meeting 2020.09.07</summary>

- date : 2020.09.07
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 중반 진행중
- total consumed time : 45 min

- today's todos
  - client: content에 tag 랜더링, content 글 수정 기능, 좋아요 여부 연결(서버수정 이후), 댓글 삭제
  - server: 사진 API 수정(server), 유저가 누른 좋아요를 불러와야함(서버 수정)

- reference : 
  - 사진 랜더링(client)(서버 이후)
  - a. 검색, 필터링 
  - b. CSS
  - c. PWA, 댓글 수정

</details>

<details>
<summary> Week3 Stand up Meeting 2020.09.08</summary>

- date : 2020.09.08
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 중반 진행중
- total consumed time : 43 min

- today's todos
  - client: 세부 페이지 가면 다이렉팅이 안 되는 부분 수정, 댓글 삭제, 일기 수정 옵션, 버그 잡기
  - server: formdata 보내는 부분 수정, patchContent API 수정, 좋아요(1) & 대댓글(2) API 작성

- reference : 
  - formdata 보내는 부분에서 에러 발생(중요!)
  - 세부 페이지 가면 다이렉팅이 안 됨
  - Unmounted Component Error message

</details>

<details>
<summary> Week3 Stand up Meeting 2020.09.09</summary>

- date : 2020.09.09
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 중반 진행중
- total consumed time : 45 min

- today's todos
  - client: 컨텐츠 설문조사 수정 기능, 댓글 삭제 버튼, 대댓글, 버그 잡기
  - 건우님 : 문제해결 해보고 안되면 질문, CSS 구조
  - server: SSL 발급 받아와서 HTTPS 통신 할 수 있게 하는 설정
  - 배포 : 오늘 끝날 때 쯤. 내일도 OK

- reference : 
  - CSS: 스타일드컴포넌트, 부트스트랩 함께 쓰기로. 
  - 3시 Office Hour 필참해주세요~
  - 버그
  - 1. 회원탈퇴하면 닉네임도 null로 수정(서버)
  - 2. 회원가입 후 다이렉팅, 닉네임 중복 확인창이 안 뜸, 댓글 삭제 시 모달 창 닫기 전에 자동 실행됨, 컨텐트페이지 갈 때 404 에러가 뜸 

</details>

<details>
<summary> Week3 Stand up Meeting 2020.09.10</summary>

- date : 2020.09.10
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 중반 진행중
- total consumed time : 6 min

- today's todos
  - client: 대댓글 렌더링, 보내는 것, 설문조사 마무리, CSS 시작
  - server: SSL 발급 받아와서 HTTPS 통신 할 수 있게 하는 설정
  - 배포: 상황에 따라 배포(완료)

- 중간 배포 후 수정할 부분:
  - 1. 정보 수정할 때 => 비밀번호 8글자 이상으로 해주기
  - 2. 회원탈퇴할 때 => 닉네임 중복 오류 
  - 3. 하트오류
  - 4. 태그 관련 이슈 => DB에서 undefined가 나옴

- reference 

</details>

<details>
<summary> Week3 Stand up Meeting 2020.09.11</summary>

- date : 2020.09.11
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 중반 진행중
- total consumed time : 39 min

- today's todos
  - client: 좋아요 수정 <CSS> 내가 쓴 글 보기, 일기쓰기&수정, 홈페이지&네브바
  - server: patchContent API 수정(태그관련), signout API 수정(닉네임 중복) 오류 해결, createdAt col을 저장할 때 데이터 정리, SSL 발급 받아와서 HTTPS 통신 할 수 있게 하는 설정(도메인이 생겼지만 서버 IP와 연결이 되지 않음)

- reference:
  - getContent API 수정(like 조건에 contentId 추가)
  - advanced: 없는 contentId로 라우터로 가지 못하게 하기

</details>