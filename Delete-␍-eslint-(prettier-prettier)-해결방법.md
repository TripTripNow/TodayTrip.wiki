### Delete ␍ eslint (prettier/prettier) 해결방법

- 문제 화면

![prettier-error](https://github.com/TripTripNow/TodayTrip/assets/97735859/c4426dd9-8e3f-400d-8f43-2696fc083fb6)

- 원인
    - **prettier의 기본 라인 개행 방식(lf)이 windows의 개행 방식(crlf)과 다름**
    - windows에서는 기본 개행 방식이 crlf
    - mac에서는 기본 개행 방식이 lf
- 해결 방법
    - `.eslint.js` 혹은 `.eslint.json` 파일에 설정 추가
    
    ```bash
    "rules": {
        "prettier/prettier": [
          "error",
          {
            "endOfLine": "auto"
          }
        ]
      },
    ```