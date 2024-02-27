# 컨벤션

## Commit Convention
#### Type (타입)(라벨)

- **`Feat`** : 새로운 기능 추가
- **`Fix`** : 오류(버그) 수정
- **`Docs`** : 문서 관련 수정
- **`Style`** : 코드가 변하지 않는 수정 ex) 세미콜론, 들여 쓰기 or CSS 수정
- **`Refactor`** : 코드의 리팩토링
- **`Chore`** : 빌드 혹은 패키지 매니저 수정사항

```bash
// 커밋 메세지
Feat: 기능이름(한글로) #44
```
## Branch Convention

```bash
feat/issue#44 
```

- `타입/issue#이슈번호` : 타입 키워드 옆에 슬라이스 `/`를 다음에 issue 번호 추가
- ex.
  - `feat/issue#20` → 기능 추가
  - `fix/issue#20` → 오류 및 수정 사항
  - `refactor/issue#20` → 최적화
- 머지되면 브랜치 자동 삭제 기능

## Discussion Convention
#### 매일 오전 10시에 Discussion에서 Daily Scrum 및 회의 진행
<img src="https://github.com/TripTripNow/TodayTrip/assets/97735859/a75a9ec0-2589-41bc-ae2b-d699e4c10b2b" width="400" height="400" />

- 순서는 돌아가면서 진행
- 한 명이 디스코드 화면 공유하고 발표자 진행하는 방식으로 진행