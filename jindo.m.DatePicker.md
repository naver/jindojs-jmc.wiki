# Calendar / Datepicker

## 목적

jindo.m.Calendar / jindo.m.Datepicker 는 조사 대상 컴포넌트 중 가장 많이 사용하는 컴포넌트로 오픈 소스 중 JMC 대체안으로 적합한 것이 있는지 비교 검토하여 적합한 컴포넌트를 선정에 도움을 준다.

## 후보
1. [jQuery UI datepicker](http://jqueryui.com/datepicker/)
2. [pickadate](https://github.com/amsul/pickadate.js)
3. [rome](https://github.com/bevacqua/rome)
4. [Kalendae](https://github.com/ChiperSoft/Kalendae)
5. [Datetimepicker](https://github.com/xdan/datetimepicker/)

## 일반 사항 비교
|  | jQuery UI | pickadate | rome | Kalendae | datetimepicker |
|--------------|----------------------|-----------------------|---------------------------|--------------------------|-------------------------|
| IE Support | 8+ | 8+ | ```7+``` | 8+ | 8+ |
| Git Star | 9001(All) | ```5471``` | 2012 | 1736 | 1143 |
| License | MIT | MIT | MIT | MIT | MIT |
| Size (Full/Min/CSS) | 86 kb / 40 kB / 4 Kb | 84kB / - kB / 2.75 kB | 438.1 kB / 70 kB / 1.1 kB | ```34 kB / 17.4 kB / 6.9 kB``` | 80 kB / - kB / 6.681 kB |
| Dependency | jQuery 1.6+ | jQuery 1.7+ | moment | No dependency | jQuery |
| First | May 18, 2008 | Nov 11, 2012 | Jul 13, 2014 | Jan 29, 2012 | Nov 3, 2013 |
| Last Updated | May 21, 2015 | April 19, 2015 | Jul 19, 2015 | Jun 7, 2015 | Jun 28, 2015 |

## Jindo 컴포넌트 요구사항 기준 비교 검토

  1. 표기 포맷 지정 옵션(**Date Formatting**)
    - 
```js
{
  sTitleFormat : "yyyy-mm", //설정될 title의 형식
  sYearTitleFormat : "yyyy", //설정될 연 title의 형식
  sMonthTitleFormat : "m", //설정될 월 title의 형식
  aMonthTitle : ["JAN", "FEB", "MAR", "APR", "MAY", "JUN", "JUL", "AUG", "SEP", "OCT", "NOV", "DEC"], //월의 이름을 설정 "title" 세팅시 적용
}
```

  2. 년 단위 이동 (**Move by Year**)
    - ![jc_calendar](https://cloud.githubusercontent.com/assets/3255471/21709000/b7c6fa9a-d420-11e6-8177-dfb3438c3fc2.png)
  3. 한 화면에 여러 개의 달력 표기 (**Multi Instance**)
  4. 특정 날짜에 대한 표기 커스터마이징 (**Customization of a specific day view**)
    - Jindo Calendar 의 draw 이벤트
    - ```음력 표기``` 기능 구현을 위해 필요
  5. CSS Class Naming (by Prefix 변경) (**CSS Naming**)
  6. (Datepicker 의 경우) Input 엘리먼트 기준 달력 위치 지정 기능 (**Positioning**)
    - ![calendar_layerposition](https://cloud.githubusercontent.com/assets/3255471/21709001/b7c74798-d420-11e6-91f0-837d5fea2ac2.png)
  7. (Datepicker 의 경우) Input 엘리먼트 외 Datepicker 를 보이게 할 엘리먼트 지정옵션 (**Triggering by button**)
  8. (JMC) Fade In/Out (**Layer Effect**)
  9. (JMC) Close Button


### 컴포넌트 비교

|  | jQuery UI | pickadate | rome | Kalendae | datetimepicker |
|--------------------------------------|-----------|-----------|------|----------|----------------|
| Date Formatting | O | △ | O | O | △ |
| Move by Year | O | O | X | O | O |
| Multi Instance | O | X | O | O | O |
| Customization of a specific day view | △ | X | X | △ | X |
| CSS Naming | X | O | O | X | △ |
| Positioning | X | X | X | X | X |
| Triggering by button (Inline) | O | X | O | O | O |
| Fade In/Out (Layer Effect) | O | X | X | X | X |
| Close Button | O | O | X | O | X |

### 관련 내용 (UI 커스터마이징에 대한 제약)
  * 특정 날짜에 대한 커스터마이징 제약 (**Customization of a specific day view**)
    - **jQueryUI**, **Kalendae**: 제한적인(CSS) 커스터마이징
    - 이외 다른 라이브러리는 아예 날짜별 동적 커스터마이징 인터페이스를 제공하지 않음
  * 타이틀 영역의 Month - Year 순서 변경 불가
    - **pickadate**, **datetimepicker**
    - 단, pickadate 는 날짜 조정인터페이스를 Select Box 형태로 변경 시 Year - Month 순으로 변경됨
  * 달력이 업데이트 된 후의 이벤트 핸들러 부재
    - 이슈: 달력이 그려진 후 임의로 마크업을 변경이 불가해진다.
    - **jQuery UI**, **Kalendae**
    - 미검토: pickadate, datetimepicker

## Jindo 컴포넌트 미지원 기능 기준 비교 검토
### 컴포넌트 비교

|  | jQuery UI | pickadate | rome | Kalendae | datetimepicker |
|--------------------------------------|-----------|-----------|------|----------|----------------|
| Multi Month | O | X | O | O | X |
| Select Restriction (Range or Select) | O | O | O | O | O |
| Time Select | X | X | O | X | O |
| Multi Select | X | X | X | O | X |

**비고**
* **Multi Month**: 한 달력 내에 한 번에 여러 개의 달을 표기하는 기능(multi instance 와는 다름)
* **Select Restriction**: 특정일/ 날짜 범위를 선택할 수 없게 하는 기능
* **Time Select**: 시간 선택 기능
* **Multi Select**: 한 달력 내에 날짜를 여러개 혹은 범위로 선택하는 기능

## 마크업개발팀 검토의견
Jindo 대체안 관점에서 가장 적합하다고 판단된 jquery ui, rome, Kalendae 를 대상으로 마크업 개발팀(NTS) 에 디자인 커스터마이즈 적합성과 접근성 관련 검토 관련 자문을 구하고 다음과 같은 의견을 받을 수 있었다.

> 세가지 컴포넌트의 디자인 적용은 가능하지만, 
> Kalendae의 경우는 마크업 구조가 table이 아닌 span 태그로 나열되어 있습니다.  
>
>달력은 헤더에 요일을 나타내고, 일자가 데이터가 되는 형식의 데이터 테이블(table)입니다.  
>
> 달력을 table 구조로 구현하면 디자인 적용이 용이하여 작업 일정이 단축되고 선언할 스타일이 줄어들게 됩니다.  
> 또한 접근성을 높일 수 있는 장점도 있습니다. 
>
> Kalendae를 제외한 jQuery UI, rome의 디자인 적용은 특별한 이슈 없습니다.   

### 컴포넌트 별 특이 사항
**pickadate**

  * Mobile Friendly (반응형웹)
  * Date picker 용도로만 적합 (인라인 적용 어려움)

**Kalendae**

  * 날짜별 CSS 클래스 지정 옵션 제공 (공휴일 표기, 특정일 표기 가능)
  * 마크업 팀 검토의견 결과 span 방식으로 구성되어 Table  방식으로 구현된 jQuery UI, Rome 에 비해 UI 커스터 마이징이 좀더 어려움

**rome**

  * 년(year) 단위의 달력 변경 인터페이스 부재 (http://github.com/bevacqua/rome/issues/7)

## 요약

모두 jindo Calendar 의 draw 와 같은 특정일 커스터마이징 제약으로 ```음력 표기 기능이 제한적```이다.

  * **jQuery UI datepicker**: 
    - 장: 후보군 중 jindo Calendar/Datepicker 기능에 가장 부합. 특정 날짜에 대한 CSS 커스터마이징 가능
    - 단: 특정 날짜에 대한 UI 커스터마이징이 제한적이고, 달력이 그려진 후의 이벤트 발생되지 않아 후처리 작업이 어려움
  * **rome**: 
    - 장: 시간 선택이 가능한 달력인터페이스를 제공
    - 단: 큰 용량, 특정 날짜에 대한 커스텀 이벤트 핸들링이 아예 불가
  * **Kalendae**: 
    - 장: 유일하게 한 달력에서 날짜에 대한 Multi Selection 기능을 제공, 특정 날짜에 대한 CSS 커스터 마이징이 가능
    - 단: 특정 날짜에 대한 UI 커스터마이징이 제한적이고, 달력이 그려진 후의 이벤트 발생되지 않아 후처리 작업이 어려움
  * **pickadate** :
    - 장: 모바일 친화적 인터페이스
    - 단: 인라인 적용 불가, UI 변경에 대한 자유도가 떨어짐, 특정 날짜에 대한 커스텀 이벤트 핸들링이 아예 불가
  * **datetimepicker**: 
    - 장: rome 과 유사한 특성을 갖지만 rome 대비 년 단위 시간 조정이 가능
    - 단: 특정 날짜에 대한 커스텀 이벤트 핸들링이 아예 불가, 한번에 여러 개의 달을 표시 불가

## 결론

후보 컴포넌트들의 검토 결과,
  - 사용 편의성 측면에서는 우수하지만 Jindo 의 UI 커스터 마이징 자유도를 완벽히 대체가능하지는 못하는 상황이다. 기본적으로 ```음력 표기```와 같은 커스터마이징이 안된다.
  - 현재로서는 각 컴포넌트의 특성과 적용하고자 하는 서비스의 특성을 잘 판단하여 적용하는 것이 가장 바람직하리라 판단한다.

서비스 요구 사항이 많은 경우 신규 개발도 검토하고 있다.

## 추가

위에서 조사 했던 컴포넌트에서는 특정일에 대한 커스터마이징 제약으로 인해 음력 표기 기능이 어려운 점이 있다. 

관련 내용을 [jQuery UI bugs](http://bugs.jqueryui.com/ticket/5789)에서 찾아보니 jQuery UI 를 기반으로 커스터마이징 자유도가 높아 음력 표기를 할 수 있는 아래 컴포넌트가 언급되었다.

  * [jQuery Calendars Datepicker](http://keith-wood.name/calendarsPicker.html)

기능적으로는 Jindo 를 커버하기에 가장 이상적이지만 다른 컴포넌트와 달리 인지도가 낮고, 2014년 이후에는 업데이트가 이루어지지 않는 다는 이슈가 있다.
  
