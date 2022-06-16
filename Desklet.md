# Desklet
<img src=https://user-images.githubusercontent.com/102746846/174035114-8cee4b88-2139-45b7-92df-6baafba9503e.jpg height=200/>

## 와이어프레임
<img src=https://user-images.githubusercontent.com/102746846/174043661-9eff5cb6-83eb-454f-be5f-a6074b46e22f.jpeg height=500 />
<img src=https://user-images.githubusercontent.com/102746846/174044131-dcce90a3-35e2-460f-a265-d035babb5746.jpeg height=500 />
<img src=https://user-images.githubusercontent.com/102746846/174044161-afb4edda-3611-467c-9741-e572815a435d.jpeg height=500 />
<img src=https://user-images.githubusercontent.com/102746846/174044169-712e0f9a-b2fd-4ca6-bc47-2b2bd268bf21.jpeg height=500 />

## API 명세

|기능|Method|URL|request|response|담당자|
|---|------|---|-------|--------|----|
|로그인|`POST`|/user/auth|<pre>data: {<br>  userId: "iamuser@gmail.com",<br>  password: "123aas4_s-df"<br>}</pre>|<pre>요청처리완료 : success/status(200)<br>{<br>  result: success,<br>  token<br>}<br>요청처리실패 : fail/status(400)<br>{<br>  errorMessage: <br>  "아이디 또는 패스워드가 잘못됐습니다."<br>}</pre>|BE: 김형근<br>FE: 김채운|
|회원가입|`POST`|/users/signup|<pre>data: {<br>  userId: "iamuser@gmail.com",<br>  password: "123aas4_s-df"<br>  nickName: "nick"<br>}</pre>|<pre>요청처리완료 : success/status(200)<br>{<br>  result: success<br>}<br>요청처리실패 : fail/status(400)<br>{<br>  result: fail<br>}</pre>|BE: 김형근<br>FE: 김채운|
|게시글 조회|`GET`|/posts| |<pre>{<br>  title: “우리집 desk환경”,<br>  content:”너무 깨끗해요!”,<br>  nickName: ”nickname123”,<br>  createdAt:”2022-06-10”,<br>  postId:”123qa12s4123we”<br>}</pre>|BE: 김주혁<br>FE: 김채운|
|게시글 작성|`POST`|/posts|<pre>headers: {<br>  authorization:<br>  Bearer ${localStorage.getItem("token")}<br>},<br>data: {<br>   postId: “1313iu123123”,<br>   title: “우리집 desk환경”,<br>   content: “너무 깨끗해요!”, <br>   postImage: image,<br>}</pre>||BE: 김주혁<br>FE: 김채운|
|게시글 수정|`PUT`|/posts/:postId|<pre>headers: {<br>  authorization:<br>  Bearer ${localStorage.getItem("token")}<br>},<br>data: {<br>   postId: “1313iu123123”,<br>   title: “우리집 desk환경”,<br>   content: “너무 깨끗해요!”, <br>   postImage: image,<br>}</pre>|<pre>요청처리완료 : success/status(200)<br>{<br>  result: success<br>}<br>요청처리실패 : fail/status(400)<br>{<br>  result: fail<br>}</pre>|BE: 김주혁<br>FE: 김채운|
|게시글 삭제|`DELETE`|/posts/:postId|<pre>headers: {<br>  authorization:<br>  Bearer ${localStorage.getItem("token")}<br>},<br>data: {<br>   postId: “1313iu123123”<br>}</pre>|<pre>요청처리완료 : success/status(200)<br>{<br>  result: success<br>}<br>요청처리실패 : fail/status(400)<br>{<br>  errorMessage:<br>  "잘못된 접근입니다."<br>}</pre>|BE: 김주혁<br>FE: 김채운|
|상세페이지|`GET`|/posts/:postId||<pre>{<br>  postId: “1233ew1122”,<br>  title: “우리집 desk환경”,<br>  content: “너무 깨끗해요!”,<br>  nickName: “nickname123”,<br>  createdAt:”2022-06-10”,<br>  postImage: image<br>}</pre>|BE: 김주혁<br>FE: 차혜준|
|댓글 조회|`GET`|/comments<br>/:postId||<pre>{<br>  content: “너무 깨끗해요!”,<br>  nickName: “nickname123”,<br>  createdAt:”2022-06-10”,<br>  commentId: "123"<br>}</pre>|BE: 유승재<br>FE: 차혜준|
|댓글 작성|`POST`|/comments|<pre>headers: {<br>  authorization:<br>  Bearer ${localStorage.getItem("token")}<br>},<br>data: {<br>   postId: “1313iu123123”<br>}</pre>|<pre>요청처리완료 : success/status(200)<br>{<br>  result: success<br>}<br>요청처리실패 : fail/status(400)<br>{<br>  errorMessage:<br>  "댓글 작성에 실패하였습니다."<br>}</pre>|BE: 유승재<br>FE: 차혜준|
|댓글 수정|`PUT`|/comments<br>/:commentId|<pre>headers: {<br>  authorization:<br>  Bearer ${localStorage.getItem("token")}<br>},<br>data: {<br>   content: “test”<br>}</pre>|<pre>요청처리완료 : success/status(200)<br>{<br>  result: success<br>}<br>요청처리실패 : fail/status(400)<br>{<br>  errorMessage:<br>  "잘못된 접근입니다."<br>}</pre>|BE: 유승재<br>FE: 차혜준|
|댓글 삭제|`DELETE`|/comments<br>/:commentId|<pre>headers: {<br>  authorization:<br>  Bearer ${localStorage.getItem("token")}<br>}<br></pre>|<pre>요청처리완료 : success/status(200)<br>{<br>  result: success<br>}<br>요청처리실패 : fail/status(400)<br>{<br>  errorMessage:<br>  "잘못된 접근입니다."<br>}</pre>|BE: 유승재<br>FE: 차혜준|
