# 방콕 여행 대시보드

2026년 12월 30일 ~ 2027년 1월 5일 방콕 여행의 일정과 예약 현황을 보는 단일 HTML 대시보드.
빌드 도구 없이 `index.html` 하나로 동작한다.

- 보기: https://lawyerd.github.io/bangkok-2027/
- 데이터: `index.html` 앞쪽 `const TRIP = {...}` 객체(가이드는 `TRIP.guide`)만 고치면 화면에 반영된다.

## 개인정보

공개 저장소이고 사이트도 공개다. 예약번호, 항공권번호, 실명, 연락처, 결제 정보, 확인서 원본은 넣지 않는다.
예약번호는 항공사·아고다 앱에서 확인한다. 체크 표시는 각자 브라우저에만 저장된다.

디자인 기준은 [unslop](https://github.com/heydamir/unslop) (Damir Sokolovsky, CC BY 4.0)을 참고했어요.
