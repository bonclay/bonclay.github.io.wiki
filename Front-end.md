# Framework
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

# Single Page Application
## 장점
- 새로운 페이지를 호출하는 것이 아니라 변화되는 부분만 갱신
- 트래픽 감소, 속도, 반응성 향상
- 모듈화, 컴포넌트별 개발이 용이.
## 단점
- 초기 구동속도는 느림.
- 로직이 노출 될 위험.
- 검색엔진 최적화가 어렵다.
## Architecture
![](https://miro.medium.com/max/1400/1*UDNTLsNbqVYI284ea3VjDA.png)

# Javascript GC
## 생존주기
- 필요할 때 할당
- 할당된 메모리 사용
- 더이상 필요하지 않을때 해제
## GC
- 더이상 필요하지 않은. 비결정적 문제
### 참조 (Reference)
- 가비지 컬렉션 핵심 개념
- A = B A는 B에 참조된다.
### Reference-Counting GC
- 가장 소박한 알고리즘
- 어떤 다른 오브젝트도 참조하지 않는 오브젝트는 해제
- 한계 : 순환 참조
  - 서로 참조하는 경우
``` javascript
var div;
window.onload = function() {
  div = document.getElementById('myDivElement');
  div.circularReference = div;
  div.lotsOfData = new Array(10000).join('*');
};
```
### Mark and Sweep 알고리즘
- 닿을 수 없는 오브젝트
- roots 라는 오브젝트의 집합을 가지고 있습니다.
- roots로 부터 시작하여 roots가 참조하는 오브젝트들, roots가 참조하는 오브젝트가 참조하는 오브젝트들... 을 닿을 수 있는 오브젝트라고 표시
- 한계 : 수동 메모리 해제
  - 어떤 메모리를 언제 해제할지에 대해 수동으로 결정하는 것이 편리할 때가 있습니다. 그리고 수동으로 객체의 메모리를 해제하려면, 객체 메모리에 도달할 수 없도록 명시하는 기능이 있어야 합니다.

# BOM & DOM
## BOM
- Browser Object Model
- window 객체를 통해 접근한다.
- location, document, navigator, history, screen
## DOM
- Document Object Model
- 웹페이지를 제어할 수 있게 해주는 문서 객체모델
- 최상위 인터페이스로 Node가 있으며 document 객체를 통하여 접근이 가능하다.

# 캡쳐링 & 버블링
## 버블링
- 한 요소에 이벤트가 발생하면, 이 요소에 할당된 핸들러가 동작하고, 이어서 부모 요소의 핸들러가 동작합니다. 가장 최상단의 조상 요소를 만날 때까지 이 과정이 반복되면서 요소 각각에 할당된 핸들러가 동작합니다.
``` html
<div onclick="alert('div에 할당한 핸들러!')">
  <em><code>EM</code>을 클릭했는데도 <code>DIV</code>에 할당한 핸들러가 동작합니다.</em>
</div>
```
- focus 이벤트와 같이 버블링 되지 않는 이벤트도 있습니다. 몇몇 이벤트를 제외하곤 대부분의 이벤트는 버블링 됩니다.
### 버블링 중단
- 이벤트 객체의 메서드인 event.stopPropagation()를 사용
``` html
<body onclick="alert(`버블링은 여기까지 도달하지 못합니다.`)">
  <button onclick="event.stopPropagation()">클릭해 주세요.</button>
</body>
```
## 캡쳐링
![](https://raw.githubusercontent.com/javascript-tutorial/ko.javascript.info/4fec75e68c49d85f981be62f2c401220750b7eaa/2-ui/2-events/02-bubbling-and-capturing/eventflow.svg)
- ```<td>```를 클릭하면 이벤트가 최상위 조상에서 시작해 아래로 전파되고(캡처링 단계), 이벤트가 타깃 요소에 도착해 실행된 후(타깃 단계), 다시 위로 전파됩니다(버블링 단계).
- ```on<event>``` 프로퍼티나 HTML 속성, addEventListener(event, handler)를 이용해 할당된 핸들러는 캡처링에 대해 전혀 알 수 없습니다. 이 핸들러들은 두 번째 혹은 세 번째 단계의 이벤트 흐름(타깃 단계와 버블링 단계)에서만 동작합니다.
- 캡처링 단계에서 이벤트를 잡아내려면 addEventListener의 capture 옵션을 true로 설정해야 합니다.
``` html
elem.addEventListener(..., {capture: true})
// 아니면, 아래 같이 {capture: true} 대신, true를 써줘도 됩니다.
elem.addEventListener(..., true)
```