<details>
<summary> Week2 Stand up Meeting 2020.08.31</summary>

- date : 2020.08.31
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 초중반 진행중
- total consumed time : 26 min

- today's todos
  - client: 서버 연동, 스프린트 3 진행
  - server: 스프린트 2 진행, login 푸시 등등

- reference : 

</details>

<details>
<summary> Week2 Stand up Meeting 2020.09.01</summary>

- date : 2020.09.01
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 초중반 진행중
- total consumed time : 23 min

- today's todos
  - client: writing page 설문조사 기능 구현, writing page 글쓰기 기능 구현 
  - server: content API 작성, comment 관련 API 작성

- reference : useContext 리액트 훅으로 상태를 관리, 서버에서 한글 받아오기, 날짜 정보를 간략하게 수정하기 <br/>
데이터 시각화 tool : D3 -> chart.js로 바꿈


</details>

<details>
<summary> Week2 Stand up Meeting 2020.09.02</summary>

- date : 2020.09.02
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 초중반 진행중
- total consumed time : 48 min

- today's todos
  - client: 좋아요 버튼
  - server: 좋아요 버튼, 태그 고민

- reference : 
  - signout: req.method = patch / req.body에 {"email" : "deleted@deleted.com"} 담기.               
  - Like 버튼 API 작성, makeContent,patchContent req.body에서 like 삭제 예정.               
  - 비밀번호 alert창 수정. 회원탈퇴 버튼을 마이페이지로 옮김.             
  - 고민 : 댓글, 글쓰기 한 뒤에 페이지 전환


</details>

<details>
<summary> Week2 Stand up Meeting 2020.09.03</summary>

- date : 2020.09.03
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 초중반 진행중
- total consumed time : 47 min

- today's todos
  - client: 모달 창 구현, myContentList 렌더링, 좋아요 버튼 기능
  - server: 수정, 배포

- reference : 
  - bootstrap
  - https://ant.design/components/icon/
  - https://cssdb.co/
  - myContentList API에 제한풀고, mainpage에 필요한 ContentList API 작성(6개 제한), tagContentList API 역순 추가
  - 댓글 대댓글, test 작성 고려

</details>

<details>
<summary> Week2 Stand up Meeting 2020.09.04</summary>

- date : 2020.09.04
- participants : 고건우, 신우현, 손명균, 김유현
- sprint : 초중반 진행중
- total consumed time : 34 min

- today's todos
  - client: 글 삭제, 댓글 삭제, 좋아요 이미지 렌더링, 글 쓰기 공백 수정
  - server: S3 사진 올리기, 수정, 대댓글 API 작성

- reference : 
  - deleteContent 시 "SequelizeForeignKeyConstraintError: Cannot delete or update a parent row" 에러 발생
  - 태그 없어도 createContent 가능하게끔 수정
  - 글 쓰기 할 때 title, tag 공백 수정
  - 미리 정해진 tag list를 제공(클라이언트에서)

</details>