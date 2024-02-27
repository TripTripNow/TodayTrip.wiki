### CSS는 어떤 것을? CSS Modules or Tailwind CSS?

- **CSS modules**으로 결정
- Reason
    - tailwind CSS를 사용할 때 className이 길어지며 가독성을 해침
    - 가독성을 해치며 PR 리뷰나 반응형을 구현할 때 시간 소요가 큼
        - global을 제대로 사용하지 못한 점도 있다는 생각이 듭니다.
    - 기존 CSS 문법과 차이가 거의 없어 기술을 익히는 데 들어가는 시간이 없음