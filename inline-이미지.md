

# inline 이미지

## 1. 특징
* CKEditor 4의 ‘image2’ 플러그인을 활용하여 서버 로직을 생성
* 파일 검증 예외 처리와 AWS S3에 업로드 후 해당 고유 URL을 return
* 추후 자동 태그 기능을 위해 ‘image2‘ 관련한 여러 플러그인 커스텀 하였음.

## 2. Service Logic

   * 해당 고객사가 inline 이미지 추가 기능을 사용하고 있는지 한번 더 검증한 후에 AWS S3로 업로드를 실행한다.

    @SneakyThrows
    public String uploadImage(HttpServletResponse response, MultipartHttpServletRequest multiFile,
	    int companyId, String editorName) {
	    int functionIdToCheck =
	    StringUtils.equals(editorName, EditorName.POST_EDITOR) ? FunctionId.POST_INLINE_IMAGE
	    : FunctionId.COMMENT_INLINE_IMAGE;
	    
	    if (!(functionValidation.isFunctionOn(companyId, functionIdToCheck))) {
		    return null;
	    }
    
	    response.setCharacterEncoding("UTF-8");
	    response.setContentType("text/html;charset=UTF-8");
	    
	    MultipartFile file = multiFile.getFile("upload");
	    fileValidation.validateUploadImageFile(file);
	    executeUploadImage(response, editorName, companyId, file);
	    return null;
    }
* 에디터에게 업로드한 파일 정보를 넘겨주기 위해 Json을 만들어 에디터로 넘겨준다.

`
      
    private void executeUploadImage(HttpServletResponse response, 
    String editorName, int companyId, MultipartFile file) throws IOException {
	    ObjectMetadata metadata = new ObjectMetadata();
	    String fileName = Common.getNewUUID();
	    String fileUrl = amazonS3Service
	        .upload(fileName, Bucket.INLINE, file.getInputStream(), metadata);
	    JsonObject json = makeJsonObjectToReturnEditor(editorName, companyId, fileName, fileUrl);
	    PrintWriter printWriter = response.getWriter();
	    printWriter.println(json);
	    printWriter.close();
    }
  

  
## 3. 에디터 실행화면
![image](https://user-images.githubusercontent.com/43199300/75519638-074ebd00-5a47-11ea-883e-19031b620ae6.png)


## 4. 관련 코드 링크 
* [FileController.java](https://github.com/han-sy/intern-2020/blob/develop/blockboard/src/main/java/com/board/project/blockboard/controller/FileController.java)
* [FileService.java:269](https://github.com/han-sy/intern-2020/blob/develop/blockboard/src/main/java/com/board/project/blockboard/service/FileService.java)