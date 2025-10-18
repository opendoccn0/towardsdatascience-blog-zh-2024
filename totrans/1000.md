# 最短路径算法：如何使用数据导航和优化

> 原文：[`towardsdatascience.com/shortest-path-algorithms-how-to-use-data-to-navigate-and-optimize-746809d51e8f`](https://towardsdatascience.com/shortest-path-algorithms-how-to-use-data-to-navigate-and-optimize-746809d51e8f)

![图片由 [Unsplash](https://unsplash.com/)+ 在 Unsplash 上提供](../Images/6f861b51b31c488d694759f308a2da6e.png)

图片由 [[Unsplash](https://unsplash.com/)+](https://unsplash.com/photos/top-view-of-unrecognizable-young-couple-with-maps-planning-vacation-trip-holiday-desktop-travel-concept-w98knetr8EA) 在 Unsplash 上提供

你有没有想过你的 GPS 总是能找到去目的地的最快路线？无论从点 A 到点 B 有多少种方式，你的 GPS 都会筛选出所有路线，只给你一条路线——它是如何知道哪条路线是最好的呢？在后台，正在使用像迪杰斯特拉这样的算法进行大量计算，以找到你所在位置和你想去的位置之间的最短路径。虽然有许多不同的算法可以实现这一点，但我想要介绍其中的一些！在这篇文章中，我将探讨一个流行的最短路径算法以及一个更高级的算法，并展示你如何将它们用于你的数据项目或仅仅是为了乐趣！

**迪杰斯特拉算法**

我可以简要地总结一下迪杰斯特拉算法的工作原理，但我强烈建议你先观看 Spanning Tree 的这个 [YouTube 视频](https://www.youtube.com/watch?v=EFg3u_E6eHU&ab_channel=SpanningTree)。

如果你不想看视频，这里有一个要点：

![图片来自维基共享资源](img/05ea7b7892819ec797fc737c38a27919.png)

图片来自 [维基共享资源](https://commons.wikimedia.org/wiki/File:Dijkstra_algorithm_1.svg)

你有一系列点，并想找出它们之间的最短路径。例如，如果你想从点 S 到点 P，最短且唯一的路径是 2 分钟。然而，如果你想从点 P 到点 W，有几种方式可以到达那里。如果你从 P 到 X 到 V 到 W，这次旅行将花费你 16 分钟（路线 1），或者你可以从 P 到 X 到 Y 到 W，这次旅行只需 13 分钟（路线 2）。迪杰斯特拉算法基本上会进行所有这些计算，但规模要大得多。

![图片来自维基共享资源由作者编辑](img/aa85faca6075dce34c52926d0236a4e5.png)

图片来自 [维基共享资源](https://commons.wikimedia.org/wiki/File:Dijkstra_algorithm_1.svg) 由作者编辑

![图片来自维基共享资源由作者编辑](img/63fd3f8f370ead4c80b63a33a6d29593.png)

图片来自 [维基共享资源](https://commons.wikimedia.org/wiki/File:Dijkstra_algorithm_1.svg) 由作者编辑

这在 Python 中看起来会是这样：

首先，创建一个字典，存储每个点、该点可以到达的点以及这些点之间的距离。对于上面的图片，它看起来会是这样：

```py
path = {
'S': {'P':2,'U':3},
'U': {'S':3,'X':1,'V':3},
'P': {'S':2,'X':4,'Q':5},
'X': {'P':4,'U':1,'Q':7,'Y':6,'V':8},
'Q': {'P':5,'X':7,'R':2},
'Y': {'X':6,'R':1,'W':3},
'V': {'U':3,'X':8,'W':4},
'W': {'V':4,'Y':3,'T':5},
'R': {'Q':2,'Y':3,'T':6},
'T': {'R':6,'W':5}
}
```

然后，我们只需要一个函数来遍历这条路径的所有组合。

```py
def dijkstra_example(path, start_vertex, end_vertex):
    max_value = 10**6 #assume all edge weights are smaller than this value
    distances = {vertex: max_value for vertex in graph}
    distances[start_vertex] = 0

    #initialize a priority queue and add the start vertex with distance 0
    priority_queue = [(0, start_vertex)]

    while priority_queue:
        #get the vertex with the smallest distance
        current_distance, current_vertex = heapq.heappop(priority_queue)

        #if the current vertex is the end vertex, return the distance
        if current_vertex == end_vertex:
            return distances[end_vertex]

        #if the distance is greater than the recorded distance, skip it
        if current_distance > distances[current_vertex]:
            continue

        #explore neighbors of the current vertex
        for neighbor, weight in path[current_vertex].items():
            distance = current_distance + weight

            #if a shorter path is found
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(priority_queue, (distance, neighbor))

    return 100  #return 100 if you end vertex isn't reachable
```

该函数将输出两个起始顶点和终止顶点之间的最短路径，你可以使用路径字典中的值来测试它！在更大的规模上，比如有数千个点的字典，使用 Python 立即执行此操作非常有用。

通常，Dijkstra 算法是确定两点之间最短路径的一个可靠的算法。但在选择最短路径问题的算法时，还有一些其他考虑因素。例如，如果你必须处理负权重。负权重一开始可能没有意义，但如果你像开车一样考虑，你可以选择最短路径或成本最低的路径（没有过路费），负权重可能代表某条路径成本的降低。如果你在处理负权重以进行减少或其他类似操作时，你应该考虑贝尔曼-福特算法。

**贝尔曼-福特算法 + 边松弛**

这个算法与 Dijkstra 算法类似，但在处理现实世界问题（数据可能更混乱）时可能更灵活。它基于“边松弛”的原则，这意味着如果从一点到另一点已知路径可以通过一个相邻点得到改善，那么该已知最短路径将被更新。边松弛也存在于 Dijkstra 算法中，但两者之间的主要区别是 Bellman-Ford 可以处理负权重。

![来自维基共享资源](img/3b28f8414362875dd7058fb176152e8b.png)

来自[维基共享资源](https://commons.wikimedia.org/wiki/File:Bellman-Ford_worst-case_example.svg)的图片

你可以使用贝尔曼-福特算法的例子是，如果你正在处理一个物流/供应链问题。公司通常需要在仓库、供应商和店面之间运输货物——每一条路线都有相关的成本，这些成本可能会因为各种因素（权重！）而累积。贝尔曼-福特算法可以帮助从成本角度确定最有效的路线，并找到任何低效或节省成本的机会。

几个需要考虑的事项：

+   每个位置都表示为一个顶点。

+   在某些情况下，路线可能会有折扣，这可以降低运输成本，从而导致负的边权重。

该算法的实现将涉及：

+   从起始位置到其他位置的初始化距离。一开始，我们将所有距离设置为*无穷大*，这样所有节点最初看起来都是不可达的。但这只是为了设置，将在边松弛过程中更新。

+   对 X-1 次的所有边进行松弛，其中 X 是位置的数量。

+   检查是否存在负权重循环。

要可视化这种情况，请看下面的图片：

![作者提供的图片](img/bbc1c7c87efea9dc84da6ac9f6215545.png)

作者提供的图片

而在 Python 中实现类似的功能，代码可能看起来像这样：

```py
Path = {
    'A': {'B': 5, 'C': 2},
    'B': {'C': 1, 'D': 3},
    'C': {'D': 8},
    'D': {'A': 7, 'B': -2}
}
```

```py
def bellman_ford(path, start_vertex):
    #initialize distances from start_vertex to all other vertices as infinity
    max_value = float('inf')
    distances = {vertex: max_value for vertex in path}
    distances[start_vertex] = 0

    #relax all edges |x| - 1 times
    for x in range(len(path) - 1):
        for vertex in path:
            for neighbor, weight in graph[vertex].items():
                if distances[vertex] != max_value and distances[vertex] + weight < distances[neighbor]:
                    distances[neighbor] = distances[vertex] + weight

    #check for negative-weight cycles
    for vertex in path:
        for neighbor, weight in path[vertex].items():
            if distances[vertex] != max_value and distances[vertex] + weight < distances[neighbor]:
                raise ValueError("Graph contains a negative weight cycle")

    return distances

shortest_distances = bellman_ford(graph, 'A')
print(shortest_distances)  #output the shortest distances from 'A' to all other vertices
```

现在我敢打赌您在想“什么是 ValueError？我以为 Bellman-Ford 可以处理负权重？？”您是对的！问题不在于负权重，而在于负权重循环。

+   负权重是具有负值的单个边，可以用来表示正权重图的相反。想象一下，正权重意味着成本更高，而负权重则意味着折扣。

+   当一个起点和终点相同的路径具有负权重之和时，会发生负权重循环。这基本上意味着每次您从起点到终点时，都会无限期地继续降低成本，因此代码将无限循环以使成本尽可能小。这应该会引发错误！

如您所见，这些内容可能会变得相当复杂，但如果您遇到这样的错误，这很可能是数据输入错误，可以轻松修复。

**项目想法**

现在您已经了解了这些算法的工作原理，我鼓励您使用它们来制作一些有趣的项目！以下是一些您可以添加到您的数据科学作品集的示例。

**最优配送路线规划器**

您将构建一个应用程序来寻找城市内的最优配送路线，以最小化行驶距离。您可以在[OpenStreetMap](https://www.openstreetmap.org/#map=5/38.007/-95.844)上找到数据，并在[Streamlit](https://streamlit.io/)上托管应用程序。在您的地图上识别配送点，并在您的数据中标记这些节点。然后您可以使用 Dijkstra 算法找到每条路径之间的最短路径——或者您可以从一个起点开始并从那里使用该算法。

**航班价格优化工具**

您可以构建一个工具来查找城市之间的最便宜航班，您还可以通过考虑直达航班和有中转的航班以及价格变化的可能性来增加复杂性（这可以表示正负权重）。数据可以从[Skyscanner](https://www.skyscanner.com/)等来源获取，而[Streamlit](https://streamlit.io/)再次是一个托管应用程序的绝佳选择。Bellman-Ford 算法可以根据几个不同的特征找到最优路线——这可以是一个很有用的工具，同时也是一个很好的展示在您的作品集中的工具！

**结论**

我希望阅读这篇文章能让您更好地了解最短路径算法的工作原理，并激发您在下一个项目中使用其中之一。这些算法有无数有趣的用例，我也很享受为这篇文章阅读更多关于它们的内容。

感谢您的阅读！
