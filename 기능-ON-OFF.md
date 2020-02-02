## 기능 ON/OFF

* 관리자 로그인시에만 기능 ON/OFF가 가능합니다.

* 새로운 기능을 추가시 자동적으로 체크 목록에 추가되어 보입니다.

* 기능 목록을 조회하는 SQL

  ~~~sql
  SELECT  boardfunction.function_id as functionID,
                  ifnull(functioncheck.company_id,0) as companyID,
                  boardfunction.function_name as functionName,
                  functioncheck.function_data as functionData
          FROM BoardFunction boardfunction
          LEFT OUTER JOIN FunctionCheck functioncheck
          ON boardfunction.function_id = functioncheck.function_id
          AND functioncheck.company_id = #{companyID};
  ~~~

* 다수 기능을 동시에 수정시 한번에 적용되며 게시판 상단에 update되어 나타냅니다.

* 현재 구현 중 고민사항

  * 기능 on/off 여부를 확인시 현재는 상단에 있는 태그문 속성을 통해 확인하는데 보안상 문제가 있어 수정을 어떻게 할지 방법을 고민중에 있습니다. 

* 기능 ON/OFF 구현 링크

  * [FunctionController.java](https://github.com/han-sy/intern-2020/blob/comments/blockboard/src/main/java/com/board/project/blockboard/controller/FunctionController.java)
  * [FunctionMapper.xml](https://github.com/han-sy/intern-2020/blob/comments/blockboard/src/main/resources/mybatis/mapper/FunctionMapper.xml)
  * [FunctionService.java](https://github.com/han-sy/intern-2020/blob/comments/blockboard/src/main/java/com/board/project/blockboard/service/FunctionService.java)
  * [FunctionEvent.js](https://github.com/han-sy/intern-2020/blob/comments/blockboard/src/main/resources/static/js/event/functionEvent.js)
