---
노트 생성 시각: "2026년 12월 30일 19시 57분"
tags:
  - GC
---

동시성이라는 의미로 알고 있는데
아무튼 동시에 실행시킵니다

스레드죠?
요로코소 와가 락 지옥에

그래서 [[Old Generation에서 Young Generation으로 가는 참조를 어떻게 추적할 것인가에 대한 개념들#Write Barrier|Write Barrier]]나 Read Barrier 등이 사용될 수 있습니다

근데 그렇다고 해도 모든 작업이 전부 멈추지 않고 가능한 것은 아니구요
[[Stop-the-World|자 와르도]]