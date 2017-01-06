# SelectBox

HTML Select 엘리먼트를 대체하여 디자인을 적용하는 컴포넌트입니다. 

다음 컴포넌트를 대체하기 위한 조사 대상입니다. 
JMC - [m.SelectBox](http://jindo.nhncorp.com/docs/jindo-mobile/archive/1.17.1/doc/internal/classes/jindo.m.Selectbox.html)

## 목적
오픈 소스 중 [m.SelectBox](http://jindo.nhncorp.com/docs/jindo-mobile/archive/1.17.1/doc/internal/classes/jindo.m.Selectbox.html) 대체안으로 적합한 것이 있는지 비교 검토하여 적합한 컴포넌트를 선정에 도움을 줍니다.

## 주요 오픈소스 후보

인지도 있는 오픈소스는 다음과 같습니다.

1. [select2](https://select2.github.io/)
2. [jquery.selectBoxIt.js](http://gregfranko.com/jquery.selectBoxIt.js/)
3. [jQuery UI](http://jqueryui.com/selectmenu/)

## 일반 사항 비교
2015년 9월 11일 기준

|  | select2 | jquery.selectBoxIt.js | jQuery UI |
|--------------|----------------------------|---------------------------------------|----------------------|
| IE Support | 8+ | 8+ | 8+ |
| Git Star | ```14,936``` | 732 | 9,079(컴포넌트전체) |
| License | MIT | MIT | MIT |
| Size | 132 kB / 63 kB / 15 kB | 109 kB / ```25 kB``` / 7 kB | 70 kB / 34 kB / 7 kB |
| Dependency | jQuery 1.7+ | jQuery 1.8+, jQuery UI Widget Factory | ```jQuery 1.6+``` |
| First | Mar 4, 2012 | Mar 18, 2012 | ```May 18, 2008``` |
| Last Updated | ```Aug 23, 2015``` | Jul 31, 2014 | Aug 21, 2015 |

## Jindo 요구 사항 기준 비교 검토
Jindo 의 요구 사항들은 다음과 같습니다.

  1. SelectBox Element 에 대한 디자인 적용 
  2. SelectBox Element 와 동일한 동작 (접근성)
  3. SelectBox Element 와의 값 동기화 (Native Select값 적용 여부)
  4. [SelectBox Element 에서 제공해주지 않는 기능 제공](http://jindo.nhncorp.com/docs/jindo-component/archive/1.14.0/doc/internal/classes/jindo.SelectBox.html)
    - 다시 선택할 수 없는 디폴트값 설정 (기본 옵션 미제공 시, 기본값 설정 후 disable 하는 형태로 가능할 것으로 판단)
    - 옵션으로 제공하지만 목록에 표기하지 않는 기능 (기본 옵션 미제공 시, 특정 값인 경우에는 목록에 표기하지 않도록 함)
    - 선택 시 Close 되지 않는 기능 (기본 옵션 미제공 시, 선택 후 다시 open 하는 방식으로 가능)
    - 목록에는 존재하지만 선택할 수 없는(Disable) 기능
    - Layer 위치 조절
    - 목록 내 아이템 디자인 커스터마이징
    - 커스텀 이벤트 제공
  5. PlaceHolder

### 컴포넌트 비교

|  | select2 | jquery.selectBoxIt.js | jQuery UI |
|------------------------------|---------|-----------------------|-----------|
| Web Accessibility | O | O | O |
| Native Sync | O | O | O |
| Default Value un-selectable | O | O | O |
| List Visible & Un-selectable | O | O | O |
| Layer Position | auto | auto | manual |
| Item Design | O | O | O |
| Custom Event | O | O | O |
| Placeholder | ```O``` | X | X |

 * Layer Positioning 항목 관련: Select2 , SelectBoxIt.js 는 **자동**으로 적절한 위치를 노출
 * widget 확장을 통해 구현 가능

## 키 이벤트에 따른 동작 비교(Key 이벤트 접근성 관련)

* 열린 상태에서의 Key(Enter, Arrow, Alphabet, Space) 동작은 동일하지만 닫힌 상태에서 Key 동작은 다름
* 접근성 측면에서 Enter/Space 에 의해 목록이 열리는 select2 방식이 가장 좋다는 평가

|  | selectBoxIt | select2 | jQuery UI |
|--------------------|----------------------|-----------------------|------------------|
| Enter Key(@closed) | ```Open List``` | No Action | No Action |
| Space Key(@closed) | ```Open List``` | No Action | Open List |
| Arrow Key(@closed) | No Action | Open List | Change Selection |

## 마크업개발자 의견
* 모두 일반적인 디자인 구현 시 문제 없음
* 모두 no-script 대응이 잘 되어 있고 ARIA 가 적용되어 접근성이 보장
  - 단, select2 가 접근성이 가장 좋고, ```selectBoxIt 은 키보드에 접근성이 떨어져 상황에 따라 문제가 될 소지가 있음```

## 기타 컴포넌트 별 특징

**select2**

  * 데이터 배열을 통한 초기화 
  * Ajax  에 의한 초기화 
  * ```다중 선택 옵션 제공``` 가능 *(Jindo 불가)*
  * Option Group 지정 가능 *(Jindo 불가)*

**jQuery.selectBoxIt.js**

  * 데이터 (String, Json, jQuery Deferred Object(Ajax), HTML…)배열을 통한 초기화
  * Option Group 지정 가능 *(Jindo 불가)*
  * 첫번째 옵션 숨김 기능
  * 선택된 옵션 숨김 기능
  * 다양한 Effect 적용

**jQuery UI**

  * Option Group 지정 가능 *(Jindo 불가)*
  * renderItem, renderMenu, resizeMenu 등의 UI 커스터마이징 가능 (widget 확장)

## 요약
  * **select2**: 
    - 장: 가장 많은 ```인지도(Git Star)```와 꾸준한 관리 (Updated Date, Issues), ```multiple 옵션```이 이용한 점이 다른 컴포넌트와 큰 차별화 요소이며 다양한 옵션을 제공한다. 
    - 단: 경쟁 컴포넌트 대비 큰 용량

  * **jQuery.selectBoxIt.js**: 
    - 장: select2 대비 ```더 많은 기능과 옵션, 그리고 Native 와 동일한 Key 핸들링```을 제공하는 부분이 강점이다. 
    - 단: 다만 다른 컴포넌트 대비 키보드 접근성이 떨어진다는 점, jQuery 1.8 이상, jquery ui Widget Factory 에 의존성을 갖고 있다는 점 그리고 2014년 이후로는 Update 가 잘 이루어지지 않은 아쉬움이 있다.

  * **Jquery UI**: 
    - 장: 유일하게 커스텀 layer positioning 이 가능하여 ```확장을 통해 Jindo 컴포넌트의 모든 요구 사항을 만족```한다. ```용량```이 타 컴포넌트 대비 작고, ```꾸준한 관리```가 되어진다는 점도 강점이다. 
    - 단: 다만 추가 기능적인 부분에서는 타 컴포넌트 대비 부족하고 UI 확장을 위해 jQuery widget 에 대한 이해가 필요하여 다소 번거롭다.

## 결론

 * **select2**: 컴포넌트 용량(min: 63 kB)을 감내할 수 있다면 최선의 선택
 * **jqueryui**: 이미 jquery ui 를 사용하고 있고, jquery widget 확장에 대한 번거로움이 이슈가 안된다면 용량을 줄일 수 있는 좋은 대안