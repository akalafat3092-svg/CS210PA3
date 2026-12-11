1. The [] trap. indexOf uses count and at. Say someone changed it to return index_[name];.
    What would your program do when a user types a name that is not in the network? Be specific
    about what happens to index_.

It would secretly create the person that's not present with int value 0 so the program would treat Zed as vertex 0 so the size would account for Zed when he's not in the network and that's also why we use count and at because they avoid this.

2. Two shortest paths. Kai and Nia have two different shortest paths in the sample network.
   Which one does your program print? Explain why, using what you know about addEdge and
   BFS.

Kai -> Luz -> Milo -> Nia. It's because BFS goes through the neighbors in order, so whoever BFS reaches first was added to the front using addEdge last.

3. BFS or DFS. Why does degrees of separation use BFS and not DFS? Describe a network
   where DFS would print a longer path.

BFS checks through every possible path and calculates the least hops from one person to another while DFS doesn't work here because it's only checking for an existing path. So if there was a network where There was A-B-C, A-D-E-F-G-C, DFS could read the second one instead for A to C but BFS would never give the second path because the shortest path will be detected by it and it will say 2 hops to get from A to C.

4. Big O. With V people and E friendships, what is the Big O of one call to degreesOfSeparation?
   Your load looks up two names in index_ for every FRIENDS line. With P people and F friendships, what is the Big O of load on average? What would it be if every name landed in the
   same bucket?

It takes O(V+E) time. On average loading takes O(F+P) time. If every name collided looking one up could take O(P) time which implies loading would take O(P*P + P*F) time worst case.

5. Double pointers. adj is a Node<int>**. In PA2, choices was a Scene<T>**. What is
   the same about them, and what is different? Why is adj sized to capacity and not to the
   number of friendships?

They're both pointer arrays that use dynamic memory that's their similarity and their difference is that choices points to the scenes while each and every adj[v] points to the first node in v's friends list. The adj list is sized by vertex capacity because they still need one head for all the people that could possibly become friends

6. Your network. Describe your network in two or three sentences. Run all three questions
   on it. What did the program tell you that you did not expect?

My network is full of characters from JoJo's Bizarre Adventure and it forms 4 different friend groups of 12, 1, 1, and 1 people in each group. I didn't expect my network to work off the bat because I kind of just threw them together but when I ran the program and checked the friendships, groups, and suggestions it fit all the criteria so I was happy.

HASH REPORT:
sdsu network:

Names: 17
Buckets: 29
Load factor: 0.586207
Bucket 2: ## Dani Ivan
Bucket 5: ## Ben Eli
Bucket 6: # Gus
Bucket 7: # Omar
Bucket 11: # Kai
Bucket 15: ## Hana Priya
Bucket 16: ### Fatima Jade Nia
Bucket 17: ## Ava Milo
Bucket 21: # Luz
Bucket 26: # Cruz
Bucket 27: # Quinn
Longest chain: 3

my network:

Names: 15
Buckets: 29
Load factor: 0.517241
Bucket 0: ## Jolyne Caesar
Bucket 1: # Jodio
Bucket 2: # Polnareff
Bucket 5: # Diego
Bucket 6: # Jotaro
Bucket 7: # Kakyoin
Bucket 8: # Johnny
Bucket 11: # Jonathan
Bucket 17: # Joseph
Bucket 20: # Josuke
Bucket 23: # Dio
Bucket 24: # Giorno
Bucket 26: # Gappy
Bucket 28: # Gyro
Longest chain: 2

Experiment: Did not finish :(