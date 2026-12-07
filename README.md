"""
===========================================================
UNIT 8 DISCUSSION: BREADTH-FIRST SEARCH (BFS)
===========================================================

STUDENT INSTRUCTIONS:

This assignment is designed to help you understand how graphs
are traversed using Breadth-First Search (BFS) and how this
applies to real-world systems (e.g., networks, routes,
social connections).

===========================================================
"""

from collections import deque


def bfs(graph, start):
"""
TODO (Student):
Implement Breadth-First Search (BFS).

    Requirements:
    - Use a queue to manage traversal order.
    - Track visited nodes to prevent revisiting nodes.
    - Visit nodes level by level.
    - Return the order in which nodes were visited.

    Add comments explaining:
    - Why a queue is used.
    - Why neighbors are added to the queue.
    - How BFS differs from depth-first traversal.
    """

    if start not in graph:
        return []

    visited = {start}
    queue = deque([start])
    traversal = []

    # A queue processes nodes in the order they are discovered.
    # Unlike DFS, BFS explores nearby nodes before going deeper.
    while queue:
        current = queue.popleft()
        traversal.append(current)

        # Add unvisited neighbors so they can be explored next.
        for neighbor in graph[current]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return traversal


def main():
print("=== UNIT 8: BREADTH-FIRST SEARCH ===")

    # ===============================
    # TODO (Student): CREATE A GRAPH
    # ===============================
    #
    # Requirements:
    # 1. Create a graph using an adjacency list.
    # 2. Include at least 6 nodes.
    # 3. Include multiple connections between nodes.
    # 4. Clearly display the graph structure.
    # 5. Use comments to explain what the nodes and edges represent.

    print("\n=== GRAPH STRUCTURE ===")

    # Each node represents an application component.
    # Each connection represents a dependency between components.
    graph = {
        "Frontend": ["API", "Auth"],
        "API": ["Database", "Cache"],
        "Auth": ["Database"],
        "Database": ["Logger"],
        "Cache": ["Logger"],
        "Logger": []
    }

    for component, dependencies in graph.items():
        print(f"{component}: {dependencies}")

    # ===============================
    # TODO (Student): BFS TRAVERSAL
    # ===============================
    #
    # Requirements:
    # 1. Select a starting node.
    # 2. Perform BFS traversal.
    # 3. Display the traversal order.
    # 4. Use comments to explain how BFS visits nodes level by level.
    # 5. Add at least one additional node or edge
    #    and demonstrate the updated traversal.

    print("\n=== BFS TRAVERSAL ===")

    start = "Frontend"

    # BFS visits Frontend first, then its immediate dependencies.
    # It continues through each level before exploring deeper nodes.
    print("Starting node:", start)
    print("Original BFS:", bfs(graph, start))

    # Add a new dependency and run BFS again.
    graph["API"].append("Analytics")
    graph["Analytics"] = []

    print("\nAdded Analytics as a dependency of API.")
    print("Updated BFS:", bfs(graph, start))

    # ===============================
    # TODO (Student): EDGE CASES
    # ===============================
    #
    # Demonstrate at least two edge cases.
    #
    # Example ideas:
    # - Start from a different node
    # - Use a disconnected graph
    # - Handle a missing start node safely
    # - Graph containing only one node
    # - Empty graph
    #
    # Explain what happens in each case.

    print("\n=== EDGE CASE TESTS ===")

    # A missing starting component returns an empty traversal.
    print("Missing start node:", bfs(graph, "Payments"))

    # An empty graph has no nodes to visit.
    print("Empty graph:", bfs({}, "Frontend"))

    # A single component has no other dependencies to explore.
    print("Single node:", bfs({"Frontend": []}, "Frontend"))

    # Starting from another component only visits its dependencies.
    print("Starting from Auth:", bfs(graph, "Auth"))

    # An isolated component is not reachable from Frontend.
    graph["Notifications"] = []
    print("Disconnected node:", bfs(graph, "Notifications"))


if __name__ == "__main__":
main()