- 송희

----------
````{.java}
public static void quickSort(Integer[] input, Integer start, Integer end){
	if( input == null || input.length <= 1) {
		return;
	}
	if(start < end) {
	        Integer pivot = partition(input, start, end);
		quickSort(input,start,pivot-1);
		quickSort(input,pivot+1,end);
	}
}
public static Integer partition(Integer[] arr, Integer smallIdx, Integer biggerIdx){
	Integer pivotItem = arr[biggerIdx];
	Integer lastSmallIdx = smallIdx - 1;
	for(Integer checkIdx = smallIdx ; checkIdx <= biggerIdx - 1; checkIdx++){	
		if(arr[checkIdx] < pivotItem){
			lastSmallIdx = lastSmallIdx +1;
			swap(arr, lastSmallIdx, checkIdx);
		}
	}
	swap(arr, lastSmallIdx +1, biggerIdx);
	return lastSmallIdx+1;
}
public static void swap(Integer[] arr, Integer i, Integer j) {
	Integer temp = arr[i];
	arr[i] = arr[j];
	arr[j] = temp;
}
````

* JAVA에서 static 변수, 메소드는 class가 만들어지기 전부터 heap영역의 static 영역에 생김.

* JAVA static ???
http://rockdrumy.tistory.com/214
http://stackoverflow.com/questions/8387989/where-is-a-static-method-and-a-static-variable-stored-in-java-in-heap-or-in-sta
