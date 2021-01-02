# Comparison Python Vs. Java Vs. NetworkX
In this wiki page we going to show the comparison that we did. we made this comparison, between our python DiGraph, to networkX graph, and to Java implementation we wrote in [this project](https://github.com/davidfeust/Directed_Weighted_Graph.git). \
This comparison contains:
1. Comparing results- to check correctness.
2. Comparison of running times - to check efficiency.

## Results
### Save & build
- Save test checks the time taken to save big graph, with 10k nodes to json file.
- Build test checks the time taken to build big graph, with 10k nodes to json file.

|                        	| Java  	| Python   	| NetworkX 	|
|------------------------	|-------	|----------	|----------	|
| built_times(10kG.json) 	| 2.793 	| 2.641941 	| 2.57013  	|
|  test_save(10kG.json)  	| 2.428 	| 12.21396 	| 14.31139 	|

![image](https://user-images.githubusercontent.com/73194236/103467553-d9b65c80-4d58-11eb-9ba2-5008861c8666.png)

### Connected components
- Checks the time taken to compute connected component of node and compute connectes of graph, and compares the results.

|                               	| Java  	| Python   	| NetworkX 	|
|-------------------------------	|-------	|----------	|----------	|
|  connected_component(1,) 100K 	| 0.65  	| 0.977386 	| 0.84175  	|
|  connected_component(1,) 10K  	| 0.703 	| 0.850853 	| 0.905237 	|
| connected_components()        	| 0     	| 0.000997 	| 0        	|

![image](https://user-images.githubusercontent.com/73194236/103467573-fbafdf00-4d58-11eb-8a4f-8cca2493eb66.png)

### Shortest path
- Checks the time taken to compute shortest path between 2 nodes, and compares the results.

|       	| Java  	| Python   	| NetworkX 	|
|-------	|-------	|----------	|----------	|
| test1 	| 1.162 	| 0.008977 	| 0.000998 	|
| test2 	| 0.813 	| 1.574652 	| 241.8570     	|
| test3 	| 0.679 	| 0        	| 0        	|
| test4 	| 5.981 	| 0.203113 	| 7.482625 	|

![image](https://user-images.githubusercontent.com/73194236/103467589-374aa900-4d59-11eb-8dd8-5bff31a7713a.png)

### Plot
Our plot graph (using matplotlib module): \
![image](https://user-images.githubusercontent.com/73194236/103424710-92906600-4bb6-11eb-817c-cb955f96e7d8.png)

NetworkX plot: \
![image](https://user-images.githubusercontent.com/73194236/103424851-5c9fb180-4bb7-11eb-9d4f-0ae632cd35b9.png)
