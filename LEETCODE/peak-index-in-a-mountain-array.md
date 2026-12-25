<!-- problem:start -->

# [Peak Index in a Mountain Array](https://leetcode.com/problems/peak-index-in-a-mountain-array)

## Description

<!-- description:start -->

<p>You are given an integer <strong>mountain</strong> array <code>arr</code> of length <code>n</code> where the values increase to a <strong>peak element</strong> and then decrease.</p>

<p>Return the index of the peak element.</p>

<p>Your task is to solve it in <code>O(log(n))</code> time complexity.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">arr = [0,1,0]</span></p>

<p><strong>Output:</strong> <span class="example-io">1</span></p>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">arr = [0,2,1,0]</span></p>

<p><strong>Output:</strong> <span class="example-io">1</span></p>
</div>

<p><strong class="example">Example 3:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">arr = [0,10,5,2]</span></p>

<p><strong>Output:</strong> <span class="example-io">1</span></p>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>3 &lt;= arr.length &lt;= 10<sup>5</sup></code></li>
	<li><code>0 &lt;= arr[i] &lt;= 10<sup>6</sup></code></li>
	<li><code>arr</code> is <strong>guaranteed</strong> to be a mountain array.</li>
</ul>


<!-- description:end -->

## Solutions

<!-- solution:start -->

<!-- tabs:start -->

#### C++

```cpp
class Solution {
public:
    int peakIndexInMountainArray(vector<int>& arr) {
        int n=arr.size(),l=0,h=n-1,resv=-1,resi=-1;
        while(l<=h){
            int m=l+(h-l)/2;
            if(resv<arr[m]){
                resv=arr[m];
                resi=m;
            }
            if(m<n-1)
            if(arr[m+1]<arr[m]) h=m-1;
            else l=m+1;
        }
        return resi;
    }
};
```


#### Java

```java
class Solution {
    public int peakIndexInMountainArray(int[] arr) {
        int n=arr.length,l=0,h=n-1,resv=-1,resi=-1;
        while(l<=h){
            int m=l+(h-l)/2;
            if(resv<arr[m]){
                resv=arr[m];
                resi=m;
            }
            if(m<n-1)
            if(arr[m+1]<arr[m]) h=m-1;
            else l=m+1;
        }
        return resi;
    }
}
```
<!-- tabs:end -->

<!-- solution:end -->

<!-- problem:end -->
