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