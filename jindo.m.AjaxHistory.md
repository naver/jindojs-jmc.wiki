# History.js

## 다운로드 
[링크](https://github.com/browserstate/history.js#exposed-api)

## 추천 사유
1. pushstate과 hashchange을 같이 사용하는 라이브러리는 많지만, 옵션을 지정하는 라이브러리는 없음
	- History.options.html4Mode을 지정하면 무조건 hashchange사용가능.
	- 만약에, 모바일 링크를 데스크탑에서 오동작해도 상관없다면 추천 라이브러리는 많음.
2. history관련한 라이브러리는 거의 stable한 상태라 변경사항이 없지만 그 중에서 가장 최신임.
	- 물론, 수정할건 많지만 해결이 안되는 상태로 멈춰있음.
	- 2013년 12월
3. jQuery 확장 기능이 있어 쉽게 사용가능
	- jQuery 이외에도 다양한 플러그인 존재

## 지원 기능 [참고](https://github.com/browserstate/history.js#exposed-api)
- History.pushState(data,title,url) 
	: 상태를 변경할 때 사용한다.
- History.replaceState(data,title,url) 
	: pushState는 url도 변경하고 history에 남지만 replaceState는 치환함.
- History.getState() 
	: pushState,replaceState에 등록한 data을 반환한다.


## 지원 범위
History.js의 경우 pushState와 hashChange 두 이벤트를 사용하는데 HTML5라고 되어 있는 브라우져는 pushState을 사용하고 HTML4라고 되어 있는 브라우저는 hashChange을 사용함.

### HTML5 Browsers
- Firefox 4+
- Chrome 8+
- Opera 11.5+
- Safari 5.0+
- Safari iOS 4.3+

### HTML4 Browsers
- IE 6, 7, 8, 9, (10)
- Firefox 3
- Opera 10, 11.0
- Safari 4
- Safari iOS 4.2, 4.1, 4.0, 3.2

## 유의 사항
내부적으로 자동으로 pushState와 hashChange을 사용하고 있기 때문에 그냥 사용하면 모바일 웹(HTML5) 링크가 데스크탑(HTML4 지원)에서 동작안하게 됩니다.
예를 들어, 안드로이드 최신 기기에서 라인으로 링크를 공유하는 경우 데스크탑에서 라인의 링크를 눌러 IE9으로 열면 보이지 않음.
그렇기 때문에 이런 이슈를 해결하기 위해서는 무조건 HashChange방법을 사용해야 합니다.
```js
// History.js 바로 "위"에 아래 코드 삽입 
<script>
	var History = {
		"options" : {
			"html4Mode" : true
		}
	};		
</script>
<script src="history.js"></script>
```
이런 이슈를 무사해도 상관없다면 해당 옵션을 추가하지 않아도 됩니다.

## 예제
```
<script>
	var History = {
		"options" : {
			"html4Mode" : true
		}
	};//강제로 html4기능 사용
</script>
<script src="history.js"></script>
<script>
History.init(); // 초기화
				
$(window).on("statechange",function(){ // pushState등 호출시.
	var State = History.getState(); // event.state 대신에 이렇게 사용. State.data안에 pushState한 값이 있음.
	History.log('statechange:', State.data, State.title, State.url);
});
</script>


<script>
History.pushState({state:1,rand:Math.random()}, "State 1", "?state=1");
// http://localhost/~mixed/guide/history.js/demo/#?state=1&_suid=143556460523907651989334262908
</script>
```

