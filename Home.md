Welcome to the StkOvfl7559608 wiki!

The median-of-three is not used to calculate a median value,
but used to choose an element as a pivot.  

Your final question is a bit vague because the randomization is not opposed to the median of three
because We can choose the median of three randomly.
For example, we can choose the first element at **random** in a range [0, N/2),
and choose others in the distance of N/4 elements,
thus the second element is chosen in a range [N/4, 3N/4),
and the last element in a range [N/2, N).  
Therefore I have to answer two questions:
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
: Conventional quicksort called by the -f option.
A pivot is the first element.  
[qsort_med3()](https://github.com/leorge/qmisort/blob/master/qsort_med3.c)
: Conventional quicksort called by the -3 option.
A pivot is the median of first, middle and last elements when N\<32,
and otherwise the middle element.  

qsort_med3() is faster than qsort_first()
because the pivots in qsort_med3() is better than that in qsort_first().

<!-- Too long 
The following table exhibits the rate of division in N of partitioning.  

    $ N=10000; src/random.awk $N | Debug/Sort -N $N -f3 -V 2 | src/rate.awk | expand -t 5
    qsort_first()
         0.0  0.1  0.2  0.3  0.4  0.5  0.6  0.7  0.8  0.9  1
    00   497                                               1119
    01   292            195       442       187            506
    02   128  20   89   164  96   143  117  75   199  34   215
    03   43   74   73   89   87   88   92   66   84   104  70
    04   21   49   65   49   52   53   48   37   50   42   31
    05   16   22   25   18   31   25   35   35   31   20   8
    06   9    16   17   16   20   14   10   12   19   17   2
    07   5    5    5    5    12   6    4    11   7    8    6
    08   3    3    3    5    5    5    2    4    5    4    2
    09   1    1    3    5    1    3    1    2         1    
    10        5         1    1    1    1         1    1    
    11                  1    1    1              1         
    12                                      1              
    13                            1                   2    

        qsort_med3()
         0.0  0.1  0.2  0.3  0.4  0.5  0.6  0.7  0.8  0.9  1
    00   589                                               1003
    01   313            192       474       207            347
    02   153  26   116  171  88   174  84   64   251  25   164
    03   43   87   71   118  100  93   74   68   100  98   55
    04   20   46   43   64   71   46   59   36   64   42   17
    05   1    10   18   25   40   36   31   37   17   11   
    06        8    18   19   17   12   16   20   15   5    1
    07   1    3    5    5    12   8    9    12   3    6    
    08        2    4    6    3    3    6    4    5    3    
    09                  2    2    4    1    3    1    1    
    10        1    1    1         3    3    1              
    11                       1         1                   
    12        1                   1                        
    13        1                       
-->
The second answer is the followings.  
