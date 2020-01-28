# 로그인
#### 1. 스펙사항
* 가입이 구현되어 있지 않아 User의 password는 DB에 암호화되어 저장되지않는다. (더미데이터를 사용한다.)
* Session쿠키는 "{userID}#{companyID}#{serverToken}" 양식으로 클라이언트에게 생성된다.
* 현재 쿠키의 유효시간은 임시로 1시간으로 설정하였다.
* 클라이언트가 요청할 때 마다 서버의 각 Controller에서는 'SessionTokenizer' 클래스를 생성해서 Session쿠키를 Parsing하여 사용한다. (매번 Controller에서 복호화하면 코드가 길고 가독성이 좋지 않아 임시로 이렇게 하였다.)
* 첫 로그인 화면에서 server가 생성해준 Cookie를 계속 가지고 있다면 바로 메인화면으로 전환된다.
* 서버에서 Session을 DB에 저장하여 관리해야 하지만 약식으로 구현을 하였다.

#### 2. 프로세스
![image](https://user-images.githubusercontent.com/43199300/72787788-ee96fe80-3c73-11ea-8a31-bb1a9b6f8179.png)

#### 3. 추후계획
* 시간이 된다면 Client의 sessionID를 DB에 저장하고 서버에서 관리하도록 구현할 예정이다.

#### 4. LoginCode Url
* [UserController.java](https://github.com/han-sy/intern-2020/blob/develop/blockboard/src/main/java/com/board/project/blockboard/controller/UserController.java)

---
# 게시글 CRUD
#### 1. 스펙사항
* SPA 구조로 페이지 동작을 구현하여 페이지 전환없이 그 창에서 게시글 작성/수정/삭제가 가능하다.
* CKEditor 4 를 사용하여 게시글 내용을 입력 받도록 하였다.
* CKEditor 4 는 자바스크립트 기능과 한글을 잘 지원하고, 깔끔한 UI여서 이 에디터를 선택하였다. 
* 수정/삭제 버튼은 현재 로그인한 유저와 게시글 작성자가 같을 경우에만 표시된다.
  * 게시글 작성
     * (올릴 게시판 이름), (게시글 제목), (게시글 내용) 을 입력할 수 있다.
     * 제목이나 내용이 비어있을 시, 서버로 요청을 보내지 않는다.
  * 게시글 수정
     * 수정할 게시글의 id를 서버로 보내 해당 게시글의 정보를 불러와 에디터에 미리 로드한다.
     * (올릴 게시판 이름), (게시글 제목), (게시글 내용) 을 입력할 수 있다.
  * 게시글 삭제
     * 삭제 버튼을 누르면 보관되지 않고 즉시 삭제된다.
  * 게시글 검색(구현 예정)
#### 2. 개발이슈
* 게시글 삽입 쿼리 개발 이슈
  * Mybatis mapper에서 쿼리는 생성이 됐는데 결과값이 'unread'로 출력됨
  * mapper의 resultType 설정을 DTO로 했어야 했는데 primitive Type인 int로만 하여 board_id만 뜨고 나머지 Column들은 모두 'unread' 상태로 출력됐음. resultType 수정 후 해결됨.
  * Data 중 한글로 된 것들은 읽어오지 못해서 jdbc 커넥션에서 encodingType 명시

   `<select id="getBoard_id" parameterType="hashmap" resultType="com.board.project.blockboard.dto.BoardDTO">`

   `url: jdbc:mysql://localhost:3306/block_board?serverTimezone=UTC&characterEncoding=utf8`

#### 3. 관련 코드 URL
[PostController.java](https://github.com/han-sy/intern-2020/blob/develop/blockboard/src/main/java/com/board/project/blockboard/controller/PostController.java)