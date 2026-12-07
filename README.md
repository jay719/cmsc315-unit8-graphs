# Unit 8 Discussion: Breadth-First Search (BFS)

## Overview

This assignment explores graph traversal using Breadth-First Search (BFS).

## Learning Objectives

- Represent graphs using adjacency lists
- Implement BFS
- Use queues in graph traversal
- Analyze graph traversal behavior

## Requirements

1. Create a graph.
2. Perform BFS traversal.
3. Add nodes or edges.
4. Demonstrate edge cases.
5. Analyze BFS behavior.
6. Create a real-world graph example.

## Discussion Board Reflection

After completing the programming assignment, add this reflection to your initial discussion post in LEO.

Your reflection should be approximately 150–200 words and address the following questions:

1. What concepts or skills did you learn while completing this assignment?

I've worked with queues before, but using one to traverse a graph was a different application of the concept. I created a software dependency graph using an adjacency list and used a deque to explore the components in order. Seeing BFS visit the closest dependencies before moving deeper helped me understand how the queue controls traversal.

2. What challenges did you encounter, and how did you overcome them?

The main thing I had to pay attention to was preventing duplicate visits. Several components shared dependencies, so adding every neighbor without checking could cause repeated processing. I used a visited set to track components as they entered the queue. I also tested missing starting nodes, empty graphs, and disconnected components to make sure the traversal handled those situations correctly.

3. Compare BFS and DFS conceptually and describe real-world applications and use cases.

BFS uses a queue to explore nearby nodes first, while DFS uses a stack or recursion to follow one path before backtracking. BFS would be useful for finding the shortest path in an unweighted graph or identifying nearby software dependencies. DFS would make more sense for exploring deeper dependency chains or detecting cycles. Both can traverse the same graph, but the order they visit nodes makes each useful for different problems.