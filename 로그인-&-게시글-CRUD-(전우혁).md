# JWT(JSON Web Token) 로그인

### JWT?

* **JWT 구조: [HEADER], [PAYLOAD], [SIGNATURE]로 구성 되어 있다.**

  * HEADER: Token을 어떻게 해석해야 하는지 명시
  * PAYLOAD: Token에 포함할 내용(회원정보), 누구나 decode가 가능하여 중요내용은 넣으면 안된다.
  * SIGNATURE: [HEADER]와 [PAYLOAD]를 붙여 서버의 'secret'키와 함께 헤더에서 지정한 알고리즘으로 암호화한다.

  

  ![image](https://user-images.githubusercontent.com/43199300/73239122-8ea5d800-41de-11ea-95f8-8e9c2f3c7268.png)

* **장점**

  * 데이터베이스 I/O가 거의 없으며, 서비스를 Stateless하게 만들 수 있다.
  * 서버 확장문제에서 자유롭다.
  * XSS나 쿠키 위변조를 막을 수 있다.

* **단점**

  * 쿠키탈취는 비밀번호를 탈취당하는 것과 똑같기에 해결 방법이 없다.
  * 서버에서 클라이언트 각각의 토큰을 강제로 만료시키지 못한다.
    * 하지만 'secret'키를 변경함으로써 전체 클라이언트의 토큰을 만료시킬 수 있다.

#### 1. 스펙사항

* 가입이 구현되어 있지 않아 User의 password는 DB에 암호화되어 저장되지않는다. (더미데이터를 사용한다.)
  * 가입이 구현된다면 가입 시 password를 암호화하여 DB에 저장 후, 로그인 요청시에 요청이 온 password를 암호화한 후 데이터베이스에 저장된 유저의 비밀번호와 비교할 예정이다.
* 현재 쿠키의 유효시간은 1시간으로 설정하였다.
* XSS를 막기 위해 쿠키에 Httponly(true)를 적용하여 HTTP통신에만 사용하도록 하였다.
* Interceptor를 만들어서 해당 Token이 유효한지 검증한 후에 Controller로 이동하도록 하였다.
  * (단, 첫 login페이지는 제외한다. 자동 로그인을 위해 이 곳에서는 Interceptor를 거치지않고 직접 Controller에서 쿠키를 검사하도록 하였다.)

#### 2. 프로세스

![image](https://user-images.githubusercontent.com/43199300/73239454-7aaea600-41df-11ea-83c7-5f4665b90c19.png)

#### 3. LoginCode Url

* [UserController.java](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/java/com/board/project/blockboard/controller/UserController.java)
* [JwtService.java](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/java/com/board/project/blockboard/service/JwtService.java)
* [UserService.java](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/java/com/board/project/blockboard/service/UserService.java)
---

# 게시글 CRUD

#### 1. 스펙사항

* SPA 구조로 페이지 동작을 구현하여 페이지 전환없이 그 창에서 게시글 작성/수정/삭제가 가능하다.
* CKEditor 4 를 사용하여 게시글 내용을 입력 받도록 하였다.
* CKEditor 4 는 자바스크립트 기능과 한글을 잘 지원하고, 깔끔한 UI여서 이 에디터를 선택하였다. 
* 수정/삭제 버튼은 현재 로그인한 유저와 게시글 작성자가 같을 경우에만 표시된다.
  * 게시글 작성
    * [게시판 명], [게시글 제목], [게시글 내용] 을 입력할 수 있다.
    * 제목이나 내용이 비어있을 시, 서버로 요청을 보내지 않는다.
  * 게시글 수정
    * 수정할 게시글의 id를 서버로 보내 해당 게시글의 정보를 불러와 에디터에 미리 로드한다.
    * [게시판 명], [게시글 제목], [게시글 내용] 을 입력할 수 있다.
  * 게시글 삭제
    * 삭제 버튼을 누르면 보관되지 않고 즉시 삭제된다.
  * 게시글 검색
    * [제목], [작성자], [내용], [제목+내용]을 검색옵션으로 설정할 수 있다.
    * 검색한 결과는 게시글 목록창에 표시된다.
    * 검색한 결과는 [게시판 이름], [게시글 제목], [작성자], [작성 시간] 으로 표시된다.

#### 2. 개발이슈

* 게시글 삽입 쿼리 개발 이슈

  * Mybatis mapper에서 쿼리는 생성이 됐는데 결과값이 'unread'로 출력됨
  * mapper의 resultType 설정을 DTO로 했어야 했는데 primitive Type인 int로만 하여 board_id만 뜨고 나머지 Column들은 모두 'unread' 상태로 출력됐음. resultType 수정 후 해결됨.
  * Data 중 한글로 된 것들은 읽어오지 못해서 jdbc 커넥션에서 encodingType 명시

   `<select id="getBoard_id" parameterType="hashmap" resultType="com.board.project.blockboard.dto.BoardDTO">`

   `url: jdbc:mysql://localhost:3306/block_board?serverTimezone=UTC&characterEncoding=utf8`

* 추후 스티커(이모지) 삽입을 위해 테이블 Character Set 변경
  * 'Post' 테이블의 'post_content' Column만 Character Set을 'utf8' -> 'utf8mb4'로 변경, Collate = 'utf8mb4_unicode_ci'로 변경.

#### 3. 관련 코드 URL

* [PostController.java](https://github.com/han-sy/intern-2020/blob/develop/blockboard/src/main/java/com/board/project/blockboard/controller/PostController.java)
* [postEvent.js](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/resources/static/js/event/postEvent.js)
* [postAjax.js](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/resources/static/js/ajax/postAjax.js)