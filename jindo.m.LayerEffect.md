JMC의 LayerEffect 컴포넌트가 존재합니다.
이는 Layer 를 pop, expend, slide 등의 형태로 동작할 수 있도록 제공하고 있습니다.
단순 함수 호출을 통해 쉽고 간단하게 제공하고 있지만 jQuery 에서는 [animate](http://api.jquery.com/animate/) 라는 함수를 제공하고 있어 이를 이용해 사용자가 구미에 맞게 적용할 수 있습니다.

JMC 의 LayerEffect 를 jQuery 의 animate 함수를 이용해 대체하는 방법에 대해 소개합니다.

## JMC / jQuery

JMC 의 LayerEffect 사용 방법과 jQuery 의 사용방법을 확인하고 에제를 통해 쉽게 이해하도록 합니다.

### 1) 공통

LayerEffect 에서는 동작 전/ 동작 후 이벤트가 발생될 수 있도록 제공됩니다.
즉, beforeEffect, afterEffect 의 Custom Event 를 제공하고 있습니다.
JMC 에서의 사용 가이드는 다음과 같습니다.

```js
var oLayerEffect = new jindo.m.LayerEffect('layer');
oLayerEffect.attach({
	'beforeEffect' : function(oCustomEvt){
		// todo : act before
	},
	'afterEffect' : function(oCustomEvt){
		// todo : act after
	}
});
```

하지만 jQuery 에서는 커스텀 이벤트가 아닌 코드 flow 형태로 직접 개발을 해야 합니다.
즉, jQuery 의 animate 를 이용한다면 다음과 같은 코드가 작성될 수 있습니다.

```js
// todo : act before
$("#layer1").animate({},Duration, function(){
	// todo : act after
});
```

### 2) fadeIn

- ** JMC **
```js
oLayerEffect.fade(
	$("layer1"),
	"in",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/01.%20fadeIn.html

- ** jQuery **
```js
// todo : act before
$("#layer1").fadeIn(1000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/xGbdZw

### 3) fadeOut

- ** JMC **
```js
oLayerEffect.fade(
	$("layer1"),
	"out",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/02.%20fadeOut.html

- ** jQuery **
```js
// todo : act before
$("#layer1").fadeOut(1000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/QbwvNJ

### 4) contractLeft

- ** JMC **
```js
oLayerEffect.contract(
	$("layer1"),
	"left",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/03.%20contractLeft.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	width:"0"
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/qdEmqa

### 5) contractRight
- ** JMC **
```js
oLayerEffect.contract(
	$("layer1"),
	"right",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/04.%20contractRight.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	width:"0",
	marginLeft:"100%"
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/LVEyxb

### 6) contractUp
- ** JMC **
```js
oLayerEffect.contract(
	$("layer1"),
	"up",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/05.%20contractUp.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	height:"0"
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/EjamWV

### 7) contractDown

- ** JMC **
```js
oLayerEffect.contract(
	$("layer1"),
	"down",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/06.%20contractDown.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	height:"0",
	marginTop : $("#layer1").height()
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/bdNWRm


### 8) expandLeft

- ** JMC **
```js
oLayerEffect.expand(
	$("layer1"),
	"left",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/07.%20expandLeft.html

- ** jQuery **
```js
// todo : act before
var widthSize = $("#layer1").width();
$("#layer1").animate({
	width : widthSize,
	marginLeft : 0
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/rVxdjB



### 9) expandRight

- ** JMC **
```js
oLayerEffect.expand(
	$("layer1"),
	"right",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/08.%20expandRight.html

- ** jQuery **
```js
// todo : act before
var widthSize = $("#layer1").width();
$("#layer1").animate({
	width : widthSize
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/yNeKVr



### 10) expandUp

- ** JMC **
```js
oLayerEffect.expand(
	$("layer1"),
	"up",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/09.%20expandUp.html

- ** jQuery **
```js
// todo : act before
var heightSize = $("#layer1").height();
$("#layer1").animate({
	height : heightSize,
	marginTop : 0
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/aOdYLN


### 11) expandDown

- ** JMC **
```js
oLayerEffect.expand(
	$("layer1"),
	"down",
	{nDuration : 1000}
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/10.%20expandDown.html

- ** jQuery **
```js
// todo : act before
var heightSize = $("#layer1").height();
$("#layer1").animate({
	height : heightSize
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/RPrMLj


### 12) slideLeft

- ** JMC **
```js
oLayerEffect.slide( 
	$("layer1"),
	"left",
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/13.%20slideLeft.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	left:"50px"
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/WvbjEL


### 13) slideRight

- ** JMC **
```js
oLayerEffect.slide({
	$("layer1"),
	"left",
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/14.%20slideRight.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	left: ($("#demo").width() - 100)
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/VLYboX

### 14) slideUp

- ** JMC **
```js
oLayerEffect.slide(
	$("layer1"),
	"up",
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/14.%20slideRight.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	top : 27
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/WvbyrK



### 15) slideDown

- ** JMC **
```js
oLayerEffect.slide(
	$("layer1"),
	"down",
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/16.%20slideDown.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({
	top : 100
}, 2000, function(){
	// todo : act after
});
```
@see : http://codepen.io/egjs/pen/qdEKZZ


### 16) flipLeft

- ** JMC **
```js
oLayerEffect.flip(
	$("#layer1"),
	'left',
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/17.%20flipLeft.html

- ** jQuery **
```js
// todo : act before
indent += 180;
$("#layer1").animate({  textIndent: indent },{
	step : function(now, fx){
		$("#layer1").css("webkitTransform" , "rotateY(-"+ now + "deg)");
	},
	duration : 1000,
	complete : function(){
		// todo : act after
	}
});
```
@see : http://codepen.io/egjs/pen/vOEwJZ


### 17) flipRight

- ** JMC **
```js
oLayerEffect.flip(
	$("#layer1"),
	'right',
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/17.%20flipLeft.html

- ** jQuery **
```js
// todo : act before
indent += 180;
$("#layer1").animate({  textIndent: indent },{
	step : function(now, fx){
		$("#layer1").css("webkitTransform" , "rotateY("+ now + "deg)");
	},
	duration : 1000,
	complete : function(){
		// todo : act after
	}
});
```
@see : http://codepen.io/egjs/pen/OVPKBp


### 18) flipDown

- ** JMC **
```js
oLayerEffect.flip(
	$("#layer1"),
	'down',
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/19.%20flipDown.html

- ** jQuery **
```js
// todo : act before
indent += 180;
$("#layer1").animate({  textIndent: indent },{
	step : function(now, fx){
		$("#layer1").css("webkitTransform" , "rotateX(-"+ now + "deg)");
	},
	duration : 1000,
	complete : function(){
		// todo : act after
	}
});
```
@see : http://codepen.io/egjs/pen/qdEezE


### 19) flipUp

- ** JMC **
```js
oLayerEffect.flip(
	$("#layer1"),
	'up',
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/20.%20flipUp.html

- ** jQuery **
```js
// todo : act before
indent += 180;
$("#layer1").animate({  textIndent: indent },{
	step : function(now, fx){
		$("#layer1").css("webkitTransform" , "rotateX("+ now + "deg)");
	},
	duration : 1000,
	complete : function(){
		// todo : act after
	}
});
```
@see : http://codepen.io/egjs/pen/PqqYbO



### 20) popIn

- ** JMC **
```js
oLayerEffect.pop(
	$("#layer1"),
	'in',
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/11.%20popIn.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({  textIndent: 1 },{
	step : function(now, fx){
		$("#layer1").css({
			"webkitTransform" : "scaleX("+ now + ") scaleY("+ now + ")",
			"opacity" : now
		});
	},
	duration : 1000,
	complete : function(){
		// todo : act after
	}
});
```
@see : http://codepen.io/egjs/pen/vOLRrp


### 21) popOut

- ** JMC **
```js
oLayerEffect.pop(
	$("#layer1"),
	'out',
	{ nDuration : 1000 }
);
```
@see : http://jindo.dev.naver.com/docs/jindo-mobile/archive/1.17.1/demo/jindo.m.LayerEffect/12.%20popOut.html

- ** jQuery **
```js
// todo : act before
$("#layer1").animate({  textIndent: 0 },{
	step : function(now, fx){
		$("#layer1").css({
			"webkitTransform" : "scaleX("+ now + ") scaleY("+ now + ")",
			"opacity" : now
		});
	},
	duration : 1000,
	complete : function(){
		// todo : act after
	}
});
```
@see : http://codepen.io/egjs/pen/LVGdBy

## 주의사항
layer 를 left/top 이 아닌 translate 로 이동했을때 안드로이드 2.x 버전에서는 흔히 얘기하는 offset bug 가 존재합니다.
자세한 사항은 [블로그](http://jindo.dev.naver.com/blog/2013/11/44) 게시글을 통해 확인 가능하며 대응이 필요합니다.
