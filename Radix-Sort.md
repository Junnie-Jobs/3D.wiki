````{.java}
package radixbucket;

import java.util.ArrayList;
import java.util.List;

public class RadixSort {

	public void radixsort(int[] inputArr) {

		if (inputArr == null || inputArr.length <= 1)
			return;

		int radix = 10; // 0부터 9까지를 나눌 수 있어야 하니깐 digit은 10
		boolean sorted = false;
		int tmp = -1, digit = 1;

		List<Integer>[] bucketList = new ArrayList[radix];
		
		for (int i = 0; i < bucketList.length; i++) {
			bucketList[i] = new ArrayList<Integer>();
		}
		
		while (!sorted) {
			sorted = true;

			// 파라미터로 넘어온 배열을 도는
			for (int element : inputArr) { 
				tmp = element / digit; 
				bucketList[tmp % radix].add(element);

				if ( tmp > 0) {
					sorted = false; 
				}
				
			}

			if(sorted) break;
			// bucket에 비어있는 배열부분을 채워주는 부분 
			int inputArrIdx = 0;
			for (int bucketIdx = 0; bucketIdx < radix; bucketIdx++) {
				for (Integer i : bucketList[bucketIdx]) {

					inputArr[inputArrIdx++] = i; 
				}
				bucketList[bucketIdx].clear();
			}

			// radix sort의 과정을 보여주는 for문
			for (Integer i : inputArr) {
				System.out.print(i + " ");
			}
			
			System.out.println();
			digit *= 10;
						
		}

	}

	public static void main(String[] args) {

		int[] arr = { 532, 123, 401, 424, 545, 698, 326, 977, 159, 650 };

		RadixSort radix = new RadixSort();
		radix.radixsort(arr);


	}
}

{.java}