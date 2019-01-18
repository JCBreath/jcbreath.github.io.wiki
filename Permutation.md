Next Permutation

Current Step
`[1,4,5,3,2]`

Next Step
`[1,5,2,3,4]`

From the end, find first one not in descending order, which is 4, say it's A. (4<5>3>2)

From the end, find first one larger than A, which is 5, say it's B.

Swap A and B, so we have 
`[1,5,4,3,2]`.

But we have to make everything after B in ascending order.
We can do sort.
Since it should be in descending order already, we can simply swap front `nums[2]` and `nums[4]`

For any descending sequence, like `[5,4,3,2,1]`, do swap `5` and `1`, `4` and `2`, using two iterators from front and end to complete iteration.