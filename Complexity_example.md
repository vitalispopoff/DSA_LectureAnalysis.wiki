As an example let's use the [Equi class](https://github.com/vitalispopoff/DSA_LectureAnalysis/blob/master/src/main/java/part_02/chap_01_complexity/Equi.java) exercise.

We've got an array full of integers, our mission is to find an index dividing the array into two subarrays in such a way, that one sides slots' sum is equal to the others'. The index in question is not included either of the sides sum.

We solve it in two iterations:

1. establish a value of all array elements sum - we go from begining of the array to the very end (a)
2. we go step by step checking the current element value, increasing one side subarray sum (b) , and decreasing the other, and reporting the index (c) each time the sides become equal .

the left side (b) is a sum of earlier checked elements, the right side is a subtraction of current index element value (c) and the left side (b) from the whole sum (a).

![How to cut an array](https://github.com/vitalispopoff/DSA_LectureAnalysis/blob/master/src/wiki/part_02/algorithm_1.png)


The code linked on the top previews two different ways we can go:

* both iterations from the same end in the same direction,
* back and forth.

Now - where's the complexity? Imagine an array being a linked list. Depending on our choice of the list type, and the directions the amount of real iterations may change and drastically.

How is so? Let's take the bidirectional linked list: if we go back and forth, we need a one operation less, as the end of the first iteration provides automatically with a reference for the begin of the second iteration.

A single operation ain't much.

Let's take a unidirectional linked list : going twice in the same direction gives us 2n visits (for n being a list size), 

while going back and forth forces us to make a second iteration ~ 0.5(n + n^2) times, because each time in order to get to the next one-but-last element we've got to go along the line of references that make the list.

So from 2n, to (2n)-1 , to 0.5(n+n^2)... just because of two seemingly insignificant decissions.

[Back to the complexity analysis main theme.](https://github.com/vitalispopoff/DSA_LectureAnalysis/wiki/2.-Complexity-Analysis)