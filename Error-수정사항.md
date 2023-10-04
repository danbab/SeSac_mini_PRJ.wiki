# 알림창 잘 띄우기(23.09.20)
`

    else{
    // 아이디가 없음 처리
    %>
    <script>
    alert("계정이 없으시군요. 회원가입 페이지로 이동합니다");
    </script>
    <%
    response.sendRedirect("register.jsp");
    }

`
위와 같은 코드는 <% %>태그 안에 있는 response.sendRedirect("register.jsp")의 우선순위가 높기 때문에 
alert가 발생하지 않고 넘어가버릴 가능성이 있다.

저 부분을 지우고
스크립트 안에서

`alert("계정이 없으시군요. 회원가입 페이지로 이동합니다");`

`location.href="register.jsp"`

추가해주면 잘 작동한다

### CSS 파일이 적용이 안될때
브라우저에서 ctrl + F5를 누르면 기존의 캐시를 무시하고 새로고침됨


# 서버 사이드와 클라이언트 사이드
session.invalidate()는 서버 사이드임
<%
session.invalidate();
%>
이렇게만 사용할 수 있음

그런데 <script> 태그로 감싼 코드는 클라이언트 사이드임

 <script>
function logout(){
    	
    	alert('로그아웃되었습니다');
    	HttpSession session = request.getSession();
    	session.invalidate();

    	location.href = 'main.jsp';
    }
</script>
위와 같은 코드는 session이 무효화 되지 않음


# ajax의 작동
- 
    
    ```java
    //view.jsp
    <button type="button" class="btn btn-primary" 
    onclick="albumview('albumView.jsp?albumId=<%=a.getAlbumId()%>')">앨범 정보</button>
    
    function albumview(i) {
    		console.log('함수가 albumId와 함께 호출되었습니다:', i);
    	    // AJAX 요청 생성
    	    const xhr = new XMLHttpRequest();
    	 //   const target = 'albumView.jsp?albumId=' + i;
    	    const target = i;
    	    console.log(target);
    	    
    	    // 요청을 보낼 페이지 URL 설정
    	    xhr.open('GET', target, true);
    
    	    // 요청이 완료되면 실행될 함수 정의
    	    xhr.onload = function () {
    	        if (xhr.status === 200) {
    	            // 응답으로 받은 HTML을 section 요소에 삽입
    	            document.querySelector('section').innerHTML = xhr.responseText;
    	            // 이전 페이지로 돌아가기 기능 활성화
    	            /* window.history.pushState({ page: "album", albumId: i }, null, target); */
    	        } else {
    	            alert('페이지 로드 중 오류가 발생했습니다.');
    	        }
    	    };
    	    
    	    // 요청 보내기
    	    xhr.send();
    	}
    ```
    
    section에 들어있는 view에서 앨범정보 버튼을 누르면
    
    ajax를 통해 section에는 새로운 페이지인 “albumView.jsp?albumId=#”가 보여지게됨
    
    그저 보여지는 것일뿐 active한 화면이 아니다. 
    
    ```java
    //albumView.jsp
    <button type="button" class="btn btn-primary" 
    						 onclick="~~albummod~~('albumMod.jsp?albumId=<%=album.getAlbumId()%>')">정보수정</button>
                          albumview
    
    function albummod(i) {
    		console.log('함수가 albumId와 함께 호출되었습니다:', i);
    	    // AJAX 요청 생성
    	    const xhr = new XMLHttpRequest();
    	    const target = 'albumMod.jsp?albumId=' + i;
    	    console.log(target);
    	    
    	    // 요청을 보낼 페이지 URL 설정
    	    xhr.open('GET', target, true);
    
    	    // 요청이 완료되면 실행될 함수 정의
    	    xhr.onload = function () {
    	        if (xhr.status === 200) {
    	            // 응답으로 받은 HTML을 section 요소에 삽입
    	            document.querySelector('section').innerHTML = xhr.responseText;
    	            // 이전 페이지로 돌아가기 기능 활성화
    	            /* window.history.pushState({ page: "album", albumId: i }, null, target); */
    	        } else {
    	            alert('페이지 로드 중 오류가 발생했습니다.');
    	        }
    	    };
    	    
    	    // 요청 보내기
    	    xhr.send();
    	}
    ```
    
    아무리 albumView에서 albummod라는 함수를 호출하고 싶어도
    
    section에서 보여지는 albumView의 화면은 ajax가 요청한 결과물이 화면으로 보여지는 것일뿐 active한 페이지가 load된 것이 아니므로 albummod라는 함수를 찾을 수조차 없음
    
    section이 담고 있는 페이지는 (section이 인지하는 코드영역은) view.jsp이다.
    
    → albumView의 정보수정 버튼이 view에만 정의되어있는 albumview라는 함수를 호출할 수 있다 → 왜? section이 인지하는 코드는 view.jsp이니까.. 
    
    > ajax 사용의 편의를 위해 common.js 에 함수들을 정의해놓고
    jsp에서 common.js를 로드하면 함수를 자유롭게 사용할 수 있다.
    ~~(albumView.jsp에서 view.jsp의 함수를 사용했듯이)~~
    >

