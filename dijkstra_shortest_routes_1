/*
==================================================
CSES - Shortest Routes I
https://cses.fi/problemset/task/1671
==================================================

DESCRIPTION:

There are n cities and m flight connections between them.
Your task is to determine the length of the shortest route
from Syrjala (city 1) to every city.

Each flight is directed (one-way).
It is guaranteed that every city is reachable from city 1.


INPUT:

The first line contains two integers n and m:
    n - number of cities
    m - number of flight connections

The next m lines contain three integers a, b and c:
    a - starting city
    b - destination city
    c - length of the flight

The cities are numbered from 1 to n.


OUTPUT:

Print n integers representing the shortest route lengths
from city 1 to cities 1, 2, ..., n.


CONSTRAINTS:

    1 <= n <= 10^5
    1 <= m <= 2 * 10^5
    1 <= a, b <= n
    1 <= c <= 10^9


EXAMPLE:

Input:
3 4
1 2 6
1 3 2
3 2 3
1 3 4

Output:
0 5 2

==================================================
*/
#include <bits/stdc++.h>
using namespace std;
 
const int MAXN = 1e5 + 7;
 
vector<pair<int, int>> G[MAXN];
long long dist[MAXN];
 
void Dijkstra(int start)
{
    fill(dist, dist + MAXN, 1e18);
    priority_queue<pair<long long, int>> Q;
    Q.push({0, start});
    while (Q.size()) {
        auto [d, v] = Q.top();
        Q.pop();
        if (dist[v] <= -d)
            continue;
        dist[v] = -d;
        for (auto [u, w] : G[v])
            if (dist[u] > dist[v] + w)
                Q.push({-(dist[v] + w), u});
    }
}
 
int main()
{
    ios_base::sync_with_stdio(0);
    cin.tie(0);
 
    int n, m;
    cin >> n >> m;
    for (int i = 0; i < m; ++i) {
        int a, b, c;
        cin >> a >> b >> c;
        G[a].push_back({b, c});
    }
 
    Dijkstra(1);
    for (int i = 1; i <= n; ++i)
        cout << dist[i] << ' ';
    cout << '\n';
    return 0;
}


