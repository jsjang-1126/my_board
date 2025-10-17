# MY 게시판

간단 소개
- 프로젝트명: MY 게시판
- 스택: Django, PostgreSQL, Python 3.13
- 목표: 1달 내 MVP (인증, 게시글 CRUD, 사진 업로드, 관심 사이트/관심 내용, 건강메모)

로컬 개발(간단)
1. 레포 클론
   git clone <repo_url> my_board
   cd my_board

2. 가상환경 생성 및 활성화 (Windows/Cmder)
   python -m venv .venv
   .venv\Scripts\activate

3. 패키지 설치
   python -m pip install --upgrade pip
   pip install -r requirements.txt

4. 환경 변수 설정
   복사: .env.example → .env, 내용 수정

5. DB 마이그레이션 및 실행
   python manage.py makemigrations
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver

CI
- GitHub Actions: push/PR 시 빌드·테스트·artifact 업로드 수행

주의
- .env 파일은 절대 레포에 커밋하지 마세요.