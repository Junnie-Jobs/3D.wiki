````{.java}
송희
public void mergeSort(int[] arr){	
	if(arr == null || arr.length < 1){
		return;
	}
	int[] left = new int[](arr.length/2);
	int[] right = new int[](arr.length - left.length);
	mergeSort(left);
	mergeSort(right);
	arr=	merge(left, right, arr);	
}
public int[] merge(int[] left, int[] right, int[] result){
 	int leftIdx,rightIdx,resultIdx = 0;
	//left array와 right array모두 비교할 값이 있는 경우
	while(leftIdx < left.length && rightIdx < right.length){
		//left와right array의 원소 중 더 작은 값을 result에 담는다.
		if(left[leftIdx] <= right[rightIdx]) {
			result[resultIdx] = left[leftIdx];
			leftIdx++;
		} else {
			result[resultIdx] = right[rightIdx];
			rightIdx++;
		}
		resultIdx++;
	}
	//left array의 모든 값을 먼저 result array에 담고 right array만 값이 남은 경우
	while(leftIdx >= left.length && rightIdx < right.length){
		result[resultIdx] = right[rightIdx];
		rightIdx++;
		resultIdx++;
	}
	//right array의 모든 값을 먼저 result array에 담고 left array만 값이 남은 경우
	while(leftIdx < left.length && rightIdx >= right.length){
		result[resultIdx] = left[leftIdx];
		leftIdx++;
		resultIdx++;		
	}
	return result;
}
````