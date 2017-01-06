# Radio/CheckBox (JC/JMC)

## 목적
오픈 소스 중 [jindo.m.RadioButton](http://jindo.nhncorp.com/docs/jindo-mobile/archive/1.17.1/doc/internal/classes/jindo.m.RadioButton.html) 과 [jindo.m.CheckBox](http://jindo.nhncorp.com/docs/jindo-mobile/archive/1.17.1/doc/internal/classes/jindo.m.CheckBox.html) 대체안으로 적합한 것이 있는지 비교 검토하여 적합한 컴포넌트를 선정에 도움을 준다.

## 후보
  * [jQuery UI Radio/Check](http://jqueryui.com/button/)
  * [iCheck](http://fronteed.com/iCheck/)

### 기타 (후보에서는 제외) ###
* [jQuery Mobile](http://demos.jquerymobile.com/1.4.3/checkboxradio-checkbox/)은 UI 의존성 이슈로 제외
* [prettyCheckable](http://arthurgouveia.com/prettyCheckable/) 은 iCheck 와 기능적으로 유사하지만 차별성이 없어 제외

## 일반 사항 비교
| Feature\Compoent | jQuery UI | iCheck |
|--------------|-------------------|-------------------------------|
| IE Support | 8+(?) | ```6+``` |
| Git Star | 9001 (All) | ```5125``` |
| License | MIT | MIT |
| Size(Full/Min/CSS) | 34kB / 18kB / 21kB | ```13.8 kB / 4.8 kB / 1.5 kB``` |
| Dependency | jQuery 1.6+ | jQuery or Zepto |
| First | May 18, 2008 | Feb 24, 2013 |
| Last Updated | May 21, 2015 | Mar 1, 2015 |

## Jindo 요구 사항

### jindo.m.CheckBox

* 디자인 적용
* 여러개 체크박스 동시에 초기화
	- 초기 옵션 지정가능
* 비활성화

### jindo.m.RadioButton

* 특정 아이템 혹은 전체 활성/비활성화
* 특정 아이템 선택 기능

## 비교

비교 대상 컴포넌트간의 성격이 다름

### [jQuery UI Radio/Check](http://jqueryui.com/button/#radio) ###

**특징**

  * 체크박스, Radio 에 대한 상황(hover, activity)에 따른 ```스타일링에만 포커스```를 둔 컴포넌트
  * 기능적인 부분은 input type 에 의한 기본 동작 방식을 따름
  * 버튼 상태를 체크하기 위한 컴포넌트 별도의 이벤트 핸들러를 제공하지는 않음

**검토 의견**

  * 해당 컴포넌트에서 제공하는 기능 자체가 CSS 에 의한 스타일링 그 이상의 의미는 갖지 못한다고 판단된다. 
  * 굳이 해당 컴포넌트를 도입함으로인해 불필요한 CSS 의존성이 생긴다는 것이 오히려 부적절한 것 같다.

### [iCheck](http://fronteed.com/iCheck/) ###
**특징**
* UI 커스터마이징 측면 용이 
* 커스텀 이벤트 핸들링 용이
* 작은 용량(1kB)
* 브라우저 지원(IE6+)
* 자체적으로 CSS3 과 비교하며 커버리지나 다양한 환경에서의 일관화된 동작 보장함을 강조

**검토의견**
* ```모든 측면에서 흠을 잡기 힘들 정도의 괜찮은 컴포넌트```

## 결론
* 대부분의 상황에서 컴포넌트까지 필요한 요구가 크지 않을 것이고, 실제로도 사용 사례가 없다. 
* 그래도 만약 Mobile 과 IE7 이하등의 환경에서 일관된 UX 를 위해 컴포넌트를 선정해야 한다면 ```iCheck``` 가 기능, UI 커스터마이징, 커버리지 등의 모든 측면에서 가장 적합한 컴포넌트이다.
