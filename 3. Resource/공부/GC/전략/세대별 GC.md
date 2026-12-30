---
노트 생성 시각: "2026년 12월 30일 18시 41분"
tags:
  - GC
---

*Generational GC*

[[세대별 가설|세대별 가설]]에 영향을 매우 많이 받았습니다
영향의 정도가 아니긴 한데
아무튼

<iframe src="https://speakerdeck.com/cguntur/java-garbage-collection-the-basics?slide=60" width="750" height="500" />

그래서 젊은이가 많이 생기는 영역과 늙은이의 영역을 나눠놨습니다

프레젠테이션 상으로는 영구 영역도 있는데
여기는 보시다시피 클래스 등 선언의 영역이구요
다른 것도 있겠죠

Tenured는 재직 기간이나 보유 기간을 의미하는 단어라고 하네요

대충 젊은이가 여러 번의 GC에서 살아 남았다는 것이면 슬슬 늙은이로 올라갈만 하잖아요?
Old Generation을 Tenured Generation으로 부를 때도 있는데
Tenured Generation으로 승격되는 것을 의미한다고 하구요

아무튼 젊은이는 상대적으로 마이너하니 마이너 GC (Minor GC)가 처리합니다
반대로 늙은이는 네임드가 많으니 메이저 GC (Major GC)가 처리합니다
비유구요

주로 메이저 GC는 [[Mark-and-Sweep|Mark-and-Sweep]]을 사용하는 경우가 많고
마이너 GC는 [[Copying GC|Copying GC]] 등을 사용하는 경우가 많다고 하구요

근데 늙은이가 젊은이를 참조하거나
반대로 젊은이가 늙은이를 참조하는 경우가 실제 프로그래밍에서는 은근 있잖아요?

그런 것들을 처리하고 싶어서 Remembered Set
Card Table
Write Barrier 같은 기술들이 있다고 합니다

다음을 참조해 봅시다
[[Old Generation에서 Young Generation으로 가는 참조를 어떻게 추적할 것인가에 대한 개념들]]