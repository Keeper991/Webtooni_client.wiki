## throttle 적용
기존 코드는 scroll handler 함수에 useCallback 같은 memoizing hook을 사용하지 않았기 때문에, throttle이 제대로 동작하지 않았다.  
따라서 의도한대로 throttle을 동작시키기 위해 useCallback hook을 추가했다.  

## 변수 정리
기존 코드에서의 변수 선언부와 scroll handler를 보면 아래와 같았다.
```js
const [pageY, setPageY] = React.useState(0);    // 이전 pageYOffset.
const { pageYOffset } = window;  // 현재 pageYOffset
...
// 스크롤에 따른 헤어 숨김/표시 처리
const handleScroll = () => {
  const { pageYOffset } = window;  // 최상단인지, 숨겨야하는지 등 판단하기 위한 현재 pageYOffset.
  ...
```
pageYOffset을 다루는 변수가 3개가 존재하고, 그 중 동일한 변수가 2개가 있었다.  
변수 역할이 handler 안밖으로 구분되어있지만 혼란스러울 수 있기 때문에 정리를 진행했다.

scroll handler에선 기존과 동일하게, 현재 pageYOffset을 통해서 header의 상태를 변경하고,  
외부에선 변경된 상태를 이용해 스타일을 적용하도록 역할을 확실히 구분했다.

```js
const pageY = React.useRef(0);
const [hide, setHide] = React.useState(false);
const [isTop, setIsTop] = React.useState(false);
const [isUnderThumbnail, setIsUnderThumbnail] = React.useState(false);
const [isUnderTalk, setIsUnderTalk] = React.useState(false);

const handleScroll = () => {
  const { pageYOffset } = window;
  ...
  if (pageYOffset <= 20) setIsTop(true);
  else setIsTop(false);

  if (pageYOffset >= 250) setIsUnderThumbnail(true);
  else if (pageYOffset < 250) setIsUnderThumbnail(false);

  if (isTalk && pageYOffset >= 5) setIsUnderTalk(true);
  else if (isTalk && pageYOffset < 5) setIsUnderTalk(false);
  ...
```
