### 비정렬 singlyLinkedList에서 중복 문자를 제거하는 코드를 작성하라. 

- 중복 data 타입은 무엇으로 설정해도 좋습니다.
- 주어지는 LinkedList의 headNode가 주어집니다. 
- Tip : 중복을 허용하지 않는 자바의 자료구조를 활용해보세요. 

````
public void deleteDup(Node n){
}
````

### 교훈
Map 에 Key는 중복을 허용하지 않음. 
- 이 특징을 중복 관련 문제에서 활용해보면 좋겠다.

key - value에서 우리는 늘 key 에 id값을 넣고 value에 data를 담는 식이었다. 
key에 중복되지 않았으면 하는 data를 담고, value에는 뭘 넣지? 고민하다 Map활용을 포기하기도 했다.
- 의미없어 보일수도 있지만, true(boolean)값을 넣어주면 된다. 우리가 활용하려고 하는 특징은 'key가 중복을 허용하지 않음.' 이다.
- map에 containsKey() 메소드 확인해보기. 

정렬되지 않은 linkedlist라는 설명이 있지만, 정렬하라고 한적은 없다. 정렬을 구현하려는 오류에 빠질 수 있으니 조심! 
- 문제는 중복제거였음! 

적절한 변수명! 
- 현재 node는 current, jump해서 탐색해 나가는 node를 runner라고 지으면 편리함. 

### 좋은 soulution
![kakaotalk_photo_2016-03-18-22-10-50_54](https://cloud.githubusercontent.com/assets/11879870/13878700/6df910da-ed56-11e5-9b12-43e32aa174db.jpeg)

![kakaotalk_photo_2016-03-18-22-10-48_54](https://cloud.githubusercontent.com/assets/11879870/13878701/6df99154-ed56-11e5-902b-8dd2b939a8b4.jpeg)
