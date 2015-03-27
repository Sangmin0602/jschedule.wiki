## 일정 패턴 정리

Cron Expression을 사용하는 것이 좋을 듯 함.

[**Cron Expression**](http://stackoverflow.com/questions/12472645/how-to-schedule-jobs-in-jenkins)

5개의 필드로 구성되며 각 필드는 아래와 같은 의미를 가짐.

- MINUTES 분 (0-59)
- HOURS 시 (0-23)
- DAYMONTH 일 (1-31)
- MONTH 월 (1-12)
- DAYWEEK 주 (0-7), 0 과 7 은 일요일

### 사용 방식
[**크론 예제**](http://dakccom.tistory.com/entry/Support-for-specifying-both-a-day-of-week-AND-a-day-of-month-parameter-is-not-implemented)

|cron    |     설명       |
|:-------|:--------------|
| ```*/5``` * * * * | 5분 마다 한번씩 |
| * ```*/5``` * * * | 5시간 마다 한번씩 |
| * * ```*/5``` * * | 5일 마다 한번씩 |