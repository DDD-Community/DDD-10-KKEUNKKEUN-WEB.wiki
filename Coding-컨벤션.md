## 공통

### Naming Convention
- 폴더명 → `lowercase`
- 변수명, 함수명 → `cammelCase`
- 상수 → `SNAKE_CASE`
- 클래스명, 컴포넌트명 → `PascalCase`



### 경로
- Path alias는 `src` 폴더를 기준으로 1 depth 아래의 폴더에 지정한다.
- 절대 경로를 나타내는 문자는 `@`
- 상대 경로의 사용은 같은 폴더 안에 있는 파일끼리만 사용이 가능하다.

<br>
<br>

## TypeScript

- type alias , interface - PascalCase 를 따른다.

- 전역 타입은 type 폴더에서 사용 

- 컴포넌트별로 쓰이는 타입은 해당 컴포넌트에 바로 작성해서 사용

- props로 보내는 타입 이름은 `Props` Suffix 사용

- 그외 일반 타입들은 `Type` Suffix 사용
    
- 객체 타입은 `interface` , 나머지 타입은 `type alias`

<br>
<br>

### css 속성 선언 순서
