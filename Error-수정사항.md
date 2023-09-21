### 알림창 잘 띄우기(23.09.20)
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
