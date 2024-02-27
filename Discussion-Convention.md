## Discussion Convention
#### 매일 오전 10시에 Discussion에서 Daily Scrum 및 회의 진행
<img src="https://github.com/TripTripNow/TodayTrip/assets/97735859/a75a9ec0-2589-41bc-ae2b-d699e4c10b2b" width="400" height="400" />

```yaml
body:
  - type: textarea
    attributes:
      label: 🔫 어제 한 일
      placeholder: 어제는 무엇을 했나요?
    validations:
      required: true

  - type: textarea
    attributes:
      label: 🪓 오늘 할일
      placeholder: 오늘 해야할 일을 작성합니다.
    validations:
      required: true

  - type: textarea
    attributes:
      label: 💎 TMI
      placeholder: TMI 적어주세요.
```

- 순서는 돌아가면서 진행
- 한 명이 디스코드 화면 공유하고 발표자 진행하는 방식으로 진행