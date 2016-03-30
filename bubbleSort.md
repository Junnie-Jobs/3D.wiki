송희
````{.java}
public void bubbleSort(Integer[] arr){
		if(arr == null || arr.length < 1) return;
		for(int n = arr.length-1; n >=0; n--){
			//i[left],j[right]
			int i =0;
			for(int j = i+1; j =<n; j++){
				if(arr[i] < arr[j]){
					int smaller = arr[i];
					arr[i] = arr[j];
					arr[j] = smaller;
				}
				i++;
			} 
		}
}

	public void bulbbleSort(Integer[] arr){
		for(int n = arr.length-1; n >=0; n--){
			int i= 0;
			for(int j= i+1; j<=n; j++){
				
				if(arr[i] > arr[j]){
					int bigger = arr[i];
					arr[i] = arr[j];
					arr[j] = bigger;
				}
				i++;
			}
		}
	}
````
