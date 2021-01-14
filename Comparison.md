# Comparison Python Vs. Java Vs. NetworkX
In this wiki page we going to show the comparison that we did. we made this comparison, between our python DiGraph, to networkX graph, and to Java implementation we wrote in [this project](https://github.com/davidfeust/Directed_Weighted_Graph.git). \
This comparison contains:
1. Comparing results- to check correctness.
2. Comparison of running times - to check efficiency.

### PC info:
All of the tests were done on a computer using: \
Intel® Core™ i7-9750H Processor \
16GB RAM \
64-bit operating system
os Windows 10

## Results
### Save & build
- Save test checks the time taken to save big graph, with 10k nodes to json file.
- Build test checks the time taken to build big graph, with 10k nodes to json file.

|                        	| Java  	| Python   	| NetworkX 	|
|------------------------	|-------	|----------	|----------	|
| built_times(10kG.json) 	| 2.793 	| 2.641941 	| 2.57013  	|
|  test_save(10kG.json)  	| 2.428 	| 12.21396 	| 14.31139 	|

![image](https://user-images.githubusercontent.com/73194236/103467553-d9b65c80-4d58-11eb-9ba2-5008861c8666.png)
### Connected component
- Checks the time taken to compute connected component of node in 5 diffrentes graphs, and compares the results.

|                  | networkX | python   | java    |
|------------------|----------|----------|---------|
| G_10_80_1        | 0        | 0.000498 | 0.00025 |
| G_100_800_1      | 0.000745 | 0.000745 | 0.001   |
| G_1000_8000_1    | 0.008478 | 0.021924 | 0.00775 |
| G_10000_80000_1  | 0.091089 | 0.261756 | 0.0515  |
| G_20000_160000_1 | 0.198121 | 0.579542 | 0.0995  |
| G_30000_240000_1 | 0.296883 | 0.938383 | 0.15025 |

![image](https://user-images.githubusercontent.com/73194236/104593872-0469b480-5679-11eb-88a9-bf135621d4b9.png)

### Connected components
- Checks the time taken to compute connectes of 5 diffrents graphs, and compares the results.

|                  | networkX | python   | java    |
|------------------|----------|----------|---------|
| G_10_80_1        | 0        | 0.000498 | 0.00025 |
| G_100_800_1      | 0.000745 | 0.000745 | 0.001   |
| G_1000_8000_1    | 0.008478 | 0.021924 | 0.00775 |
| G_10000_80000_1  | 0.091089 | 0.261756 | 0.0515  |
| G_20000_160000_1 | 0.198121 | 0.579542 | 0.0995  |
| G_30000_240000_1 | 0.296883 | 0.938383 | 0.15025 |

![תמונה3](https://user-images.githubusercontent.com/73194236/104594260-9671bd00-5679-11eb-8812-20eff879f780.png)

### Shortest path
- Checks the time taken to compute shortest path between 2 nodes, and compares the results.

|                  | nx       | python   | java     |
|------------------|----------|----------|----------|
| G_10_80_1        | 0        | 0        | 0.000167 |
| G_100_800_1      | 0.000505 | 0.000322 | 0.0015   |
| G_1000_8000_1    | 0.003822 | 0.008414 | 0.0155   |
| G_10000_80000_1  | 0.02611  | 0.06226  | 0.090667 |
| G_20000_160000_1 | 0.054034 | 0.142074 | 0.237333 |
| G_30000_240000_1 | 0.120074 | 0.31006  | 0.522833 |

![תמונה4](https://user-images.githubusercontent.com/73194236/104601132-8a3e2d80-5682-11eb-99eb-d5db89564ec8.png)

### Plot
Our plot graph (using matplotlib module): \
![image](https://user-images.githubusercontent.com/73194236/103424710-92906600-4bb6-11eb-817c-cb955f96e7d8.png)

NetworkX plot: \
![image](https://user-images.githubusercontent.com/73194236/103424851-5c9fb180-4bb7-11eb-9d4f-0ae632cd35b9.png)
