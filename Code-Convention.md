- 데일리 스크럼 : 14:00 PM ~ (임시)
- 코어 타임 : 14:00 ~ 17:00 PM (임시)
- 모르는게 있으면 바로 물어보기!👍
- 시간 약속 잘 지키기!🤙
- 디스코드 채팅은 새벽 2시 이전까지 마무리하기! (임시)
- 브랜치 생성, PR : 이름별 브랜치 만들어서 dev 브랜치에 PR→merge까지 진행
- PR은 최대한 나누어서 진행하기 : 모든 작업을 다 끝내고 PR을 작성하지 않고, 가급적 레이아웃을 마치고 PR 올리고, 그 후에 브랜치를 다시 만들어서 기능 작업하고 PR 올리는 방식으로.
- 커밋 부연 설명 적어주기
    
    ```bash
    예시)
    [RFT] productSlice 함수 추가
    
    상품들을 페이지네이션하기위해 반응형에 따라 목록을 나누는 함수 추가
    ```
    

    

## 코드 컨벤션

- branch 컨벤션 : dash(-) 사용
    
    `기능-이름 이니셜`
    
    ex) main-page-KDY
    
- commit 컨벤션
    - `ADD`: When you add new functional codes (기능 추가)
    - `FIX`: When you fix some errors (오류 수정)
    - `DEL`: When you remove functional codes (기능 코드 제거)
    - `RFT`: When you refactor codes (코드 리팩토링)
    - `CHO`: When you do chore such as moving some files (파일 옮기거나, 이미지 교체하거나 잡일)
    - `DOC`: When you write docs (문서 작성 ex. readme)
    - `SET`: 세팅
    
    ```jsx
    ex)
    git commit -m "[ADD] 로그인 페이지"
    git commit -m "[DEL] 로그인 페이지"
    git commit -m "[DOC] [README.md](http://readme.md/)"
    ```
    
- 코딩 컨벤션
    - Variable name(변수명): `caMel`
    - Function, Class name(함수,클래스명): `PasCal`
- 스타일 라이브러리
    - CSS in JS : styled-component , emotion , sass, scss
    - vanilla css
- 폴더 및 디렉토리 구조
    - /src 안에 코드 작성
- ESLint + Prettier
    - prettier 예시 (수업자료 X)
    
    ```jsx
    
    module.exports = {
      singleQuote: true, // 문자열은 따옴표로 formatting
      semi: false, // 코드 마지막에 세미콜른이 없게 formatting
      tabWidth: 2, // 들여쓰기 너비는 2칸
      trailingComma: 'all', // 객체나 배열 키:값 뒤에 항상 콤마를 붙히도록 formatting
      printWidth: 100, // 코드 한줄이 maximum 80칸
      arrowParens: 'avoid', // 화살표 함수가 하나의 매개변수를 받을 때 괄호를 생략하게 formatting
    }
    ```
    
    - .eslintrc 예시
    
    ```json
    
    
    {
      "extends": ["react-app", "eslint:recommended"],
      "rules": {
        "no-var": "error", // var 금지
        "no-multiple-empty-lines": "error", // 여러 줄 공백 금지
        "no-console": ["warn", { "allow": ["warn", "error", "info"] }], // console.log() warning으로 표시
        "eqeqeq": "error", // 일치 연산자 사용 필수
        "dot-notation": "error", // 가능하다면 dot notation 사용
        "no-unused-vars": "error" // 사용하지 않는 변수 금지
      }
    }
    ```
