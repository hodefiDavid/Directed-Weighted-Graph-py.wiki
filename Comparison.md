# Comparison Python Vs. Java Vs. NetworkX
In this wiki page we going to show the comparison that we did. we made this comparison, between our python DiGraph, to networkX graph, and to Java implementation we wrote in [this project](https://github.com/davidfeust/Directed_Weighted_Graph.git). \
This comparison contains:
1. Comparing results- to check correctness.
2. Comparison of running times - to check efficiency.

## Results
### Save & build
- Save test checks the time taken to save big graph, with 10k nodes to json file.
- Build test checks the time taken to build big graph, with 10k nodes to json file.

|                             	| Java  	| Python   	| NetworkX 	|
|-----------------------------	|-------	|----------	|----------	|
| test_save(10kG.json)        	| 2.767 	| 22.77271 	| 22.61246 	|
| test_built_times(10kG.json) 	| 3.467 	| 4.648077 	| 4.047446 	|

![תמונה1](https://user-images.githubusercontent.com/73194236/103424425-e13d0080-4bb4-11eb-9859-ee0b098e3656.png)

### Connected components
- Checks the time taken to compute connected component of node and compute connectes of graph, and compares the results.

|                              	| Java  	| Python   	| NetworkX 	|
|------------------------------	|-------	|----------	|----------	|
|  test_connected_components() 	| 0.001 	| 0        	| 0        	|
|  test_connected_components() 	| 0     	| 0.000997 	| 0        	|
| test_connected_component(1)  	| 0.001 	| 0        	| 0        	|
| test_connected_component(1)  	| 0     	| 0        	| 0        	|

![תמונה2](https://user-images.githubusercontent.com/73194236/103424481-3da02000-4bb5-11eb-9ef3-0f92f0f387b4.png)

### Shortest path
- Checks the time taken to compute shortest path between 2 nodes, and compares the results.

|       	| Java  	| Python   	| NetworkX 	|
|-------	|-------	|----------	|----------	|
| test1 	| 0.016 	| 0.395642 	| 0        	|
| test2 	| 0.016 	| 0.940487 	| 0.002992 	|
| test3 	| 0.015 	| 0.345371 	| 0        	|

![תמונה3](https://user-images.githubusercontent.com/73194236/103424560-b56e4a80-4bb5-11eb-9c1e-54e915c092e2.png)

### Plot
Our plot graph (using matplotlib module): \
![image](https://user-images.githubusercontent.com/73194236/103424710-92906600-4bb6-11eb-817c-cb955f96e7d8.png)

NetworkX plot: \
![image](https://user-images.githubusercontent.com/73194236/103424851-5c9fb180-4bb7-11eb-9d4f-0ae632cd35b9.png)
