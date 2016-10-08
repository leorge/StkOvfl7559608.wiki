Welcome to the StkOvfl7559608 wiki!

The median-of-three is not used to **calculate** a median value,
but used to **choose** an element as a pivot.  

Your final question is a bit vague because the randomization is not opposed to the median of three:
We can choose the median of three **randomly**.
For example, we can choose the first element in a range [0, N/2) **randomly**,
and choose others in the distance of N/4 elements,
thus the second element is chosen in a range [N/4, 3N/4),
and the last element in a range [N/2, N).  
Therefore I have to answer two questions.
Why the median-of-three is better than the single element?
What is the advantage/disadvantage of randomization?

The first answer is that the median of three is more **efficient** than the single element.
The following chart shows the relative elapsed time to sort with several algorithms.
