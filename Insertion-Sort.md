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

````{.java}
public void insertSort(int[] arr){
	for(int i=1; i<arr.length; i++){
		int num = arr[i]; 	//현재 원소의 값 저장
		int j = i-1;
		while(j>=0 && num<arr[j]){
			
				arr[j+1] = arr[j];
				j--;
		}
		arr[j+1] = num;
	}
}
////////////////////////////////////////////////////////
public void insertSort(int[] arr){
	int j;
	for(int i=1; i<arr.length; i++)
	{
		int num = arr[i];
		for( j=i-1 ; j>=0 ; j--)
		{
			if(arr[j]>num)				
				arr[j+1] = arr[j];
			else
				break;
		}
		arr[j+1] = num;		
	
	}
}

````

````{./java}
	public void insertionSort (int[] arr){
		/* 인자로 넘겨받은 배열이 null이거나, 정렬할 필요 없는 사이즈일 때 */
		if(arr==null || arr.length<=1){
			return;
		}
		/* 1번째 원소부터 끝까지 아래 내용을 반복 */
		for(int idx=1 ; idx<arr.length ; idx++){
			int key = arr[idx];
			int preIdx = idx-1;		// preIdx : key값이 들어갈 인덱스의 앞
			/* preIdx의 위치를 찾을 때까지 preIdx의 원소를 오른쪽으로 당기고, preIdx의 값을 1씩 줄여나감.  */
			while(preIdx>=0 && arr[preIdx]>key){
				arr[preIdx+1] = arr[preIdx];
				preIdx--;	
			}
			arr[preIdx+1] = key;
		}
		return arr;
	}
````