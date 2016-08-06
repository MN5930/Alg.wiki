Welcome to the Alg wiki!

All codes written in C for the Algorithm course @ HH.se 2013.

Sort Folder:
Sort algorithms: Selection sort, Cocktail sort, Cycle sort,Comb Sort and Shell sort. The comparison plots also can be found in Gif folder.


Needleman Folder:
Needleman project. 

1. Give the program two command-line arguments and check that they contain only alphabetical letters.
2. Create a matrix of size (N + 1) * (M + 1), where N is the length of the input source string (the first argument) and M the length of the input destination (second argument). 
3. After proper initialization, the value of the table we follow the example about
vowel and consonant. Actually the value about three operations (delete, insert and match).
4. Print the every element of the matrix, and trace back the result starting from the last cell. At the same time, the program should compute the optimal score, and the correct values.

The Needleman-Wunsch algorithm has three steps:
1. Initialization of the score matrix
2. Calculation of scores and filling the trace back matrix
3. Conclude the alignment from the trace back matrix
The idea is to divide the problems to smaller sub problems (divide and conquer) and solve the smaller ones.