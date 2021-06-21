[스마트에디터2 적용 참고](https://blog.naver.com/javaking75/220249200436)
[이미지 업로드 JSP 참고](https://blog.naver.com/javaking75/220249200436)

===================================================================================================

Write.jsp (순서 주의!! function 스크립트는 textarea 밑에 위치해야함)
```
<script type="text/javascript" src="./smarteditor2/js/HuskyEZCreator.js" charset="utf-8"></script>
<script src="./js/jquery-3.6.0.js"></script>

<form action="./FAQAddAction.faq" method="post" name="fr">
   <textarea name="faq_content" id="smartEditor" style="width: 100%; height: 412px;"></textarea>
</form>

<script type="text/javascript">
   var oEditors = []; 
   
   nhn.husky.EZCreator.createInIFrame({ 
      oAppRef : oEditors, 
      elPlaceHolder : "smartEditor", 
      sSkinURI : "./smarteditor2/SmartEditor2Skin.html",
      fCreator : "createSEditor2", 
      htParams : { 
         bUseToolbar : true, // 툴바 사용 여부
         bUseVerticalResizer : false, // 입력창 크기 조절바 사용 여부
         bUseModeChanger : false // 모드 탭(Editor | HTML | TEXT) 사용 여부

         } 
   });


   $(function() { 
      $("#savebutton").click(function() { 
         oEditors.getById["smartEditor"].exec("UPDATE_CONTENTS_FIELD", []); 
         
         var content = document.getElementById("smartEditor").value;
         
         if(document.fr.faq_sub.value == ""){
            alert("제목을 입력해주세요");
            return false;
         }
          
         if(content == "" || content == null || content == '&nbsp;' || content == '<br>' || content == '<br/>' || content == '<p>&nbsp;</p>'){
            alert("본문을 작성해주세요."); 
            oEditors.getById["smartEditor"].exec("FOCUS"); 
            return; 
         } 
          
         document.fr.submit(); 
         
         }); 
      })
         
</script>
```


===================================================================================================


WebConent/smarteditor2/sample/photo_uploader/attach_photo.js

```
function html5Upload() {	
    	var tempFile,
    	    sUploadURL;
    	sUploadURL= './file_uploader_html5.jsp'; 	//upload URL
       // WebConent/smarteditor2/sample/photo_uploader/file_uploader_html5.jsp 생성!!!
    	
    	//파일을 하나씩 보내고, 결과를 받음.
    	for(var j=0, k=0; j < nImageInfoCnt; j++) {
    		tempFile = htImageInfo['img'+j];
    		try{
	    		if(!!tempFile){
	    			//Ajax통신하는 부분. 파일과 업로더할 url을 전달한다.
	    			callAjaxForHTML5(tempFile,sUploadURL);
	    			k += 1;
	    		}
	    	}catch(e){}
    		tempFile = null;
    	}
	}
```
===================================================================================================

WebConent/smarteditor2/sample/photo_uploader/attach_photo.js
```
	function callFileUploader (){
 		oFileUploader = new jindo.FileUploader(jindo.$("uploadInputBox"),{
 			sUrl  : './file_uploader.jsp',	//샘플 URL입니다.
                 // WebConent/smarteditor2/sample/photo_uploader/file_uploader.jsp 생성!!!

 	        sCallback : './callback.html',	//업로드 이후에 iframe이 redirect될 콜백페이지의 주소
 	    	sFiletype : "*.jpg;*.png;*.bmp;*.gif",						//허용할 파일의 형식. ex) "*", "*.*", "*.jpg", 구분자(;)	
 	    	sMsgNotAllowedExt : 'JPG, GIF, PNG, BMP 확장자만 가능합니다',	//허용할 파일의 형식이 아닌경우에 띄워주는 경고창의 문구
 	    	bAutoUpload : false,									 	//파일이 선택됨과 동시에 자동으로 업로드를 수행할지 여부 (upload 메소드 수행)
 	    	bAutoReset : true 											// 업로드한 직후에 파일폼을 리셋 시킬지 여부 (reset 메소드 수행)
 	    }).attach({
```
===================================================================================================


WebConent/smarteditor2/sample/photo_uploader/file_uploader_html5.js

```
<%@page import="java.io.*"%>
<%@page import="java.util.UUID"%>
<%@page import="java.text.SimpleDateFormat"%>
 
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%

		//파일정보
		String sFileInfo = "";
		//파일명을 받는다 - 일반 원본파일명
		String filename = request.getHeader("file-name");
		//파일 확장자
		String filename_ext = filename.substring(filename.lastIndexOf(".") + 1);
		//확장자를소문자로 변경
		filename_ext = filename_ext.toLowerCase();
		
		//이미지 검증 배열변수
		String[] allow_file = { "jpg", "png", "bmp", "gif" };
		
		//돌리면서 확장자가 이미지인지 
		int cnt = 0;
		for (int i = 0; i < allow_file.length; i++) {
		    if (filename_ext.equals(allow_file[i])) {
		        cnt++;
		    }
		}
		
		//이미지가 아님
		if (cnt == 0) {
		    out.println("NOTALLOW_" + filename);
		} else {
		    //이미지이므로 신규 파일로 디렉토리 설정 및 업로드   
		    //파일 기본경로
		    String dftFilePath = request.getSession().getServletContext().getRealPath("/");
		    //파일 기본경로 _ 상세경로
		    String filePath = dftFilePath +"upload" + File.separator;
		    File file = new File(filePath);
		    if (!file.exists()) {
		        file.mkdirs();
		    }
		    String realFileNm = "";
		    SimpleDateFormat formatter = new SimpleDateFormat("yyyyMMddHHmmss");
		    String today = formatter.format(new java.util.Date());
		    realFileNm = today + UUID.randomUUID().toString() + filename.substring(filename.lastIndexOf("."));
		    String rlFileNm = filePath + realFileNm;
		    ///////////////// 서버에 파일쓰기 ///////////////// 
		    InputStream is = request.getInputStream();
		    OutputStream os = new FileOutputStream(rlFileNm);
		    int numRead;
		    byte b[] = new byte[Integer.parseInt(request.getHeader("file-size"))];
		    while ((numRead = is.read(b, 0, b.length)) != -1) {
		        os.write(b, 0, numRead);
		    }
		    if (is != null) {
		        is.close();
		    }
		    os.flush();
		    os.close();
		    ///////////////// 서버에 파일쓰기 /////////////////
		
		    // 정보 출력
		    sFileInfo += "&bNewLine=true";    
		    sFileInfo += "&sFileName=" + filename;    
		    sFileInfo += "&sFileURL=/WebTeamProject3/upload/"+realFileNm;
		    out.println(sFileInfo);
		    System.out.println(sFileInfo);
		}
 
%>

```
===================================================================================================


WebConent/smarteditor2/sample/photo_uploader/file_uploader.js

```
 
<%@page import="java.io.FileOutputStream"%>
<%@page import="java.io.OutputStream"%>
<%@page import="java.io.InputStream"%>
<%@page import="java.util.UUID"%>
<%@page import="java.text.SimpleDateFormat"%>
<%@page import="java.io.File"%>
<%@page import="org.apache.commons.fileupload.FileItem"%>
<%@page import="java.util.List"%>
<%@page import="org.apache.commons.fileupload.disk.DiskFileItemFactory"%>
<%@page import="org.apache.commons.fileupload.servlet.ServletFileUpload"%>
 
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Insert title here</title>
</head>
<body>

<%

			request.setCharacterEncoding("utf-8");
			
			String return1="";
			String return2="";
			String return3="";
			String name = "";
			 
			if (ServletFileUpload.isMultipartContent(request)){
			    ServletFileUpload uploadHandler = new ServletFileUpload(new DiskFileItemFactory());
			    uploadHandler.setHeaderEncoding("UTF-8");
			    List<FileItem> items = uploadHandler.parseRequest(request);
			    for (FileItem item : items) {
			        if(item.getFieldName().equals("callback")) {
			            return1 = item.getString("UTF-8");
			        } else if(item.getFieldName().equals("callback_func")) {
			            return2 = "?callback_func="+item.getString("UTF-8");
			        } else if(item.getFieldName().equals("Filedata")) {
			            if(item.getSize() > 0) {
			      
			                name = item.getName().substring(item.getName().lastIndexOf(File.separator)+1);
			                String filename_ext = name.substring(name.lastIndexOf(".")+1);
			                filename_ext = filename_ext.toLowerCase();
			                String[] allow_file = {"jpg","png","bmp","gif"};
			                int cnt = 0;
			                for(int i=0; i<allow_file.length; i++) {
			                    if(filename_ext.equals(allow_file[i])){
			                        cnt++;
			                    }
			                }
			                if(cnt == 0) {
			                    return3 = "&errstr="+name;
			                } else {

			                	//파일 기본경로
			                    String dftFilePath = request.getSession().getServletContext().getRealPath("/");
			                    //파일 기본경로 _ 상세경로
			                    String filePath = dftFilePath +"upload" + File.separator;
			                    
			                    System.out.println(dftFilePath);
			                    
			                    File file = null;
			                    file = new File(filePath);
			                    if(!file.exists()) {
			                        file.mkdirs();
			                    }
			                     
			                    String realFileNm = "";
			                    SimpleDateFormat formatter = new SimpleDateFormat("yyyyMMddHHmmss");
			                    String today= formatter.format(new java.util.Date());
			                    realFileNm = today+UUID.randomUUID().toString() + name.substring(name.lastIndexOf("."));
			                    
			                	
			                	
			                     
			                    String rlFileNm = filePath + realFileNm;
			                    ///////////////// 서버에 파일쓰기 ///////////////// 
			                    InputStream is = item.getInputStream();
			                    OutputStream os=new FileOutputStream(rlFileNm);
			                    int numRead;
			                    byte b[] = new byte[(int)item.getSize()];
			                    while((numRead = is.read(b,0,b.length)) != -1){
			                        os.write(b,0,numRead);
			                    }
			                    if(is != null) {
			                        is.close();
			                    }
			                    os.flush();
			                    os.close();
			                    ///////////////// 서버에 파일쓰기 /////////////////
			                     
			                    return3 += "&bNewLine=true";
			                                // img 태그의 title 옵션에 들어갈 원본파일명
			                    return3 += "&sFileName="+ name;
			                    return3 += "&sFileURL=/WebTeamProject3/upload/"+realFileNm;
			                }
			            }else {
			                  return3 += "&errstr=error";
			            }
			        }
			    }
			}
			System.out.println(return1+return2+return3);
			response.sendRedirect(return1+return2+return3);
 
%>


</body>
</html>

```
===================================================================================================

