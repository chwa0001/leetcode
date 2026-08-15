two pointers, hashmaps, recursion with memoization, trees, dynamic programming

sort List[List(int)]
logs.sort(key=lambda x: x[0])

python
from collection import deque
import heapq

hours += math.ceil(pile / k)
hours += (pile + k - 1) // k

find all prime under 1 to n
```
def sieve(n):
    is_prime = [True] * (n + 1)

    is_prime[0] = False
    is_prime[1] = False

    for x in range(2, int(n ** 0.5) + 1):
        if is_prime[x]:
            for multiple in range(x * x, n + 1, x):
                is_prime[multiple] = False

    return is_prime
```

check connectivity: all node visited once

range(start, stop, step)

strs = ["favour","flow","flightattendant"]
strs.sort() # it will sort by alphabetic characters across strings 
strs = ["favour","flightattendant","flow"]

minimum time travel DAG use min heapq with current time and node index
visited node using time should be accumulated current time plus weight which is the time on the current edge(current_time + w) **min-heap Dijkstra**.
k is index of starting node
heap = [(0,k)]
heapq.heappop(heap)
heapq.heappush(heap,(current_time + w,v))

DAG weighted graph use graph = defaultdict(list)
graph = {
u:[(v,w)]
}

`nonlocal` lets an **inner function modify a variable from its nearest enclosing function scope**.

Example:

```
def outer():
    count = 0

    def inner():
        nonlocal count
        count += 1
        return count

    print(inner())  # 1
    print(inner())  # 2
    print(inner())  # 3

outer()
```