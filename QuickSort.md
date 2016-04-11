- 송희

----------
````{.java}
public void quickSort(Integer[] arr, Integer start, Integer end){
	if(start < end){
		Integer pivotIdx = partition(arr,start,end);
		quickSort(arr,start,pivotIdx-1);
		quickSort(arrt,pivoitIdx+1,end);
	}
}

public Integer partition(Integer[] arr, Integer lowIdx, Integer highIdx){
	Integer pivotItem = arr[highIdx];
	//LastLowIdx = -1로 시작해도 좋은걸까?
	Integer LastLowIdx = lowIdx - 1;
	for(Integer checkIdx = lowIdx; checkIdx < highIdx -1; checkIdx++){
		if(arr[checkIdx] < pivotItem){
			LastLowIdx = LastLowIdx + 1;
			swap(arr,LastLowIdx,checkIdx);
		}
	}
	swap(arr,LastLowIdx+1,highIdx);
}

public void swap(Integer[] arr,Integer i, Integer j){
	Integer temp = arr[i];
	arr[i] = arr[j];
	arr[j] = temp;
} 
````

* JAVA에서 static 변수, 메소드는 class가 만들어지기 전부터 heap영역의 static 영역에 생김.

* static ???
http://rockdrumy.tistory.com/214
http://stackoverflow.com/questions/8387989/where-is-a-static-method-and-a-static-variable-stored-in-java-in-heap-or-in-sta
