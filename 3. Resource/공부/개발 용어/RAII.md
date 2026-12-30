---
노트 생성 시각: "2026년 12월 30일 18시 50분"
tags:
  - 용어
---

*Resource Acquisition Is Initialization*

한국어로 그대로 하면 자원 획득은 초기화다가 되겠구요

다른 단어로는 SBRM (Scope-Bound Resoure Management)가 있습니다
아마도 평상시에는 조금 더 직관적이라 읽을 수 있을 것 같은데

거의 C++에서 유명한 개념입니다
다만 되게 쓸만하죠
C++ 창시자가 만든 개념이기도 하구요

스코프라는 이야기가 나온 것처럼 객체의 수명을 스코프에 묶은 느낌입니다

```C++
#include <iostream>

class A {
public:
	A() {
		std::cout << "생성" << std::endl;
	}
	~A() {
		std::cout << "해제" << std::endl;
	}
}

int main() {
	{
		A a; // 생성
	} // 해제

	return 0;
}
```

이런 느낌인 거죠