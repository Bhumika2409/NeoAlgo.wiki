**# Pancake Sort:**
When a spatula can be used at any place in the stack and can turn all pancakes over it, pancake sorting is a mathematical problem of sorting a disordered stack of pancakes in order of height. Least number of pancake flips required for a particular number of pancakes is called the pancake number.
For an unsorted array, only the following operation can be performed:<br>
flip(arr, i): Reverse/flip the entire array from 0 to i.<br>

**# Implementation:**<br>
Let us call the array arr[ ] and the size of the array n.<br>
•	Start with the current size of n and reduce it by one while it's greater than 1. Let curr_size be the current size. For each curr_size, do the following.<br>
•	Find the greatest element's index in arr[0..curr size-1]. Make the index ‘gi'.<br>
•	Call the function flip(arr, gi) to reverse all the elements till the greatest element.<br>
•	Call the function flip(arr, curr_size-1) to reverse all elements till the current size-1.<br>

**# Applications:**<br>
•	It can be used in parallel processor networks as it provides an effective routing algorithm between processors.<br>
•	It can be used when only reversing operation is allowed for sorting.<br>

**# Complexities:**<br>
•	Time complexity is of order O(n)<br>
•	Space complexity is of order O(n)<br>















