# Magnific Popup
상세한 가이드는 [Magnific Popup 공식 홈페이지](http://dimsemenov.com/plugins/magnific-popup/)를 참조하세요.
이 페이지에서는 Magnific Popup의 기본 사용방법을 소개한 후에, **모달팝업**이라는 요구사항에 맞춰 구현하는 방법을 가이드하고, 개발 시 추가적으로 고려할 사항에 대해 설명합니다.

## 개요
- 다양한기기에서의 퍼포먼스와 사용성에 초점을 맞춘 반응형 lightbox & dialog jQuery플러그인
- 공식홈페이지 with DEMO : http://dimsemenov.com/plugins/magnific-popup/
- github : https://github.com/dimsemenov/Magnific-Popup
- Documentation and getting started guide: http://dimsemenov.com/plugins/magnific-popup/documentation.html
- 버전 : 1.0.0 (2015-01-03)
- 라이센스 : MIT
- 의존성 : jQuery

## 설치
github 저장소에서 빌드방법과 bower, npm 설치법을 제공하고 있습니다.
- github repository url : https://github.com/dimsemenov/Magnific-Popup/
- bower 설치
```
bower install magnific-popup
```
- npm 설치
```
npm install magnific-popup
```
- 선택 빌드 도구 사용
홈페이지에서 Build tool 메뉴를 사용하여 사용하는 기능만을 가진 버전을 다운받을 수 있습니다.
http://dimsemenov.com/plugins/magnific-popup/#mfp-build-tool
![선택 빌드도구](https://i.imgur.com/HVaqCU0.png)

## 특징
- 온라인 빌드도구를 통해 필요한 기능만 선택적으로 넣어 용량을 줄일 수 있음
- PC와 모바일에 따라 다른 옵션을 지정할 수 있는 인터페이스 제공
- CSS로 팝업의 크기를 상대값 지정하여 자동 리사이징가능 
- DOM 엘리먼트 재활용으로 효율적인 메모리관리
- 고밀도(레티나) 디스플레이 지원

## 브라우저 지원
데스크탑 : Chrome, Safari, FF, Opera, IE8+, IE7는 부분지원
모바일: Android 2.3+ 기본브라우저, iOS5+ 사파리, Blackberry 10+, WP7+, mobile Opera, Android 크롬

## 개발 시작하기
### 1. 파일포함하기
```html
<!-- Magnific Popup core CSS file -->
<link rel="stylesheet" href="magnific-popup/magnific-popup.css">

<!-- jQuery 1.7.2+ -->
<script src="//ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js"></script>

<!-- Magnific Popup core JS file -->
<script src="magnific-popup/jquery.magnific-popup.js"></script>
```
### 2. 팝업 초기화하기
팝업 초기화는 document ready 이후에 수행되어야합니다. 예를들면 다음과 같습니다.
```javascript
$(document).ready(function() {
  $('.image-link').magnificPopup({type:'image'});
});
```
팝업 인스턴스를 초기화 하는 방법에는 세가지가 있습니다.
#### 1. HTML 엘리먼트를 이용하기
대상 DOM 엘리먼트의 attribute 를 참고해서 컨텐츠로 이용합니다.
```html
<a class="test-popup-link" href="path-to-image.jpg">Open popup</a>
```
```javascript
$('.test-popup-link').magnificPopup({ 
  type: 'image'
	// 기타 옵션
});
```
#### 2. 하나의 부모를 가진 엘리먼트 그룹
첫번째 방법과 같지만, 하나의 부모에게 자식 엘리먼트의 attribute를 이용한 팝업을 열도록 delegation 하는 방법입니다.
```html
<div class="parent-container">
  <a href="path-to-image-1.jpg">Open popup 1</a>
  <a href="path-to-image-2.jpg">Open popup 2</a>
  <a href="path-to-image-3.jpg">Open popup 3</a>
</div>```
```javascript
$('.parent-container').magnificPopup({
  delegate: 'a', // 자식 아이템 선택자, 해당하는 엘리먼트를 클릭하면 팝업이 열립니다.
  type: 'image'
  	// 기타 옵션
});
```
#### 3. items 옵션 이용하기
`items` 옵션은 팝업의 콘텐츠를 정의하고 Magnific Popup이 대상 DOM 엘리먼트의 attribute 정보는 모두 무시하게 합니다.
`items` 의 값은 하나의 객체이거나, 객체의 배열일 수 있습니다.
```javascript
// 하나의 콘텐츠 예제
$('#some-button').magnificPopup({
    items: {
      src: 'path-to-image-1.jpg'
    },
    type: 'image' // this is default type
});

// 복수의 콘텐츠 예제
$('#some-button').magnificPopup({
    items: [
      {
        src: 'path-to-image-1.jpg'
      },
      {
        src: 'http://vimeo.com/123123',
        type: 'iframe' // 기본 타입을 오버라이딩 합니다.
      },
      {
        src: $('<div>Dynamically created element</div>'), // 동적으로 만들어진 엘리먼트를 사용할 수 있습니다.
        type: 'inline'
      },
      {
        src: '<div>HTML string</div>',
        type: 'inline'
      },
      {
        src: '#my-popup', // 팝업콘텐츠로 사용할 inline element 를 css 선택자로 지정할 수 있습니다.
        type: 'inline'
      }
    ],
    gallery: {
      enabled: true
    },
    type: 'image' // 기본타입 입니다.
});
```
### 3. 콘텐츠 타입들
디폴트로 Magnific Popup 은 네 종류의 콘텐트를 가집니다: `imgae`, `iframe`, `inline`, `ajax` 입니다. 
상세한 내용은 http://dimsemenov.com/plugins/magnific-popup/documentation.html#content-types 를 참고바랍니다.

## 모달팝업 만들기

![내부스크롤이 가능한 모달팝업](https://i.imgur.com/lQqoVbd.jpeg)

### 요구사항
- **팝업창의 크기가 미리정해진 값으로 고정되어있다.**
- **팝업창의 컨텐츠를 `inline` 이나 `ajax` 로 사용할 수 있다.**
- **컨텐츠의 크기가 팝업창의 크기를 넘으면 스크롤이 된다.**
- **Ajax로 컨텐츠 로딩 시 loading indicator를 표시해 줄 수 있다.**
- 팝업창에 header 가 존재하며 팝업을 닫을 수 있는 버튼이 있다.
- 팝업창 컨텐츠 내의 버튼으로 팝업 닫기를 수행할 수 있다. 

inner scroll 을 구현하기위해 iScroll5 를 이용,
css loading indicator 를 구현하기위해 spinjs 를 사용한 예제입니다.

### 인라인 HTML 을 이용한 팝업 만들기

#### 모달을 달아줄 링크(버튼) 마크업
```html 
<a href="#inlineHtml" class="open-popup-link"><button>From HTML Element</button></a>
```

모달 팝업의 내용 마크업
```html 
<!-- inline popup contents -->
<div id="inlineHtml" class="mfp-hide">
	<div class="popup-header">
		<!-- 닫기 이벤트를 바인딩 하기위해 커스텀 클래스를 붙여줌 -->
		<h2 class="mfp-custom-close">닫기</h2>
	</div>
	<!-- iScroll --> 
	<div class="popup-content-viewport my-popup">
		<div class="scroller">
			<p> 많은 사랑 감사하다능! </p>
			<h2 class="mfp-custom-close">확인</h2>
		</div>
	</div>
</div>	
```

#### 팝업 인스턴스 생성 스크립트
```javascript
$('.open-popup-link').magnificPopup({
	type:'inline',
	modal: true,
	fixedBgPos: false,
	callbacks: {
		open: openHandler
	}
});

// 팝업 오픈 핸들러
function openHandler() {
	/* 커스텀 Close 이벤트 바인딩 */
	$('.mfp-content .mfp-custom-close').on({
		'click': function(){
			$.magnificPopup.close();
		}
	});

	// 스크롤 모듈 초기화
	new IScroll('.popup-content-viewport',{
		scrollbars: true,
		fadeScrollbars: true,
		shrinkScrollbars: 'scale',
		click: true
	});
}
```
위는 inline HTML 을 이용한 예제이고 
* HTML 문자열로 불러오기
* 스크립트에서 바로열기
* Ajax로 팝업 컨텐츠 불러오기

의 모든예제를 *[codepen](http://codepen.io/ajaxpf/pen/obXReR)* 에서 확인하실 수 있습니다.

## 이슈
* codepen으로 모바일에서 테스트 시 팝업이 화면중앙이 아니라 페이지 중앙에 위치하는 이슈가 있는데, 이는 codepen 예제가 iframe 으로 출력되어서 발생하는 현상으로 실제환경에서는 제대로 동작합니다.
* Magnific Popup 은 컨텐츠로 넣어주는 최상위 엘리먼트들을 묶어서 vertical center 로 레이아웃 시켜줍니다. 좌우 중앙배치는 알아서해야합니다. 
* 모바일에서는 팝업이 열렸을 시에 배경이 스크롤되어 팝업이 화면을 벗어날 수 있습니다. 팝업이 열렸을 때 임시적으로 `$(window).scroll(function() { return false; });` 를 하거나, `body` 스타일의 `overflow`프로퍼티를 `hidden` 으로 설정하여 해결할 수 있습니다.