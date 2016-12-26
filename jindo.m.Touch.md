# Hammerjs 거버넌스
상세한 가이드는 [Hammerjs 공식 홈페이지](http://hammerjs.github.io/)를 참조하세요.
이 페이지에서는 초기 개발 방식에 대해 설명하고, 해당 컴포넌트 개발시 추가적으로 고려할 사항에 대해 설명하는 페이지입니다.

## 개요
- 공식홈페이지 : http://hammerjs.github.io/
- github : https://github.com/hammerjs/hammer.js
- Demo : http://hammerjs.github.io/examples/
- 버전 : 2.0.4+
- 라이센스 : MIT

## 설치
공식 홈페이지에서 다운로드 링크와 bower를 제공하고 있다.
- download url : http://hammerjs.github.io/dist/hammer.min.js
- bower 설치
```
bower install hammer.js
```

## 특징
- 다양한 브라우저 커버리지 (http://hammerjs.github.io/browser-support/)
- 다양한 사용자 입력에 대한 처리가 가능 (Touch, Mouse, pointer)
- 다양한 사용자 입력 분석이 가능 (pinch, rotate, tap, pan, press, ...)
- 확장 가능한 구조 (사용자의 입력형태, 입력내용에 대한 분석을 확장할 수 있다)

## 구조
Hammerjs는 크게 3개의 객체로 구성되어 있습니다.
 - 사용자의 입력에 해당하는 OOOInput
    - PointerEventInput : pointer 이벤트를 처리하는 Input 모듈
    - TouchInput, SingleTouchInput : Touch 이벤트를 처리하는 Input 모듈
    - MouseInput : Mouse 이벤트를 처리하는 Input 모듈
    - TouchMouseInput : Touch와 Mouse 이벤트를 함께 처리하는 Input 모듈
 - 사용자의 입력을 분석하는 OOORecognizer
    - TapRecognizer : 사용자가 탭이나 클릭을 하였을 경우, 동작을 인식하는 모듈 (http://hammerjs.github.io/recognizer-tap/)
    - PanRecognizer : 사용자가 pointer (터치, 마우스, 펜.등)를 이용했을 경우, 동작을 인식하는 모듈 (http://hammerjs.github.io/recognizer-pan/)
    - SwipeRecognizer : 사용자가 플리킹과 같은 swipe 행위를 하였을 경우, 동작을 인식하는 모듈 (http://hammerjs.github.io/recognizer-swipe/)
    - RotateRecognizer : 사용자가 2개 이상의 pointer(터치, 등)을 이용하여 회전하였을 경우, 동작을 인식하는 모듈 (http://hammerjs.github.io/recognizer-rotate/)
    - PressRecognizer : 탭이나 클릭과 유사하나, 사용자가 이동없이 계속 누르고 있을 경우, 동작을 인식하는 모듈 (http://hammerjs.github.io/recognizer-press/)
 - 위의 OOOInput과 OOORecognizer를 관리하는 Manager
![hammer](https://cloud.githubusercontent.com/assets/1383952/21474034/3fd31d78-cb5d-11e6-8f0d-55662ed5c450.png)


## 개발하기
개발자는 `특정 엘리먼트(영역)`에서 발생하는 `사용자의 액션(Input)`을 어떻게 `분석(Recognizer)`할지 `Hammer.Manager`를 통해 지정한다. 분석 이벤트에 해당하는 핸들러를 등록하여 원하는 동작을 수행한다.

### 1. 인스턴스 생성
Hammer 객체를 이용하여 간단하게 인스턴스를 생성할 수도 있으며, 상세한 제어를 위해 Hammer.Manager를 이용하여 인스턴스를 생성할 수도 있습니다. 

Hammer객체를 이용하여 인스턴스를 생성하는 방법은 다음과 같습니다.
```js
var hammertime = new Hammer(myElement, myOptions);
```
> Hammer 객체를 이용하여 인스턴스를 생성할 경우, 기본적으로 tap, doubletap, press, 수평 pan, 수평 swipe, 멀티 터치 pinch와 rotate recognizer가 등록됩니다. 단, pinch와 rotate은 recognizer는 등록이 되지만 disable되어 있습니다.

Hammer.Manager 객체를 이용하여 인스턴스를 생성하는 방법은 다음과 같습니다.
```js
var mc = new Hammer.Manager(myElement, myOptions);
mc.add( new Hammer.Pan({ direction: Hammer.DIRECTION_ALL, threshold: 0 }) );
```

### 2. 이벤트 할당
등록된 Recognizer에는 각각의 이벤트가 존재합니다. 가령, 마우스나 터치, 펜에 대한 동작을 인지하기 위해서는 Pan Recognizer를 등록하고, pan에 해당하는 panstart, panmove, panend, panleft, panright, pandown, panup과 같은 이벤트를 등록해야 합니다. 참고로 pan 이벤트만 등록하면 위에서 언급한 모든 이벤트가 다 발생합니다.
```js
// panstart, panmove, panend, panleft, panright, pandown, panup 이벤트 핸들러 등록
hammer.on('pan', function(ev) {
    console.log(ev);
});
// panstart, panmove, panend 이벤트 핸들러 등록
hammer.on('panstart panmove panend', function(ev) {
    console.log(ev);
});
```

## JMC의 jindo.m.Touch와의 차이
JMC에서는 특정 엘리먼트를 대상으로 Touch 컴포넌트를 생성하고, 생성된 컴포넌트에 custom 이벤트를 할당하는 방식으로 개발합니다. Hammerjs 또한 이와 유사한 방식으로 개발하지만, 몇가지 면에서는 다른 점이 있습니다.

### 커스텀 이벤트
JMC에서는 touch 이벤트를 제어하기 위해, touchStart, touchMove, touchEnd와 같은 이벤트를 제공하였습니다. 하지만, Hammerjs에서는 브라우저가 지원하는 mouse, touch와 같은 네이티브 이벤트명을 사용하지 않습니다.
이러한 이벤트는 pan이라는 이름으로 통용되어 사용됩니다.
즉, 마우스, 터치, 펜과 같은 다양한 입력에 상관없이, Hammerjs는 사용자의 액션을 정확하게 분석할 수 있습니다.

만약, touch액션에 대해 처리하기 위해서는 pan recorgnizer와 "hammer.input" secret 이벤트를 이용하여야 합니다.
- touchstart, mousedown => hammer.input (이벤트의 isFirst속성이 true일 경우에)
- touchmove, mousemove => panstart(move가 시작하는 첫 번째 이벤트), panmove
- touchend, mouseup => panend

다음은 hammerjs를 이용하여 Touch와 같은 기능을 구현한 예입니다.
```js
var hammer = new Hammer.Manager(el, {
	recognizers : [
		[
			Hammer.Pan, {
				threshold: 0,
				// ...
			}
		]
	]
}).on("hammer.input", function(e) {
	if(e.isFirst) {
		// touchstart, mousedown, ...
	}
}).on("panstart panmove", function(e) {
	// touchmove, mousemove, ...
}).on("panend", function(e) {
	// touchend, mouseup, ...
});
```

### 방향성의 제어
JMC의 jindo.m.Touch에서도 사용자 액션에 대한 방향성 제어가 일부분 가능하였지만, Hammerjs에서는 방향성 제어를 완벽하게 지원합니다. pan, swipe recognizer에서는 direction이라는 옵션을 제공하여 사용자의 액션이 가로, 세로로 움직이더라도, 가로만 움직이도록, 또는 세로만 움직이도록 제어할 수가 있습니다.
아래 예제는 pan recognizer에서 왼쪽으로만 움직일수 있도록 방향성을 제한한 예입니다.
```js
var hammer = new Hammer.Manager(el, {
	recognizers : [
		[
			Hammer.Pan, {
				direction: Hammer.DIRECTION_LEFT
			}
		]
	]
});
```
실제 Hammerjs는 내부적으로 touch-action 에 대해, pan-x, pan-y와 같은 마크업 속성과 script를 통해 제어를 하고 있습니다.

> egjs에서는 Hammer객체의 방향 상수를 alias로 지원하고 있습니다.
즉, Hammer.DIRECTION_LEFT를 eg.DIRECTION_LEFT로 사용할 수 있습니다.
지원하는 상수는 다음과 같습니다.
```
Hammer.DIRECTION_NONE -> eg.DIRECTION_NONE
Hammer.DIRECTION_LEFT -> eg.DIRECTION_LEFT
Hammer.DIRECTION_RIGHT -> eg.DIRECTION_RIGHT
Hammer.DIRECTION_UP -> eg.DIRECTION_UP
Hammer.DIRECTION_DOWN -> eg.DIRECTION_DOWN
Hammer.DIRECTION_HORIZONTAL -> eg.DIRECTION_HORIZONTAL
Hammer.DIRECTION_VERTICAL -> eg.DIRECTION_VERTICAL
Hammer.DIRECTION_ALL -> eg.DIRECTION_ALL
```

### 대상 엘리먼트에 기본적으로 적용되는 CSS
JMC에서는 사용자의 액션에 대한 별다른 제약이 없습니다. 하지만, Hammerjs에서는 성능 및 기타 이슈로 인해, 대상엘리먼트에 다음과 같은 속성이 포함됩니다.
```
userSelect: 'none', 
touchSelect: 'none', 
touchCallout: 'none',
contentZooming: 'none',
userDrag: 'none',
tapHighlightColor: 'rgba(0,0,0,0)'
```
위 속성으로 인해 Hammerjs에서는 다음 기능의 제약을 받습니다.
- 텍스트를 선택할수 없다.
- 롱탭을 할수 없다.
- 드래그를 할수 없다.
- 엘리먼트를 선택시 하이라이트가 생기지 않는다

위 속성을 제거하기 위해서는 Hammer 생성시, 기본적으로 적용할 `cssProp` 옵션을 지정해 주시면 됩니다.
```
var hammer = new Hammer.Manager(el, {
	//...
	cssProp : {
		userSelect : "none"	// 텍스트를 선택할수 없도록만 설정. 그외는 가능
	}
});
```

### 간단한 left/right 방향성 인식에 대한 구현 Demo
 - JMC : http://jindo.nhncorp.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.Touch/3.%20horizontalScroll.html
 - Hammerjs : http://codepen.io/jtangelder/pen/lgELw

