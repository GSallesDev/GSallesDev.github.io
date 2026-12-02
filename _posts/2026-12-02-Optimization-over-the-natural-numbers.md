---
layout: post
title: Optimization over the natural numbers
categories:
  - Notes
  - LeetCode
tags:
  - mathematics
  - leetcode
math: true
---
The orginal problem was:

>You are given an array of integers `nums` and an integer `target`, return _indices of the two numbers such that they add up to `target`_.
>You may assume that each input would have **_exactly_ one solution**, and you may not use the _same_ element twice.
>You can return the answer in any order.

# Intuition

My original idea was to explore a property of the proposed equation, given two natural numbers $$x$$ and $$y$$ such that their sum equals a constant $$c$$, i.e., $$x + y = c$$, the total number of combinations for $$x$$ and $$y$$, regardless of order, is bounded by $$\frac{c}{2}$$.

<p align="center">
<img src="{{ site.baseurl }}/assets/images/leetcode/twosum.png">
</p>

However, this was a strong assumption, as I initially believed the input data consisted strictly of natural numbers, a property that only holds true for $$x, y \in \mathbb{N}$$.


# Approach
The implementation follows a classic binary search approach over an indirect index table link, while the core optimization relies on my original hypothesis.
I implemented a simple fallback mechanism in case $$\frac{c}{2}$$ is greater than the array size, or if negative numbers are present in the input.

# Complexity
- Time complexity: $$O(n^2)$$ in the worst case (when the fallback is triggered), though I propose this approach as an alternative way to handle search-space optimization. Perhaps combining this idea with $$O(n)$$ methods could yield even better results.
- Space complexity: $$O(n)$$ due to the auxiliary link and mask arrays.

# Code
[https://github.com/GSallesDev/CS/blob/main/leetcode/two_sum.c](https://github.com/GSallesDev/CS/blob/main/leetcode/two_sum.c)

I hope you enjoyed it.

Thank you for reading.

---

© Gustavo Henrique de Sales Silva. All rights reserved.
