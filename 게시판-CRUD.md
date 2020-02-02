## 게시판 CRUD

#### 1. 스펙사항

* 게시판은 추가/변경/삭제는 `"관리자"`만이 가능하다
  * 관리자확인은 세션 쿠키를 파싱해서 가져온 userID를 통해 회원타입을 확인하여 수정하게 한다. 
  * 관리자로그인시에만 게시판 추가/ 이름변경/ 게시판 삭제등 관리자가 관리가능한 기능의 버튼이 노출된다.
* 게시판은 전체적으로 SPA 구조로 페이지 동작을 구현하여 페이지 전환없이 게시판 서비스 이용이 가능합니다.
* **게시판 추가**
  * 게시판 추가시에 디비에 업로드 되며 board_id는 칼럼에 auto_increment속성을 추가하여 1부터 순차적으로 갖게되며 id는 모든 고객사 게시판들에 대하여 유니크하다. 
  * 게시판 추가시에 탭 맨끝에 추가가 가능하다.
  * 예상되는 오류 및 추후 수정사항
    * 같은 고객사 내에 동일한 게시판명이 추가되지 않도록 수정할 예정입니다.
    * 게시판 내용이 비었을시 추가되지 않도록 수정할 예정입니다.
* **게시판 삭제**
  * 게시판 삭제시에 체크박스 선택을 통해 동시 다중 삭제가 가능하다.
  * 게시판 삭제시에 해당 게시판 내에 모든 게시글 및 댓글은 삭제된다.
* **게시판 수정**
  * 현재 이름 변경이 가능하다. 변경된 데이터에 한해 디비 update를 진행한다.
  * 예상되는 오류 및 추후 수정사항
    * 추가와 같이 동일한 게시판명을 막을 예정입니다.
    * 게시판 내용이 비었을시 추가되지 않도록 수정할 예정입니다.
* 게시판 구현 링크
  * [BoardController.java](https://github.com/han-sy/intern-2020/blob/master/blockboard/src/main/java/com/board/project/blockboard/controller/BoardController.java)
  * [BoardMapper.xml](https://github.com/han-sy/intern-2020/blob/comments/blockboard/src/main/resources/mybatis/mapper/BoardMapper.xml)
  * [BoardService.java](https://github.com/han-sy/intern-2020/blob/comments/blockboard/src/main/java/com/board/project/blockboard/service/BoardService.java)
  * [BoardEvent.js](https://github.com/han-sy/intern-2020/blob/comments/blockboard/src/main/resources/static/js/event/boardEvent.js)

