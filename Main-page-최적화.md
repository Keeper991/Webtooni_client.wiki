## slick instance 드래그 시, 다른 instance가 re-rendering 되는 문제
slider 구현을 위해 `react-slick`를 사용했습니다.  
다른 slider package에 비해 가볍고 단순한 특징으로 선택했지만, 드래그할 때마다 item에 추가된 onclick 이벤트가 발생한다는 문제가 있었습니다.  
이를 해결하기 위해 `react-slick`에서 제공하는 beforeChange, afterChange와 드래그 여부를 나타낸 `dragging state`를 활용했습니다.  

Main 페이지에는 둘 이상의 slick instance가 많이 존재하는데, 드래그 행위는 여러 instance에 동시다발적으로 발생하지 않으므로  
하나의 dragging state를 공용으로 사용하는 형태로 구현했었습니다.

하지만 이 방식의 문제점은, **한 slick instance를 드래그하면 모든 instance에서 불필요한 re-rendering이 발생**한다는 점이었습니다.  
이를 해결하기 위해, beforeChange, afterChange callback 함수들과 dragging state를 묶어 Slider component라는 이름으로 wrapping했습니다.  
이로 인해 한 slick instance의 변화로 인해 다른 instance가 영향받는 문제를 해결했습니다.

## slider 드래그 시, item들이 re-rendering 되는 문제
다른 slick instance가 불필요한 re-rendering되는 문제는 해결했지만, 드래그할 때마다 slick의 children인 item들이 re-rendering 되는 문제가 있었습니다.  
~~이를 해결하기위해 Slick component를 React.memo HOC로 감싸줬고, 그 결과 slick의 item들이 더이상 드래그에 따라 re-rendering되지 않았습니다.~~  
해당 문제의 원인은 Slider component 내부에 있는 `handleOnItemClick` 핸들러와 dragging state였습니다.
```js
...
const [dragging, setDragging] = React.useState(false);
...
const handleOnItemClick = React.useCallback((e) => {
    if (dragging) e.stopPropagation();
  }, [dragging]);
...
```
해당 핸들러는 현재 드래그 중인지에 따라, item의 onClick 이벤트의 동작여부를 통제하는 함수입니다.  
dragging이 변할 때마다 핸들러가 재정의되는 것을 막기 위해 `useCallback` hook을 사용했고, lexical한 특성으로 인해 dragging의 변화에 따라 함수가 재정의 되어야하므로 dependencies에 추가했었습니다.  
하지만 이럴 경우 `useCallback`의 사용의미가 없는 거나 마찬가지고, dragging이라는 값에 따라 화면을 다시 그려야하는 상황이 아니므로 해당값을 `useRef`으로 변경해줌으로서 해결했습니다.
```js
...
const dragging = React.useRef(false);
...
const handleOnItemClick = (e) => {
    if (dragging.current) e.stopPropagation();
};
...
```
이로 인해, Slick component에 추가했던 React.memo도 제거함으로서 memoizing으로 인한 resource 소모도 없애고 re-rendering도 줄일 수 있었습니다.