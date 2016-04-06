Selection Sort 
* 난 Min이라고해, 첫번째값부터 -> 뒤로 비교해 나감. n개를 n번씩 비교 

Insertion Sort 
* 꼽사리 Sort
* 2번째자리 아이[=key]부터 시작해서  <- 앞으로 비교해 나감. 
* 큰애가 있으면 뒤로 보내주고 다 끝나면 prev+1 자리에 key를 넣어줌
![96ed8c1b-16cc-4c8c-92d2-07db2d3eda6d](https://cloud.githubusercontent.com/assets/11879870/14318344/560d6156-fc47-11e5-86aa-f3945b50b5d6.jpeg)


Count Sort 
* 문닫고 들어온 애를 자리에 앉히고, --마이너스해주자!
* 0-k 사이의 정수가 있을 때 k = O(n) 시간으로 정렬 
* 주어진 array의 n개 val값을 크기가 k(주어진 정수중에 가장 큰 수)인 배열 C 에 넣어줌. 
* 배열C를 0으로 초기화해서 갯수를 써줌. 
* 각 인덱스의 값[=등수] 을 누적 갯수로 써줌.
* 누적 갯수의 의미? 문닫고 들어온 애의 등수!! [ 출력 배열에서의 idx, 자리] 

Bucket Sort
* 주로 0-1 사이의 확률 값 같은 것을 정렬할 때 씀
* Input arr 길이 만큼의 Bucket을 만든다. 각 버킷은 Bucket 을 linked List로 만듬
* 각 버킷에 맞게 원소들을 추가함 
* Bucketlist 를 각각 insertion sort로 정렬 
* B[0] - b[n-1] 을 concatenate 한다. (합친다.)