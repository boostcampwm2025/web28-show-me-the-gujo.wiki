## **ADR-004 : AI 입력 데이터 포함 대상**

### Status

`승인됨`

### Context

프레임워크 판별 등의 목적으로 ZIP 파일에서 어떤 파일들을 어디까지 가져올지 범위를 정해야 한다.

### Decision

포함 대상:

- 중앙 디렉토리 기반 전체 파일 목록
- 프레임워크 판별용 핵심 코드 파일 (몇 개만 선별)
- 문서 파일 (README)

제외 패턴:

```jsx
.git/
node_modules/
dist/
build/
```

### Considered Options

- 의존성 분석 도구를 통해 얻은 의존성 분석 결과를 추가한다.
- 플랫한 파일 경로 목록을 공통 상위 디렉토리로 그룹화하여 계층 구조로 표시한다.
    
    **기존 텍스트**
    
    ```jsx
    src/app
    src/web
    src/components
    lib/utils
    lib/hooks
    ```
    
    **그룹화 결과**
    
    ```jsx
    src
      - app
      - web
      - components
    lib
      - utils
      - hooks
    ```
    
- AI에게 파일 목록 전송 시 Key 이름을 축약하여 제공한다.
    
    **예시**
    
    ```jsx
    {
      p: "src/app/page.tsx",  // path
      n: "page.tsx",          // name
      t: "f",                 // type: 'f'(file) | 'd'(directory)
      d: 2,                   // depth
      s: 1024,                // size (파일만)
      e: "tsx",               // extension (파일만)
      pid: "src/app"          // parentId
    }
    ```
    
- 중앙 디렉토리 기반 전체 파일 목록/ 프레임워크 판별용 핵심 코드 파일 (몇 개만 선별)/ 문서 파일 (README )을 제공한다. (선택안)

### Consequence

- 불필요한 대용량 디렉토리 제외로 처리 속도 향상
- 프레임워크 판별에 필요한 최소한의 파일만 실제 내용 추출
- 빌드 산출물과 의존성 폴더 제외로 정확도 향상