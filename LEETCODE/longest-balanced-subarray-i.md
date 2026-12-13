<!-- problem:start -->

# [Longest Balanced Subarray I](https://leetcode.com/problems/longest-balanced-subarray-i)

## Description

<!-- description:start -->

<p>You are given an integer array <code>nums</code>.</p>

<p>A <strong><span data-keyword="subarray-nonempty">subarray</span></strong> is called <strong>balanced</strong> if the number of <strong>distinct even</strong> numbers in the subarray is equal to the number of <strong>distinct odd</strong> numbers.</p>

<p>Return the length of the <strong>longest</strong> balanced subarray.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [2,5,4,3]</span></p>

<p><strong>Output:</strong> <span class="example-io">4</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>The longest balanced subarray is <code>[2, 5, 4, 3]</code>.</li>
	<li>It has 2 distinct even numbers <code>[2, 4]</code> and 2 distinct odd numbers <code>[5, 3]</code>. Thus, the answer is 4.</li>
</ul>
</div>

<p><strong class="example">Example 2:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [3,2,2,5,4]</span></p>

<p><strong>Output:</strong> <span class="example-io">5</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>The longest balanced subarray is <code>[3, 2, 2, 5, 4]</code>.</li>
	<li>It has 2 distinct even numbers <code>[2, 4]</code> and 2 distinct odd numbers <code>[3, 5]</code>. Thus, the answer is 5.</li>
</ul>
</div>

<p><strong class="example">Example 3:</strong></p>

<div class="example-block">
<p><strong>Input:</strong> <span class="example-io">nums = [1,2,3,2]</span></p>

<p><strong>Output:</strong> <span class="example-io">3</span></p>

<p><strong>Explanation:</strong></p>

<ul>
	<li>The longest balanced subarray is <code>[2, 3, 2]</code>.</li>
	<li>It has 1 distinct even number <code>[2]</code> and 1 distinct odd number <code>[3]</code>. Thus, the answer is 3.</li>
</ul>
</div>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= nums.length &lt;= 1500</code></li>
	<li><code>1 &lt;= nums[i] &lt;= 10<sup>5</sup></code></li>
</ul>


<!-- description:end -->

## Solutions

<!-- solution:start -->

<!-- tabs:start -->

#### C++

```cpp
class Solution {
public:
    int longestBalanced(vector<int>& nums) {
        int n=nums.size(),res=0;
        for(int l=0;l<n;l++){
            set<int> o;
            set<int> e;
            for(int r=l;r<n;r++){
                 if(nums[r]%2) o.insert(nums[r]);
            else e.insert(nums[r]);
            if(o.size()==e.size()) res=max(res,r-l+1);
            }
        }
        return res;
    }
};
```


#### Java

```java
class Solution {
    public int longestBalanced(int[] nums) {
        int n=nums.length,res=0;
        for(int l=0;l<n;l++){
            HashSet<Integer> o=new HashSet<>();
            HashSet<Integer> e=new HashSet<>();
            for(int r=l;r<n;r++){
                if(nums[r]%2==0) e.add(nums[r]);
                else o.add(nums[r]);
                if(e.size()==o.size()) res=Math.max(res,r-l+1);;
            }
        }
        return res;
    }
}
```
<!-- tabs:end -->

<!-- solution:end -->

<!-- problem:end -->
