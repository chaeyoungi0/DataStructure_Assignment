# 📚 Data Structure Assignments

자료구조 수업 과제, 실습 코드 및 자료구조 동작 시뮬레이션을 정리한 저장소입니다.  
각 자료구조의 ADT(추상 자료형) 정의, 시간 복잡도 분석, 삽입/삭제/탐색 알고리즘 구현을 다룹니다.

---

### 🛠️ 개발 환경
- **Language**: Python / C++
- **IDE**: PyCharm / Visual Studio 2022
- **Environment**: Local & Google Colab

---

### 📂 과제 및 실습 목록

| 주차 / 주제 | 카테고리 | 세부 구현 내용 | 주요 시간 복잡도 |
| :--- | :--- | :--- | :--- |
| **01. Stack & Queue** | 선형 구조 | - Stack & Queue ADT 구현<br>- 연산 시뮬레이션 및 버퍼 제어 | Push/Pop: $O(1)$ |
| **02. Linked List** | 선형 구조 | - 단일/이중 연결 리스트 (Singly/Doubly Linked List)<br>- 노드 삽입, 삭제 및 순회 | Insert/Delete: $O(1)$ (노드 참조 시) |
| **03. Tree & Traversal** | 비선형 구조 | - 이진 트리(Binary Tree) 및 이진 탐색 트리(BST)<br>- 전위/중위/후위/레벨 순회 | Traversal: $O(n)$ |
| **04. Priority Queue & Heap** | 트리 기반 | - Max/Min Binary Heap 구현<br>- `heapify`, `insert`, `extract` 연산 | Insert/Extract: $O(\log n)$ |
| **05. Balanced Search Tree** | 균형 트리 | - Red-Black Tree (회전 연산, 색상 변환 및 균형 유지)<br>- AVL Tree 탐색 및 균형 | Search/Insert/Delete: $O(\log n)$ |
| **06. Multi-way Search Tree**| 다원 탐색 트리 | - B-Tree / B+ Tree 노드 분할 및 병합 | Search/Insert: $O(\log n)$ |
| **07. Graph & Search** | 그래프 | - 인접 행렬 및 인접 리스트 표현<br>- DFS, BFS 탐색 및 최단 경로 | BFS/DFS: $O(V + E)$ |

---

### 📁 디렉터리 구조

```text
DataStructure_Assignment/
├── 01_Stack_Queue/
│   ├── stack.py
│   ├── queue_simulation.py
│   └── README.md
├── 02_LinkedList/
│   ├── singly_linked_list.py
│   └── doubly_linked_list.py
├── 03_Tree/
│   ├── binary_tree.py
│   └── bst.py
├── 04_Heap/
│   └── binary_heap.py
├── 05_Balanced_Tree/
│   ├── red_black_tree.py
│   └── avl_tree.py
├── 06_BTree/
│   └── b_tree.py
├── 07_Graph/
│   ├── dfs_bfs.py
│   └── graph_traversal.py
├── assets/                  # 실행 결과 화면 및 다이어그램 이미지
└── README.md
