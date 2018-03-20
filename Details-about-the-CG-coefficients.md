This implementation follows the general formula found in the Theory of Molecular Fluids book from Gray & Gubbins. Some programs that are available use the Racah formula which is written slightly different. The general formula to calculate the CG coefficients is: 

![General formula](https://github.com/JorgeG94/Clebsch-Gordan/blob/master/genform.png)

The last line of the formula is in the denominator in the sum. The sum over z loops until all of the factorials are non-negative.

There are several special cases to consider when calculating the Clebsch-Gordan coefficients.

C(l1,l2,l;m1,m2,m) = 0 unless:
 
m = m1 + m2

| l1 - l2 | ≤ l ≤ l1 + l2 (triangle inequality)

C(l1,l2,l;0,0,0) = 0 unless l1 + l2 + l = even

