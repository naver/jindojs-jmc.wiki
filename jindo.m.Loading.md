# spin.js
상세한 가이드는 [spin.js 공식 홈페이지](http://fgnass.github.io/spin.js/)를 참조하세요.
이 페이지에서는 초기 개발 방식에 대해 설명하고, 해당 컴포넌트 개발시 추가적으로 고려할 사항에 대해 설명하는 페이지입니다.

## 개요
- 공식홈페이지 : http://fgnass.github.io/spin.js/
- github : https://github.com/fgnass/spin.js/
- 버전 : 2.0.1 (24.04.2014)
- 라이센스 : MIT

## 특징
- 이미지나 외부 CSS를 사용하지 않음
- 의존성 없음 (jQuery 플러그인은 제공)
- 모양새를 커스텀할 옵션이 많음
- 해상도 독립적임 (벡터그래픽 이므로)
- `IE6를 포함한 모든 주요브라우저에서 작동`
- 옵션 대신 커스텀 프리셋 제공

## 설치
공식 홈페이지에서 다운로드 링크와 bower를 제공하고 있습니다.
- download url : https://github.com/fgnass/spin.js/archive/master.zip
- bower 설치
```
bower install spin.js
```

## jQuery Plugin
spin.js는 jQuery에 의존성이 없지만, jQuery 플러그인을 제공합니다. [링크](http://fgnass.github.io/spin.js/jquery.spin.js)

## 사용하기
### Spinner 생성
Spinner 객체 인스턴스를 생성하고 spin() 메서드를 이용해서 target 엘리먼트의 자식으로 
가로 세로 중앙 위치에 회전하는 Spinner를 생성합니다.
```javascript
var target = document.getElementById('foo');
var spinner = new Spinner({
	// 옵션들...
}).spin(target);
``` 
### Spinner 숨기기
stop() 메서드로 회전을 중지시키고 화면에서 제거시킵니다. spin() 메서드를 다시 호출하여 Spinner 인스턴스를 재사용할 수 있습니다.
```javascript
spinner.stop();
``` 
### jQuery 에서 사용하기 
jquery.spin.js 파일을 함께 임포트 하면 jQuery에서 사용할 수 있습니다. 
```javascript
$('#el').spin(); // #el 문자색과 동일한 색을 가진 기본 Spinner 생성
$('#el').spin({ ... }); // 옵션을 통한 Spinner 생성

$('#el').spin(false); // 회전을 중지하고 Spinner 제거 
```

## JMC의 jindo.m.Loading 과 비교
### 사용방법
옵션을 넘겨 인스턴스를 생성하고나서, 보여주는 메서드와 없애는 메서드를 이용하는 사용법은 동일합니다.
하지만 jindo.m.Loading 는 인스턴스 생성 시 기준엘리먼트를 전달하는 반면
spin.js 는 spin() 메서드, 즉 spinner를 보여주는 메서드에서 기준 엘리먼트를 전달하는 점이 다릅니다.
```javascript
// jindo.m.Loading 의 인스턴스 생성과 활성화
var oSpinner = new jindo.m.Loading(elTarget, {
	// ...
});
oSpinner.show();

// spin.js의 인스턴스 생성과 활성화
var oSpinner = new Spinner({
	// ...
});
oSpinner.spin(elTarget);
```
### 마크업 구성요소
jindo.m.Loading 는 로딩이미지와 로딩텍스트로 구성되어있지만 spin.js 에서는 로딩 이미지 부분만 존재하기 때문에
로딩 텍스트를 표시하고 싶을 경우 개발자가 별도로 구현을 해야합니다.
![jindo.m.Loading 의 마크업 구성](https://camo.githubusercontent.com/9d3a8634c12ef656a072a63dfe9620cf0ab4b203/68747470733a2f2f692e696d6775722e636f6d2f6b4555514b53362e706e67)
![spin.js 의 구성](https://camo.githubusercontent.com/dd40f89b615896a9f541872e68ee94093416f802/68747470733a2f2f692e696d6775722e636f6d2f3939626e776f422e706e67)
### 이벤트
spin.js 는 jindo.m.Loading과는 달리 커스텀 이벤트를 제공하지 않습니다.