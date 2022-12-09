## 코딩 컨벤션

---

### 1. **Naming Convention**

- **폴더 이름, 변수명 - lowerCamelCase**
    1. mainPage (0)
    2. MainPage (x)
    3. main_page (x)
- **파일 이름**
    - 컴포넌트 파일 이름 - **PascalCase**
        1. ButtonComponent (0)
        2. buttonComponent, buttoncomponent(x)
        3. button_component (x)
    - 컴포넌트 아닌 파일 이름 - **lowerCamelCase**
        1. mentorPages (0)
        2. MentorPages, mentor_pages (x)

### 2. 개발툴 세팅


    

### 3. Git 규칙

- **branch로 작업하기**
    - 브랜치 생성 : git checkout -b 브랜치이름
    - 브랜치 이름 : #이슈번호-작업내용
    - push 전 상위 브랜치 pull 받아 충돌 해결하기
    - 작업내용 올리기 : git push origin 브랜치이름
    - branch 구성      
        - main - hotfix - develop - feature
        - main : 실제 사용자가 사용하는 홈페이지로 배포
        - hotifx : 급한 수정사항이 생긴 경우 main에서 branch 생성 후 main과 develop에 수정사항 push
        - develop : 테스트 서버로 배포
        - feature : 새로운 기능 작업 후 develop으로 push
        - release는 필요시 생성

- **PR**
    - PR올리기 전 branch 확인
    - issue 카드 링크해서 작성
    - 코드리뷰 받은 뒤 본인이 merge