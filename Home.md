## iui프로젝트 기록 정리
### 2023.09.13(수)_프로젝트 1일차
    - 프로젝트 아이디어 회의를 거쳐 주제 결정 → 주제: 아이유 음원정보 게시판
    - 개괄적인 기능 명세서 작성
    - 유즈케이스 다이어그램 작성
### 2023.09.14(목)_프로젝트 2일차
    - ERD 기초 설계 → MEMBER, ALBUM, SONG, USER_COMMENT
    - 테이블 생성 및 제약조건 설정
    
### 2023.09.15(금)_프로젝트 3일차
    - 계획 구체화 → 명세서 완성, 일정표 작성 완료
    - 레이아웃(스토리보드) 디자인 완료
    - 테이블 컬럼 추가
        - MEMBER.status(NUMBER)
        - SONG.title_check(NUMBER)
    - 유즈케이스 다이어그램 작성

### 2023.09.18(월)_프로젝트 4일차
    - DB 생성 및 샘플 데이터(ALBUM, SONG) 추가
    - VARCHAR2 바이트 크기 100으로 조정
    - MemberDTO, AlbumDTO, SongDTO, UserCommentDTO, MemberDAO 생성 및 커밋
    - MemberDAO: 로그인, 회원가입 기능 구현
    - 메인페이지 로고, 로그인, 회원가입 화면 구현

### 2023.09.19(화)_프로젝트 5일차
    - 회원가입 기능 추가
    - ojdbc6 강제 연결(Webapp-WEB-INF-lib에 ojdbc6.jar 추가)
    - 회원가입창 팝업 형태에서 회원가입 페이지로 변경

### 2023.09.20(수)_프로젝트 6일차
    - 로그인, 로그아웃 기능 추가
    - 커밋, 머지 했음
    - home.jsp(로그인 후 유저가 ), loginError.jsp 만듬

### 2023.09.21(목)_프로젝트 7일차
    - 로고이미지 수정: aside안에 넣어서 항상 같이 움직이도록
    - DB 업데이트: Album 테이블에 album_cover 업데이트
    - 회원정보 수정기능 완성
      modinfoAction에 <% request.setCharacterEncoding("UTF-8"); %> 꼭 추가 : 회원정보 보호를 위해 POST로 넘길 때 적절한 인코딩 방식 지정
    - view에서 albumView로 연결

### 2023.09.22(금)_프로젝트 8일차
    -코드 개선
![image](https://github.com/danbab/SeSac_mini_PRJ/assets/75743050/c7471b9c-0894-406f-970b-50d7076a9e4e)

![image](https://github.com/danbab/SeSac_mini_PRJ/assets/75743050/520df80c-bc5f-4582-842e-9affbc2dc01c)

    <수정전>

![image](https://github.com/danbab/SeSac_mini_PRJ/assets/75743050/ef815ee7-20ed-41bf-8f17-d7d96a216eb2)

![image](https://github.com/danbab/SeSac_mini_PRJ/assets/75743050/8328c96b-ce26-4c39-940f-8a008ba9d5ea)

    <수정후>

    로고와 사이드 크기를 맞추기 위해 위와 같이 코딩했었으나 
    로고이미지를 바꾸게 될 경우 유연하게 대처할 수가 없었음
    대신 클래스를 지정하고 이미지가 바뀔때마다 css에서 이미지 해상도에 맞게 바꿔주면 편하게 수정이 되도록 개선
   
    - AlbumDAO, SongDAO, UserCommentDAO 추가 및 CRUD 구현
    - DTO 클래스들 toString(), equals() 추가
    - 앨범정보 뷰 페이지, 앨범정보 밑 수록곡 표시 기능 추가
    - 관리자 페이지 추가

### 2023.09.25(월)_프로젝트 9일차
    - 관리자페이지 구현 : 전체회원리스트 & 블랙리스트 보기 , 블랙리스트 추가 & 블랙리스트 해제
    - 긴급 : 드롭다운 연결하기, 정보수정 요청 페이지

### 2023.09.26(화)_프로젝트 10일차
    - 정보수정 요청 페이지 연결 완료
    - 드롭다운 링크 연결 완료
    - 드롭다운 개선필요 (특정 연도에 마우스를 올려도 모든 드롭다운이 활성화되어버림)

### 2023.10.04(수)_프로젝트 11일차
    - 앨범정보 수정
      관리자로 하여금 수정사항을 확인할 수 있게 하고 싶다 -> 원본과 수정본을 다 볼 수 있어야함 -> 포기, 바로 수정되게 노선 변경 후 완성
    - userCommentDAO : insert 쿼리문 수정
    - 댓글 작성기능 구현 
      앨범정보와 마찬가지로 작성 후 바로 페이지 리로드

### 2023.10.05(목)_프로젝트 12일차
    - 댓글 삭제 기능 완성

### 2023.10.06(금)_프로젝트 13일차    
    - 댓글 수정 기능 완성
    - 앨범 정보 중 곡 수를 수정한 뒤, 앨범 정보를 다시 들어가면 로드 오류가 난 것 수정
      -> 곡 수를 수정하고 곡 정보를 출력할 때 <song = songService.selectSong(albumId, i + 1);> 여기서 song이 null인데 정보를 출력하려고 하니 오류가 발생
         null이 아닐때만 출력하도록 체크