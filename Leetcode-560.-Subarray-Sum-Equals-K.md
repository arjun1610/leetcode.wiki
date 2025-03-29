<h1 data-pm-slice="1 1 []"><span>Understanding the Subarray Sum Equals K Problem with an Efficient Solution</span></h1><p><span>The </span><span><strong>Subarray Sum Equals K</strong></span><span> problem is a common coding challenge that tests your understanding of algorithms, hashmaps, and cumulative sums. Let's break down the problem statement, understand the thought process behind an optimal solution, and analyze the code you have written.</span></p><div><hr></div><h2><span>Problem Statement</span></h2><p><span>Given an integer array </span><code><span>nums</span></code><span> and an integer </span><code><span>k</span></code><span>, return the </span><span><strong>total number of continuous subarrays</strong></span><span> whose sum equals to </span><code><span>k</span></code><span>.</span></p><h3><span><strong>Example 1:</strong></span></h3><pre><code><span>Input: nums = [1,1,1], k = 2
Output: 2
Explanation: Subarrays that sum to 2 are [1,1] and [1,1].</span></code></pre><h3><span><strong>Example 2:</strong></span></h3><pre><code><span>Input: nums = [1,2,3], k = 3
Output: 2
Explanation: Subarrays that sum to 3 are [1,2] and [3].</span></code></pre><div><hr></div><h2><span>Approach Overview</span></h2><p><span>To solve this problem efficiently, we can use the </span><span><strong>Prefix Sum</strong></span><span> technique along with a </span><span><strong>HashMap</strong></span><span>. Let's break down the approach step-by-step.</span></p><h3><span><strong>1. Prefix Sum Concept</strong></span></h3><ul data-spread="false"><li><p><span><strong>Prefix Sum</strong></span><span> refers to the cumulative sum of elements from the beginning of the array up to the current element.</span></p></li><li><p><span>For an index </span><code><span>i</span></code><span>, the prefix sum is given by:</span></p><pre><code><span>sum[i] = nums[0] + nums[1] + ... + nums[i]</span></code></pre></li></ul><h3><span><strong>2. Key Insight Using Prefix Sum</strong></span></h3><ul data-spread="false"><li><p><span>Suppose the sum of elements from index </span><code><span>0</span></code><span> to </span><code><span>i</span></code><span> is </span><code><span>sum[i]</span></code><span>.</span></p></li><li><p><span>Now, if there exists a previous prefix sum </span><code><span>sum[j]</span></code><span> such that:</span></p><pre><code><span>sum[i] - sum[j] = k</span></code></pre><p><span>Then the subarray from </span><code><span>j+1</span></code><span> to </span><code><span>i</span></code><span> has a sum equal to </span><code><span>k</span></code><span>.</span></p></li><li><p><span>Rearranging this:</span></p><pre><code><span>sum[j] = sum[i] - k</span></code></pre><p><span>This means we can check if </span><code><span>sum[i] - k</span></code><span> exists in our hashmap.</span></p></li></ul><div><hr></div><h2><span>Code Explanation</span></h2><p><span>Let's go through your code step-by-step.</span></p><pre><code><span>public int subarraySum(int[] nums, int k) {
    int count = 0;
    Map&lt;Integer, Integer&gt; prefixMap = new HashMap&lt;Integer, Integer&gt;();
    int sum = 0;

    for(int i = 0; i &lt; nums.length; i++) {
        sum += nums[i];

        // Case 1: If cumulative sum matches k
        if (sum == k) count++;

        // Case 2: Check if there exists a previous sum such that sum[i] - sum[j] = k
        if (prefixMap.containsKey(sum - k)) {
            count += prefixMap.get(sum - k);
        }

        // Case 3: Update the prefixMap with current sum
        prefixMap.put(sum, prefixMap.getOrDefault(sum, 0) + 1);
    }

    return count;
}</span></code></pre><h3><span><strong>Explanation of Each Part:</strong></span></h3><ol data-spread="true" start="1"><li><p><span><strong>Initialization:</strong></span></p><pre><code><span>int count = 0;
Map&lt;Integer, Integer&gt; prefixMap = new HashMap&lt;&gt;();
int sum = 0;</span></code></pre><ul data-spread="false"><li><p><code><span>count</span></code><span> keeps track of the total number of subarrays whose sum equals </span><code><span>k</span></code><span>.</span></p></li><li><p><code><span>prefixMap</span></code><span> stores the cumulative sum (prefix sum) as the key and the count of occurrences of that sum as the value.</span></p></li><li><p><code><span>sum</span></code><span> stores the cumulative sum as we iterate through the array.</span></p></li></ul></li><li><p><span><strong>Calculate Cumulative Sum:</strong></span></p><pre><code><span>sum += nums[i];</span></code></pre><ul data-spread="false"><li><p><span>At each step, add the current number to the cumulative sum.</span></p></li></ul></li><li><p><span><strong>Check for Direct Match:</strong></span></p><pre><code><span>if (sum == k) count++;</span></code></pre><ul data-spread="false"><li><p><span>If the cumulative sum directly matches </span><code><span>k</span></code><span>, increment the count.</span></p></li></ul></li><li><p><span><strong>Check for Subarray with Sum </strong></span><code><span><strong>k</strong></span></code><span><strong>:</strong></span></p><pre><code><span>if (prefixMap.containsKey(sum - k)) {
    count += prefixMap.get(sum - k);
}</span></code></pre><ul data-spread="false"><li><p><span>This checks if </span><code><span>sum - k</span></code><span> exists in the hashmap. If yes, it means we have found a subarray that sums to </span><code><span>k</span></code><span>. The count is incremented by the number of times that sum has appeared.</span></p></li></ul></li><li><p><span><strong>Update the HashMap:</strong></span></p><pre><code><span>prefixMap.put(sum, prefixMap.getOrDefault(sum, 0) + 1);</span></code></pre><ul data-spread="false"><li><p><span>The current cumulative sum is added to the hashmap.</span></p></li><li><p><span>If it already exists, the count is incremented using </span><code><span>getOrDefault</span></code><span>.</span></p></li></ul></li></ol><div><hr></div><h2><span>Complexity Analysis</span></h2>
Complexity | Value | Explanation
-- | -- | --
Time | O(N) | Single pass through the array with constant-time HashMap operations.
Space | O(N) | In the worst case, all prefix sums are stored in the HashMap.

<div><hr></div><h2><span>Final Thoughts</span></h2><ul data-spread="false"><li><p><span>This solution is </span><span><strong>efficient</strong></span><span> and clean with a time complexity of </span><span><strong>O(N)</strong></span><span>.</span></p></li><li><p><span>The use of </span><span><strong>Prefix Sum</strong></span><span> and a </span><span><strong>HashMap</strong></span><span> is an optimal choice for this problem.</span></p></li><li><p><span>It is a great demonstration of applying mathematical reasoning to reduce time complexity from </span><code><span>O(N^2)</span></code><span> to </span><code><span>O(N)</span></code><span>.</span></p></li></ul><p><span>By understanding this solution, you are well-equipped to handle similar problems involving prefix sums and hashmaps in coding interviews. 🚀</span></p>