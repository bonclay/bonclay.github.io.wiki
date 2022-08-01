## React
### 특징
1. Just the UI
2. Virtual DOM
   - 성능 향상을 위해 실제 렌더링된 UI를 내부적으로 JavaScript 객체로 따로 관리
   - DOM 노드를 생성하거나 기존 DOM 노드에 접근하는 것이 JavaScript 객체로 표현된 트리 노드를 생성하거나 접근하는 거에 비해 느리기 때문
   - 브라우저에 의존적이지 않음
   - 테스트하기 쉬움. 순수 Javascript로 구현
   - 대신 메모리 사용량이 늘어난다는 단점.
3. Data Flow
   - 단방향.
   - 코드 양을 줄일 순 없지만, 데이터 flow를 이해하기 쉬운 장점
   - 하위 컴포넌트 변화를 이벤트로 감지
### 단점?
- 다른 프레임워크와의 조합. full framework가 아님.

## Angular JS
- MV *Framework, Single Page Application
1. 데이터 중심적
2. 테스트 주도적
3. 선언적 HTML
### 특징
1. Two way data-binding
   - Model과 View가 연결되어 한쪽의 데이터가 변경되면 다른 한쪽도 업데이트.
2. Dependency injection
   - 컴포넌트간의 사용 및 의존성 관리가 용이
3. Directives
   - Html Compiler에 의해 해석된 특정한 행위의 기능을 가진 DOM 앨리멘트.  
   - 커스텀 태그 지원
### 단점?
- DOM 세세한 조작 불가

## Backbone JS
- Angular JS 보다 가볍다. Javascript 라이브러리에 의존하기 때문
- 경량 애플리케이션에 적합
