
# 주요 Issue Report(반복일정, data-date 관련)

### 주요 Issue List
1. [Today버튼을 눌렀을 때 현재 달력에 있는 반복일정이 그대로 남아 있는 버그](#1-issue87-go)
2. [반복일정이 한달만 반복되는 버그](#2-issue91-go)
3. [data-date속성이 이상하게 들어가는 버그](#3-issue96-go)
4. [한 key에 반복일정과 일반일정이 섞여있을때 일반일정이 다른 달에도 표시되는 버그](#4-issue116-go)
5. [한 key에 반복일정과 일반일정이 섞여있을때 position값이 바뀌는 버그](#5-issue122-go)


***

### 1. issue#87 [go](https://github.com/jinyowo/NTSCalendar/issues/87)
Today버튼을 눌렀을 때 현재 달력에 있는 반복일정이 그대로 남아 있는 버그
> * 문제점  
<img src="/bugImg/87.png" width="500">    
* 원인   
    달력이 바뀔 때 마다 일정 내역을 reset해주어야하는데, today버튼으로 달력을 갱신하는 부분에서 일정 reset을 깜빡했다.
* 해결  
```javascript
    todayButtonClickEvent: function() {  
        if(!isToday(this.calendar)) {  
              this.calendar.setMyDate(Today);  
              Utility.resetEvent();  // 일정 reset
              setCalendar(this.calendar);  
        }  
    }  
```  
  달력을 다시 그리기 전 `Utility.resetEvent()`를 넣어 일정들을 reset한다.

### 2. issue#91 [go](https://github.com/jinyowo/NTSCalendar/issues/91)
반복 일정이 한달만 반복되는 버그
> * 문제점  
<img src="/bugImg/91.png" width="500">    
* 원인   
    `ScheduleDisplay.getThisMonthEvent()`이 생기면서 key값으로 이번 달에 해당하는 일정을 받아오는데, 반복일정의 시작이 이번달 이전일 경우 반복일정을 받아오지 못한다.
* 해결  
```javascript
    getThisMonthEvent: function() {
        ...
        ...
        // 이번달과 지난달에 해당하는 반복일정을 받아온다.
        if(this.isRepeatEvent(key)) continue;
        // 이번달에 해당하는 일반 일정을 받아온다.
        if(eEnd < this.calendar.lastDay) {
        ...
        }
        ...
    }
```  
```javascript
    isRepeatEvent: function(key) {
       var schedules = JSON.parse(localStorage.getItem(key));
       for (var i = 0; i < schedules.length; i++) {
         var schedule = schedules[i];
         // 반복일정들을 scheduleObjects에 넣는다.
         if (schedule.repeat !== "none") {
           this.scheduleObjects.push(localStorage.getItem(key));
           return true;
         }
       }
       return false;
   }
```
  ScheduleDisplay 클래스에 `isRepeatEvent()`라는 메소드를 만들어 `getThisMonthEvent()`내부에서 호출해준다. 
반복일정의 시작이 이번달 이전이면 해당 반복일정도 달력에 출력하도록 한다.

### 3. issue#96 [go](https://github.com/jinyowo/NTSCalendar/issues/96)
data-date속성이 이상하게 들어가는 버그
> * 문제점  
2017년 12월에서 2018년 1월로 화살표 버튼으로 넘어갈 때 1월달력에서 12월부분의 data-date가 2018년도로 표시된다.
<img src="/bugImg/96.png" width="500">
* 원인   
    `Calendar.moveCalendar()`에서 화살표를 누르는 것을 기점으로 연도를 판단한다. 하지만 지금 달력을 그릴 때 지난달과 이번달의 연도가 똑같다고 구현되어 있어서 특수한 경우(지난달과 이번달의 연도가 다른경우(예)12월에서 1월로 넘어갈 때) 버그가 발생한다.
* 해결    
```javascript
    var prevYear = this.myDate.year;
    // 이번달이 1월일 때 이전연도를 설정해준다
    if(this.myDate.month===0) { prevYear--;}
    ...
    // 달력에서 지난달에 해당하는 부분
    this.setDataDate(this.cells[currentDate], this.cellsBackground[currentDate], prevYear, this.myDate.month, i);            
    ...
    // 달력에서 이번달에 해당하는 부분
    this.setDataDate(this.cells[currentDate], this.cellsBackground[currentDate], this.myDate.year, this.myDate.month, i);            
```
별도로 prevYear변수를 만들어서 지난달의 data-date속성에 넣어준다.   

### 4. issue#116 [go](https://github.com/jinyowo/NTSCalendar/issues/116)
한 key에 반복일정과 일반일정이 섞여 있을때 일반일정이 다른 달에도 표시되는 버그
> * 문제점  
한 key에 반복일정과 일반일정이 섞여 있을때 일반일정이 다른 달에도 표시된다.
<img src="/bugImg/116.png" width="500">
* 원인   
    `isRepeatEvent()`에서 key값에 반복일정이 하나라도 포함되어 잇으면 이것이 한 키에 해당하는 배열 전체에 적용되기 때문에 일반일정이 해당되지 않는 월에서도 나타나게 된다.
* 해결    
```javascript
    isRepeatEvent: function(key) {
        this.noRepeatEvent = [];  // 해당 key에서 일반일정을 저장할 배열 
        var count = 0;            // 해당 key에서 반복일정 갯수  
        var schedules = JSON.parse(localStorage.getItem(key));
        for (var i = 0; i < schedules.length; i++) {
            var schedule = schedules[i];
            if (schedule.repeat !== "none") {
                this.scheduleObjects.push("[" + JSON.stringify(schedule) + "]");
                count++;
            } else {
                this.noRepeatEvent.push(JSON.stringify(schedule));  // 일반일정들은 따로 저장함
            }
        }
    }   
```
`isRepeatEvent()`에서 반복일정은 바로 scheduleObjects에 저장하고, 일반일정은 따로 저장해 두었다가 달력범위에 맞는지 재 검사한다.

### 5. issue#122 [go](https://github.com/jinyowo/NTSCalendar/issues/122)
한 key에 반복일정과 일반일정이 섞여 있을때 position값이 바뀌는 버그
> * 문제점  
한 key에 반복일정과 일반일정이 섞여 있을때 position값이 바뀌어 일정 정보가 잘못 표기된다.
<img src="/bugImg/122.png" width="500">
* 원인   
    position은 해당 key에 일정object가 들어있는 순서대로 정해져야 하는데, 반복일정이 포함되는 경우는 반복일정에 별도의 position값을 지정하게되어 제대로 된 정보를 받아오지 못한다.
* 해결    
```javascript
    getThisMonthEvent: function() {
        ...
        if(order.length > 0) {
            var temp = [];
            for(var j=0; j< schedules.length; j++) {
                var schedule = schedules[j];
                // 해당 일정이 반복일정이거나, 이번 달 일정일 경우
                if(order.indexOf(j) !== -1) {
                         temp.push(JSON.stringify(schedule));
                } 
                // 아닐 경우 빈 객체를 넣어줌
                else {
                    temp.push("{}");
                }
            }
            this.scheduleObjects.push("[" + temp + "]");
            this.keys.push(key);
            continue;
        }
    }  
```
`getThisMonthEvent()`에서 한 key에 반복일정과 일반일정이 섞여있을때, 일반일정이 달력에 표시되지 않아도 빈 객체 {}로 삽입하여 position을 올바르게 잡을 수 있도록 한다. 그리고 `setEvent()`에서 만약 schedule이 {}로 비어있으면 출력하지 않게 한다.
