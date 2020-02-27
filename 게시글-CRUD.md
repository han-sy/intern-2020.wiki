# 게시글 CRUD

#### 1. 스펙사항

* SPA 구조로 페이지 동작을 구현하여 페이지 전환없이 그 창에서 게시글 작성/수정/삭제가 가능하다.
* CKEditor 4 를 사용하여 게시글 내용을 입력 받도록 하였다.
* CKEditor 4 는 자바스크립트 기능과 한글을 잘 지원하고, 깔끔한 UI여서 이 에디터를 선택하였다. 
* 수정/삭제 버튼은 현재 로그인한 유저와 게시글 작성자가 같을 경우에만 표시된다.
  * 게시글 작성
    * [게시판 명], [게시글 제목], [게시글 내용] 을 입력할 수 있다.
    * 제목이나 내용이 비어있을 시, 서버로 요청을 보내지 않고 혹시나 보내지더라도 서버에서 한번 더 Validation을 진행한다.
  * 게시글 수정
    * [게시판 명], [게시글 제목], [게시글 내용] 수정이 가능하다.
  * 게시글 삭제
    * 일반 게시판에 있는 글들을 삭제하면 휴지통으로 이동된다.
    * '임시보관함' 이나 '휴지통'에 있는 게시글을 삭제하면 영구삭제가 된다.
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
 * XSS 공격을 막기위해 EscapeHtml 내용과 UnescapeHtml 내용을 각각 따로 데이터베이스에 저장하였다.

#### 3. 관련 코드 URL

* [PostController.java](https://github.com/han-sy/intern-2020/blob/develop/blockboard/src/main/java/com/board/project/blockboard/controller/PostController.java)
* [PostService.java](https://github.com/han-sy/intern-2020/blob/develop/blockboard/src/main/java/com/board/project/blockboard/service/PostService.java)
* [postEvent.js](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/resources/static/js/event/postEvent.js)
* [postAjax.js](https://github.com/han-sy/intern-2020/blob/feature/postAjax/blockboard/src/main/resources/static/js/ajax/postAjax.js)