# button의 이벤트 버블링

```java
//main의 section에 albumView.jsp를 렌더링
function albumview(i) {
		console.log('함수가 albumId와 함께 호출되었습니다:', i);
	    // AJAX 요청 생성
	    const xhr = new XMLHttpRequest();
	    const target = i;
	    console.log(target);
	    
	    // 요청을 보낼 페이지 URL 설정
	    xhr.open('GET', target, true);

	    // 요청이 완료되면 실행될 함수 정의
	    xhr.onload = function () {
	        if (xhr.status === 200) {
	            // 응답으로 받은 HTML을 section 요소에 삽입
	            document.querySelector('section').innerHTML = xhr.responseText;
	        } else {
	            alert('페이지 로드 중 오류가 발생했습니다.');
	        }
	    };
	    xhr.send();
	}

function updateAlbumAndShowAlbumView(albumId) {
		        // updateAlbum 함수 호출
		        updateAlbum(albumId, function() {
		            // updateAlbum이 완료되면 albumView 함수 호출
		            albumview('albumView.jsp?albumId=' + albumId);
		        });
		    }
		 
function submitCommentAndShowAlbumView(albumId) {
			 // submitComment 함수 호출
		        submitComment(albumId, function() {
		            // submitComment이 완료되면 albumView 함수 호출
		            albumview('albumView.jsp?albumId=' + albumId);
		        });
		    }
```

각기 다른 버튼에서 비슷한 구조의 함수를 호출했다.

```java
//albumMod.jsp
<button type="button" class="btn btn-primary"
				onclick="updateAlbumAndShowAlbumView(<%=albumId%>);">수정완료
			</button>

//albumView.jsp
<button class="btn btn-primary"
				onclick="submitCommentAndShowAlbumView(<%=albumId%>);">댓글 작성
			</button>
```

albumMod에서 버튼을 눌렀을 때는 ajax가 정상적으로 작동,

albumView 페이지를 다시 렌더링 해준다.

albumView에서 버튼을 눌렀을 때는 albumView가 렌더링 되지 않고 

home화면으로 보내버린다. 

### → Why?

**두 버튼의 차이점은 *type="button"*** 

버튼의 type은 기본적으로 submit

submit은 어떠한 action이건 페이지를 리로드하는 특징이 있다.

그래서 ‘댓글작성’ 버튼은 home화면이 리로드 된 것. 

(우리의 url은 ajax 때문에 항상 home이니까)

type=”button”으로 지정하면 폼을 제출하지 않게 되고

onclick에 들어간 ajax 기능만 온전히 실행이 됨

### →Conclusion

AJAX를 통해 비동기적으로 처리하고 싶을 때에는 type=”button”을 명시하는 것이 좋다