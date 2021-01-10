In this part, we compare the performance of the algorithms we 
implemented to the same algorithms implemented in java, 
and also to the build-in python library for graphs - 'networkx'.
The cooper comparison has two parts - correctness and run-time.
In the 'correctness' part, we compare the outputs of the different 
algorithms in python, java, and networkx, and make sure they all give the same output.
The 'run-time' part is simple - we run the algorithms on different graphs,
and compare the time the algorithm took to finish its work.
### correctness
in this part we will compare the outputs of the different implementations, to make sure we get the right answer.
for convenience, we will use a small graph - G_100_800.

##### shortest path
Find the shortest path between two random nodes - 50 and 71.

python :  41.891541766933635, [50, 79, 7, 6, 15, 72, 71]

java : 41.891541766933635 , [50, 79, 7, 6, 15, 72, 71]

networkx :  41.891541766933635, [50, 79, 7, 6, 15, 72, 71]


##### SCC
find the strongly connected component of a random node - 25

python : [0, 1, 2, 3, ... , 97 , 98 , 99] (all the nodes in the graph)

java :  [0, 1, 2, 3, ... , 97 , 98 , 99] (all the nodes in the graph)

##### SCC's
find all of the strongly connected components in the graph

python : [[0, 1, 2, 3, ... , 97 , 98 , 99]] (the graph is strongly connected -> one SCC)

java : [[0, 1, 2, 3, ... , 97 , 98 , 99]] (the graph is strongly connected -> one SCC)

networkx : [[0, 1, 2, 3, ... , 97 , 98 , 99]] (the graph is strongly connected -> one SCC)

 ==> all outputs are the same!

### run - time
The following graphs show run-time performance of the different algorithms, in the three implementations.
*note - netwotkx doesn't have an implementation for finding the SCC of a node. all times are given in seconds.
the tests were run on a computer with  intel-i5(8th gen), 4 cores, 8 logistic processors, and 16 GB of RAM.  


![G_100_800_0](https://user-images.githubusercontent.com/61461447/104014875-6e3b1780-51bc-11eb-9bcf-a2e15dcd86ea.png)
![G_1000_8000_0](https://user-images.githubusercontent.com/61461447/104014876-6ed3ae00-51bc-11eb-856f-ab3b9ceff8fa.png)
![G_10000_80000_0](https://user-images.githubusercontent.com/61461447/104014877-6f6c4480-51bc-11eb-8d1b-a8a39a291b2e.png)
![G_20000_160000_0](https://user-images.githubusercontent.com/61461447/104014879-6f6c4480-51bc-11eb-85cb-2b00b4054c72.png)
![G_30000_240000_0](https://user-images.githubusercontent.com/61461447/104014880-7004db00-51bc-11eb-94e2-73b4aa49caac.png)
![G_10_80_0](https://user-images.githubusercontent.com/61461447/104014882-7004db00-51bc-11eb-9a33-41ebb82d2680.png)