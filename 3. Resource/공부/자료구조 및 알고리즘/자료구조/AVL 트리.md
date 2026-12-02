---
노트 생성 시각: 2026년 12월 02일 09시 44분
tags:
  - 자료구조
---

아주 소중하고 중요한 트리 중 하나입니다

이름은 Auto Balance Level에서 B를 V로 바꾼 모양새지만
안타깝게도 발명자인 게오르기 아델손-벨스키 (Adelson-Velsky)와 예브기니 란디스 (Landis)에서 따왔다고 하네요

아무튼 자가 균형 이진 탐색 트리 중 하나입니다

# 균형 인수
Balance Factor라 부르구요
줄여서 BF입니다

어떠한 한 노드에 대하여
$$\text{(왼쪽 서브 트리의 높이)} - \text{(오른쪽 서브 트리의 높이)}$$
가 BF구요

BF는 -1 또는 0 또는 1만 허용하기 때문에 왼쪽 높이가 1이고 오른쪽 높이가 3이라면 아래의 회전 연산들을 수행합니다

# 회전
사실 여기에 붙는 코드들은 방향이 아니라 노드에서 어떤 방향으로 가 있는가에 대한 case입니다
루트 노드에서 r-> 노드1 r-> 노드2로 균형에 맞지 않게 가고 있다면 이에 대한 case인 RR의 rotate를 하는 것이구요

## RR
저처럼 코드로 더 먼저 이해하는 인간들이 있어서 남깁니다

```cpp
// 예시 BT Node
struct Node {
	Node* right;
	Node* left;
	int value;
};

Node* rrRotate(Node* parent) {
	auto child = parent->right;
	parent->right = child->left;
	child->left = parent;

	return child;
}
```

![[RR before.png|400]]

![[RRing.png|400]]

![[RR after.png|400]]

한 번만 회전하는 거에요

## LL
얘도 마찬가지로 한 번만 회전합니다

```cpp
Node* llRotate(Node* parent) {
	auto child = parent->left;
	parent->left = child->right;
	child->right = parent;
	
	return child
}
```


## RL
보기와는 다르게 LL 후 RR을 수행합니다

![[RL before.png|400]]

![[RLing.png|400]]

![[RL after 1.png|400]]

![[RL after 2.png|400]]

## LR
마찬가지로 보기와는 다르게 RR 후 LL을 수행합니다