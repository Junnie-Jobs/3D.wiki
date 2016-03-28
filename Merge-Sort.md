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


동준
````{.java}

public void divideAndMerge(int[] arr, int left, int right){
	int mid;
	if(arr == null || arr.length<0)
		return;
	if(arr.length <=1)
		return;
	if(left<right){ //left가 작다는 것은 더 나눌 수 있다는 의미
		mid = left+(right-left)/2;
		divideAndMerge(arr, left, mid); // left~mid에 위치한 데이터 정렬!
		divideAndMerge(arr, mid+1, right); // mid+1~right에 위치한 데이터 정렬!
		merge(arr, left, mid, right); // 정렬된 두 배열 병합
	}
}
private void merge(int[] arr, int left, int mid, int right){
	int fIdx=left;
	int rIdx=mid+1;
	int[] sortArr = new int[arr.length];
	int sIdx=left;
	int i;
	if(arr == null)
		return;
	while(fIdx <= mid && rIdx <= right){
		if(arr[fIdx] <= arr[rIdx])
			sortArr[sIdx++] = arr[fIdx++];
		else
		    sortArr[sIdx++] = arr[rIdx++];		
	}
	if(fIdx > mid){
		for(i = rIdx; i<right; i++,sIdx++)
			sortArr[sIdx] = arr[i];
	}
	else{
		for(i = fIdx; i<mid; i++,sIdx++)			
			sortArr[sIdx] = arr[i];
	}
	for(i=left; i<right; i++)
		arr[i] = sortArr[i];
}

````

키붐
````{./java}
public void mergeSort(int[] arr, int left, int right){
	if(arr==null || arr.length<0 || right-left<0 || right<0 || left<0){
		System.out.println("파라미터 오류");
		return;
	}
	if(arr.length <=1){
		return;
	}
	if(right-left==0){
		return;
	}
	int mid = left + (right-left)/2;
	
	mergeSort(arr, left, mid);
	mergeSort(arr, mid+1, right);
	merge(arr, left, mid, right);
		
}
public void merge(int[] arr, int left, int mid, int right){
	if(arr==null){
		return;
	}
	int[] temp = new int[arr.length];
	int tempIdx = left;
	int leftIdx = left;
	int rightIdx = mid+1;
	while(leftIdx<=mid && rightIdx<=right){
		if(arr[leftIdx]<arr[rightIdx]){
			temp[tempIdx++] = arr[leftIdx++];
			continue;
		}			
		temp[tempIdx++] = arr[rightIdx++];	
	}
	while(leftIdx<=mid){
		temp[tempIdx++] = arr[leftIdx++];
	}
	while(rightIdx<=right){
		temp[tempIdx++] = arr[rightIdx++];
	}
	for(int i=left ; i<=right ; i++){
		arr[i] = temp[i];
	}
}
````