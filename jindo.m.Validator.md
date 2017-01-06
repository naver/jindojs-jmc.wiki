# Validator (JMC)

## 목적
오픈 소스 중 [jindo.m.TextInput](http://jindo.nhncorp.com/docs/jindo-mobile/archive/1.17.1/doc/internal/classes/jindo.m.TextInput.html) / [jindo.m.Validation](http://jindo.nhncorp.com/docs/jindo-mobile/archive/1.17.1/doc/internal/classes/jindo.m.Validation.html) 대체안으로 적합한 것이 있는지 비교 검토하여 적합한 컴포넌트를 선정에 도움을 준다.
(*TextInput 과 Validation 이 독립적으로 사용되는 케이스가 없으므로 하나로 엮어서 다루도록 한다.*)

## 후보

 * [jQuery Validation Plugin](https://github.com/jzaefferer/jquery-validation)
 * [jQuery-Validation-Engine](https://github.com/posabsolute/jQuery-Validation-Engine)
 * [validate.js](https://github.com/rickharrison/validate.js)

### 기타 (후보 제외)

#### [jQuery-Form-Validator](https://github.com/victorjonsson/jQuery-Form-Validator)
 * 키 입력에 의한 실시간 체크
 * 필요한 validation 기능만 동적 로딩
 * js 로딩 시 특정 Form 을 지정하는 것이 아닌 자동으로 연결된 Form 을 찾는 형태

#### [formvalidation](https://github.com/formvalidation/formvalidation)
 * 상용 라이센스
 * 특정 UI Framework 들(Bootstrap, Foudation, Pure...)을 고려하여 개발 됨. CSS 클래스 의존적
 * 높은 jQuery 버전(1.9.1+) 의존성 


## 일반 사항 비교 

| \ | jq Validation Plugin | jq Validation Engine | validate.js |
|--------------|----------------------|----------------------|----------------|
| IE Support | 6+(?) | 6+ | 6+ |
| Git Star | ```5526``` | 428 | 1501 |
| Licenses | MIT | MIT or GPL v2 | MIT |
| Size | 43 kB / 21 kB | 59 kB / 33 kB | ```20 kB / 7.6 kB``` |
| Dependency | jQuery 1.7+ | jQuery | No dependency |
| First | Jul 26, 2009 | Nov 7, 2010 | Oct 16, 2011 |
| Last Updated | Sep 6, 2015 | Sep 6, 2015 | Jul 26, 2015 |


## Jindo 요구 사항 기준 비교

* 기본 지원 항목email, number, required, tel, url 
* 커스터마이징 (**custom**)
* 특이사항: ```<form>``` 에 의존적이지는 않은 형태의 인터페이스

| \ | jq Validation Plugin | jq Validation Engine | validate.js |
|--------------|----------------------|----------------------|----------------|
| currency | X | X | X |
| date | O | O | X |
| email | O | O | O |
| number | O | O | O |
| required | O | O | O |
| tel | !korean | !korean  | X |
| url | O | O | O |
| custom | O | O | O |

## Validate 시점 비교

| jindo.m.TextInput | jQuery Validation Plugin | jQuery Validation Engine | validate.js |
|-------|-------------------------------|--------------------------|-------------|
| Blur | Submit, Key Input, Focus/Blur | Sumbit, Blur(Changeable) | submit |

## 컴포넌트 별 특이 사항

* ```모든 컴포넌트가 <form> 태그에 의존적인 특성```
* Currency, Tel 은 기본 제공하지 않지만 그외에 다양한 validation 옵션을 기본으로 제공
	* dateISO, min, max, maxlength, creditCard, equalTo…

**jQuery Validation Plugin**

  * submit 버튼 외에 key input / focus 에 따른 validation 체크 가능
  * Founder 가 jQuery Team 일원 (jQuery UI 개발, QUnit Maintainer)
  * Github 이슈 대응 활발
		○ 47 Open/ 994 Closed / Last 3 Days Ago closed

**jQuery Validation Engine**

  * validator 지정을 위한 독특한 문법(class 에 옵션 지정)
```<input class="validate[required]" type="text" id="paypal" name="paypal"/>```
  * 참고(일반적인 방식):  ```<input required type="text" id="paypal" name="paypal"/>```
  * submit 외에 옵션으로 validate 시점 지정 가능 (validationEventTrigger, 기본값: blur)
  * 기본 제공되는 Validation 옵션이 가장 많음
  * GitHub 활동 죽어 있음
		○ 2014년 2월 이후 이슈 대응이 전혀 이루어지고 있지 않음. 
		○ 178 Open / 453 Closed
		○ 개발자가 https://github.com/posabsolute/html5-validation-engine 에서 작업을 한다고 하지만, 해당 컴포넌트가 별 진전이 없는 상황

**validate.js**
  * validation 체크는 submit 에 의한 일괄 체크만 가능

## 요약

  * **jQuery Validation Plugin** : 
    - 장: 이벤트 핸들링, 메시지 등의 옵션화가 잘 되어 있어 세부적인 컨트롤이 가능

  * **jQuery Validation Engine** : 
    - 장: 기능상으로는 jQuery Validation Plugin 과 함께 강력
    - 단: 최근에는 거의 활동이 없는 프로젝트이며 용량도 가장 큼

  * **validate.js** : 
    - 장: 가장 적은 용량
    - 단: Validation 시점 결정 못하는 결정적인 단점 때문에 Jindo 를 대체하기 어려움. 세부  옵션(메시지 정의, 메시지 핸들링, ajax 기능, 이벤트 핸들링)도 위 컴포넌트 대비 부족

## 결론 

조사 대상은 모두 ```<form>``` 에 의존적. 그러나 기존 JMC 의 Validator 가 Form 을 대상으로 사용되었다는 점에서 이슈는 안될 것이라고 판단

jQuery Validation Plugin 를 다음과 같은 측면에서 다른 컴포넌트 대비 우수하여 추천

  * 역사(오래되고 관리가 잘됨)
  * 인지도, 평판
  * 확장성
  * 입력 이벤트, blur 이벤트에 의한 실시간 체크
  * HTML 속성 지정 방식이 특이하지 않음.
  * 적당한 크기