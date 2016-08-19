## 35 (M) Search Insert Position

## Problem

Given a sorted array and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You may assume no duplicates in the array.

Here are few examples.

* [1,3,5,6], 5 → 2

* [1,3,5,6], 2 → 1

* [1,3,5,6], 7 → 4

* [1,3,5,6], 0 → 0


## Analysis of a Binaray Search Problem


* Case 1: Target is in the list.
[1,3,5,6], 5 → 2

* Case 2: Target were to be inserted in the middle.
[1,3,5,6], 2 → 1

* Case 3: Target were to be inserted to the front, before the first element.
[1,3,5,6], 7 → 4

* Case 4: Target were to be inserted after the last element.
[1,3,5,6], 0 → 0


![Image of Insert](https://raw.githubusercontent.com/wiki/sproutoncloud/lc/images/35-e-search-insert-position.png)


For the target equals to nums[mid], it is a regular binary search. But there are cases where target numbers do not exist in the array. Let me explain a bit more in the picture. From the picture above, the initial state of final iteration shows that low, high and mid are pointing to the same node. There might be two cases, either insert node before the previous mid node (# 5), or insert node after the previous mid node (#5). But what’s the return index? Notice that the “high index” is always before “low index” at the end state, i.e., low = high + 1. so low index is the right place to insert the target node.

It would be less nervous if the interviewee draw some different cases on the whiteboard, and eventually find the rule low = high + 1.

```
public class Solution {

	public int searchInsert(int[] nums, int target) {
	
		int high = nums.length-1;
		int low = 0;
	
		while (low <= high) {

			int mid = low + (high-low)/2;

			if (target == nums[mid]) {
				return mid;
			}
			else if (target > nums[mid]) {
				low = mid+1;
			}
			else if (target < nums[mid]) {
				high = mid-1;
			}
		}

		return low;
	}
}
```

### Click to see code on Github