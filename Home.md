CS4532 Concurrent Programming
Take Home Lab 4
Due – Feb 23 before 11:55 PM

Team members
B. K. D. V. Vimarshana 140640A
P. T. Amarasinghe   140024N
Machine Specifications
CPU Model : Intel(R) Core(TM) i5-8250U CPU
No of Cores : 4
No of hardware level Threads : 8
Cache hierarchy :
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              6144K

Hardware optimizations :  Cache locality (Spatial locality), Multi-level cache (L1, L2, L3)

Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                8
On-line CPU(s) list:   0-7
Thread(s) per core:    2
Core(s) per socket:    4
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 142
Model name:            Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz
Stepping:              10
CPU MHz:               2399.963
CPU max MHz:           3400.0000
CPU min MHz:           400.0000
Ways to Optimize Matrix Matrix Multiplication
Variable Localization.

1 #pragma omp parallel for
2   for(int row = 0; row < size; row++){
3      for(int col = 0; col < size; col++){
4          double temp = 0.0;      
5          for (int cur = 0; cur < size; cur++) {
6              temp += matA[row][cur] * matB[col][cur];
7          }
8          resMat[row][col] = temp;
9      }
10  }


Rather using resMat[row][col] = 0 at line 4 we can use a variable to keep track the result for a single element in the result matrix. Finally we can assign that value to resMat[row][col]. Therefore we can reduce no of write operations to the 2D array.  
Changes to the algorithm to obtain cache optimizations.

If we are going to multiply Matrix A into Matrix B. First we find the transpose of Matrix B. Then we change our algorithm to multiply a row of A with a row of B to obtain a element of result matrix. 
Normal Implementation

Optimized Implementation

In the new implementation algorithm needs to access data from nearby indexes of the 2D array compared to earlier implementation. Therefore we obtain an optimization.
Change matrices into flat array
Rather keeping a matrix in a 2D array, we can flatten it to a single array. Then retrieving data from the array is faster because array stores its data in nearby locations. 
Normal Implementation
#pragma omp parallel for
   for(int row = 0; row < size; row++){
       for(int col = 0; col < size; col++){
           double temp = 0.0;
           for (int cur = 0; cur < size; cur++) {
               temp += matA[row][cur] * matB[col][cur];
           }
           resMat[row][col] = temp;
       }
   }
Optimized Implementation

#pragma omp parallel for
   for(int row = 0; row < size; row++){
       for(int col = 0; col < size; col++){
           double temp = 0.0;
           for (int cur = 0; cur < size; cur++) {
               temp += arrA[row*size + cur] * arrB[col*size + cur];
           }
           resMat[row][col] = temp;
       }
   }

Compiler optimizations
We can use optimization flags in the compiler to optimize our code. We have used -O2 to turn on optimization flags in the compiler. This option will perform all optimizations to our code that do not not involve a space-speed tradeoff. 
Normal Implementation
Compile : g++  -fopenmp OptimisedParallel.cpp -o optimisedparallel
Run : optimisedparallel
Optimized Implementation
Compile : g++ -O2 -fopenmp OptimisedParallel.cpp -o optimisedparallel
Run : optimisedparallel

Reduce loop iterations
We can reduce no of loop iterations. Then we can reduce jump operations in our code. Due to this we can obtain an optimization because jump operations produce a considerable amount of overhead.
Normal Implementation

#pragma omp parallel for
   for(int row = 0; row < size; row++){
       for(int col = 0; col < size; col++){
           double temp = 0.0;
           for (int cur = 0; cur < size; cur++) {
               temp += arrA[row*size + cur] * arrB[col*size + cur];
           }
           resMat[row][col] = temp;
       }
   }

Optimized Implementation

#pragma omp parallel for
   for(int row = 0; row < size; row++){
       for(int col = 0; col < size; col++){
           double temp = 0.0;
           for (int cur = 0; cur < size; cur+=5) {
               temp += arrA[row*size + cur] * arrB[col*size + cur]; 
               temp += arrA[row*size + cur+1] * arrB[col*size + cur+1];
               temp += arrA[row*size + cur+2] * arrB[col*size + cur+2];
               temp += arrA[row*size + cur+3] * arrB[col*size + cur+3];
               temp += arrA[row*size + cur+4] * arrB[col*size + cur+4];
           }
           resMat[row][col] = temp;
       }
   }


Average Execution Time vs Size of the Matrix

Matrix Dimension
Sequential Time(s)
Parallel Time(s)
Optimized Parallel Time (s)
200
0.0442449
0.0152867
0.00225191
400
0.361275
0.113804
0.0138902
600
1.32837
0.40214
0.0410511
800
4.49282
1.13023
0.0983346
1000
11.6329
2.5967
0.196893
1200
24.6305
4.3921
0.383579
1400
40.4357
7.29844
0.55789
1600
64.7349
11.4785
0.838751
1800
96.7941
16.4499
1.21399
2000
136.688
24.9905
1.72973


Speedup vs Size of the Matrix

Matrix Dimension
Parallel Speedup
Optimized Parallel Speedup
200
2.894339524
19.64772127
400
3.174536923
26.00934472
600
3.303252599
32.35893801
800
3.975137804
45.68910638
1000
4.479878307
59.08234422
1200
5.607909656
64.21232654
1400
5.540320945
72.4797003
1600
5.639665462
77.18011663
1800
5.884175588
79.73220537
2000
5.469598447
79.02273765


References
[1]"Parallel Matrix Multiplication [C][Parallel Processing]", Medium, 2018. [Online]. Available: https://medium.com/tech-vision/parallel-matrix-multiplication-c-parallel-processing-5e3aadb36f27. [Accessed: 23- Feb- 2018].

[2]"Optimize Your Code: Matrix Multiplication", Van's House, 2018. [Online]. Available: https://blogs.msdn.microsoft.com/xiangfan/2009/04/28/optimize-your-code-matrix-multiplication/. [Accessed: 23- Feb- 2018.

[3]"Using the GNU Compiler Collection (GCC): Optimize Options", Gcc.gnu.org, 2018. [Online]. Available: https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html. [Accessed: 23- Feb- 2018].


