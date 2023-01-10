## Tree

### 트리(Tree)란
> <b>정점(node)와 간선(edge)을 이용하여 데이터의 배치 형태를 추상화한 자료구조</b>

- 노드가 N개인 트리는 항상 N-1개의 간선(edge)을 가진다.<br>
    -> 간선은 항상 (정점의 개수 - 1) 만큼을 가진다.

- 루트에서 어떤 노드로 가는 경로는 유일하다. 또한 임의의 두 노드 간의 경로도 유일하다.<br>
    -> 두 개의 정점 사이에 반드시 1개의 경로만을 가진다

- 모든 자식 노드는 하나의 부모 노드만을 가진다.

### 용어 설명
<img src="https://gmlwjd9405.github.io/images/data-structure-tree/tree-terms.png" width="40%">
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fc21sKi%2FbtraMphuVNk%2Figctr5jMswnomHAIrnKvGk%2Fimg.png" width="50%">
<br><br>

* 노드(Node): 트리에서 데이터를 저장하는 기본 요소로, Branch 정보 또한 포함
* 간선(Edge): 노드와 노드를 연결하는 연결선
* 루트 노드(root node): 부모가 없는 노드, 트리는 하나의 루트 노드만을 가진다.
* 단말 노드(leaf node): 자식이 없는 노드, ‘말단 노드’ 또는 ‘잎 노드’라고도 부른다.
* 내부(internal) 노드: 단말 노드가 아닌 노드
* 간선(edge): 노드를 연결하는 선 (link, branch 라고도 부름)
* 형제(sibling): 같은 부모를 가지는 노드
* 노드의 크기(size): 자신을 포함한 모든 자손 노드의 개수
* 노드의 깊이(depth): 루트에서 어떤 노드에 도달하기 위해 거쳐야 하는 간선의 수
* 노드의 레벨(level): 트리의 특정 깊이를 가지는 노드의 집합
* 노드의 차수(degree): 하위 트리 개수 / 간선 수 (degree) = 각 노드가 지닌 가지의 수
* 트리의 차수(degree of tree): 트리의 최대 차수
* 트리의 높이(height): 루트 노드에서 가장 깊숙히 있는 노드의 깊이



> **참조**<br>
> [대표적인 자료구조: 트리](https://www.fun-coding.org/Chapter10-tree.html#gsc.tab=0)<br>
> [[자료구조] 트리(Tree) (Python)](https://tipsyziasu.tistory.com/94)<br>
> [[파이썬 자료구조] :: 트리 (Tree)](https://m.blog.naver.com/leeinje66/221622228795)<br>
> [[자료구조] 트리(Tree)란](https://gmlwjd9405.github.io/2018/08/12/data-structure-tree.html)<br>