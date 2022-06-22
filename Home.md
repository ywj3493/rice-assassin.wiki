# 오늘의 밥도둑

1. 음식 데이터 정의
    1. theme: 점심메뉴 , 저녁메뉴, 직접 해먹기 등등
        1. largeCategory: 한식, 중식, 간편식, 기타 등등
            1. mediumCategory: 쌈밥, 비빕밥, 등등
                1. smallCategory: 연어초밥, 광어초밥 등등
    
    ```jsx
    class Theme {
    	key: string,
    	name: string,
    }
    
    class LargeCategory {
    	theme: string,
    	key: string,
    	name: string,
    }
    
    class MediumCategory {
    	largeCategory: string,
    	key: string,
    	name: string,
    }
    
    class SmallCategory {
    	mediumCategory: string,
    	key: string,
    	name: string,
    }
    ```
    

1. 초기 프로젝트 구성
    1. typescript
    2. tailwind
    3. 나머지는 하다가 추가
    
2. 디렉터리 구조 및 사상
    1. src
        1. lib
            1. react에 의존성이 없는 공통 로직
            2. 함수형으로 짜기
            3. unit test를 깐깐하게  ex) list 에서 랜덤 추출
        2. class
            1. react에 의존성이 없는 class
        3. hook
            1. 함수형으로 가공해주는 작업을 함
        4. component
            1. 공통 컴포넌트
        5. application
            1. 서비스랑 밀접한 컴포넌트
    
    export 규칙: 파일명이랑 같은 함수만 export default 나머진 export
    
    hook return 규칙: 기본 리액트 형태로 갑시다 그리고 주석 달기
    

1. api 정의
    1. theme 리스트 get 함수
        1. getThemeList() : Theme[]
    2. theme 을 통해 largeCategory 리스트 get 함수
        1. getLargeCategoryList(themeKey: string) : LargeCategory[]
    3. largeCategory 을 통해 mediumCategory 리스트 get 함수
        1. getMediumCategory(largeCategoryKey: string) : MediumCategory[]
    4. largeCategory 을 통해 mediumCategory random get 함수
        1. getRandomMediumCategory(largeCategoryKey: string) : MediumCategory[]
    5. 현재 카테고리를 상태로 가지고있고, 하위 카테고리를 조회 선택하게 해주는 hook
        1. useCascadingCategory()
        2. return [currentLevel, currentKey, getChildren(), chooseChildren(), chooseRandom()]
        3. currentLevel: 현재 레벨 (’theme’, … ) : string
        4. currentCategory: 현재 선택된 카테고리: object
        5. getChildren(): 현재 카테고리 하위에 있는 카테고리 리스트 : () =>object[]
        6. chooseChild(childKey): 하위 카테고리 key를 인자로 받아 해당 카테고리를 현재 카테고리로 설정: (childKey) ⇒ void 
        7. chooseRandom(): 하위 카테고리 중 랜덤으로 하나 선택: () ⇒ void
        
2. 배포
    1. github-pages 에다가
        1. push-dir 

1. 커밋 메시지
    
    ```bash
    feat: implement getThemeList()
    새로운 기능의 추가
    
    fix: getThemeList() key error
    이슈에 따른 버그 수정.
    
    docs: 
    주석 편집이나 readme 편집 등.
    
    build: 
    배포 및 빌드 설정 관련. 번들 최적화 등
    
    test: 
    테스트 코드 및 테스트 케이스의 작성, 테스트 설정 등

    refactor: 
    기존 코드의 수정이나 잡다한 수정사항. 다른 모듈에 영향을 미치지 않는 수정사항.
    ```
    
2. 주석
    1. lib, class, hook 폴더 내에서 export 하는 애들은 주석 꼭 달기 한글로