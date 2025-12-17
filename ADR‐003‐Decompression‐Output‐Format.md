## **ADR-003 : ZIP 파일 압축 해제 처리 형식**

### Status

`승인됨`

### Context

서버에서 ZIP 파일을 압축 해제할 때, 클라이언트(또는 다음 처리 단계)에 어떤 형식의 데이터를 전달할지 결정해야 한다. yauzl 라이브러리를 사용하여 ZIP 파일을 처리한다.

### Decision

Entry 객체 구조로 메타데이터만 반환한다:

```jsx
interface ZipEntry {
  fileName: string;           // 파일 경로
  uncompressedSize: number;   // 압축 해제 후 크기
  compressedSize: number;     // 압축된 크기
  isDirectory: boolean;       // 디렉토리 여부
  // ... 기타 메타데이터
}

```

- Entry 객체는 메타데이터만 포함, 파일 내용(content)은 포함하지 않음
- ZIP 중앙 디렉토리(Central Directory)에서 추출한 엔트리 메타데이터 객체들의 배열로 반환

### Considered Options

- unzip한 결과물을 전부 반환 받는다.
- zip 폴더의 메타 데이터를 사용한다. (선택안)

### Consequence

- 초기 파싱 시 메모리 효율적 (전체 파일 내용을 메모리에 올리지 않음)
- 필요한 파일만 선택적으로 내용을 읽을 수 있음
- 파일 목록 표시가 빠름