Welcome to the StkOvfl7559608 wiki!

The answer of your main question is that
the median-of-three is not used to calculate a median value,
but used to choose an element as a pivot.  

Your final question is a bit vague because the randomization is not opposed to the median of three
because We can choose the median of three randomly.
For example, we can choose the first element at **random** in a range [0, N/2),
and choose others in the distance of N/4 elements,
thus the second element is chosen in a range [N/4, 3N/4),
and the last element in a range [N/2, N).  
Therefore I have to answer of two questions:
Why the median-of-three is better than the single element,
and what is the advantage/disadvantage of randomization?

The first answer is that the median of three is more **efficient** than the single element.  
The following chart shows the relative elapsed time of algorithms to sort with in various N.
The Y axis is the normalized elapsed_time/*n*log(*n*),
where the elapsed time of GNU library qsort(3) is 1 at N=2^20=1M.
The function sttrcmp(3) is used here to compare two strings.
The size of an element is 16 bytes.


Data - 
Spreadsheet -

[qsort_first()](https://github.com/leorge/qmisort/blob/master/qsort_first.c)
: A pivot is the first element.  
[qsort_med3()](https://github.com/leorge/qmisort/blob/master/qsort_med3.c)
: A pivot is the median of first, middle and last elements when N\<32,
and otherwise the middle element.  

qsort_med3() is faster than qsort_first()
because the pivots in qsort_med3() is better than that qsort_first().

The second answer is the followings.  
