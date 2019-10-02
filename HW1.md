## Problem 3-1: Gas Station -- Minimum Stops
There are two cities, A and B, on a straight road, and we want to drive from A to B. __The distance between
A and B is s; the capacity of the fuel tank is c; the car can run for distance d with a unit of fuel.__ There are
__N gas stations down the road__, and the first gas station is in the city A. Now we start the trip with an empty
fuel tank. Find __the minimum number of stops we need to make at gas stations__ so that we can reach B from A.
### Input
- First input the number of test cases.
- For each test case,
  - the first line contains 3 float numbers for s c d, and an integer for N.
  - then N-1 float numbers in one line, the i-th number is the distance from i+1-th station to city A.
### Output
- For each test case,
  - output an integer representing the minimum stops make at gas stations (including the one at city A) if the car can reach city B.
  - output "fail" if the car cannot reach city B.
- There should be an empty line at the end of the output.
### Sample Input
```
2
13 4 1 6
2 3 5 8 9
13 3 1 6
2 3 5 8 9
```
### Sample Output
```
4
fail
```
## Problem 3-2: Gas Station -- Minimum Cost
There are two cities, A and B, on a straight road, and we want to drive from A to B. __The distance between
A and B is s; the capacity of the fuel tank is c; the car can run for distance d with a unit of fuel.__ There are
__N gas stations down the road__, and the first gas station is in the city A. Now we start the trip with an empty
fuel tank. __The gas price at i-th gas station is p_i for a unit of fuel__. Find the gas-filling strategy to minimize the cost for gas to get to B from A.
### Input
- First input the number of test cases.
- For each test case,
  - the first line contains 3 float numbers for s c d, and an integer for N.
  - then N-1 lines of input, each line contains 2 float numbers, the first one is the distance from the station to city A , and the second one is the gas price at the station.
### Output
- For each test case,
  - output a float number representing the minimum cost if the car can reach city B.
  - output "fail" if the car cannot reach city B.
- There should be an empty line at the end of the output.
### Sample Input
```
3
13 4 1 6
0 4
2 2
3 3
5 4
8 2
9 1
13 3 1 6
0 4
2 2
3 3
5 4
8 2
9 1
```
### Sample Output
```
29
fail
```