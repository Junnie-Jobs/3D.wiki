````{.java}
송희
public void insertionSort(int[] arr){
	if(arr.length < 1){
		return;	
	}
	int key, prev, i;
	for(i = 1; i < arr.length; i++){
		key = arr[i];
		//previous key index를 key바로 앞에 위차한 값으로 초기화
		prev = i-1;
		//previous key 자리에서 주어진 배열의 첫번 째 원소 방향으로 탐색하면서,
		//previous key가 key보다 큰 경우 오른쪽으로 한칸 이동한다. 
		//첫번째 원소까지 모든 prev key들이 key보다 컸다면 모든 원소를 오른쪽으로 한칸씩 이동해 복사했을 것.
		//prev key가 key보다 작은 경우 while 탈출. 
		while(prev >= 0 && arr[prev] > key){
			arr[prev+1] = arr[prev];
			prev--;
		}
		//prev = -1 또는 prev key가 key보다 작은경우에 있으므로 key가 위치할 자리는 prev+1 번째이다. 
		arr[prev+1] = key;
	}
}
````