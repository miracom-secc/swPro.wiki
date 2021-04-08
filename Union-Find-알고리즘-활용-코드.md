```
/*  초기화 */
for (int i=1; i<=N; i++) {
     parent[i] = i;
     rank[i] = 0;
}


/*  Find */
static int find(int x) {
    if (x == parent[x]) return x;

// return parent[u] = find(parent[x])에서 return find(parent[x])로 쓴다면 압축되지 않은 유니온 파인드가 된다    
// 경로압축 : find하면서 만난 모든값의 부모 노드를 root로 만든다.         
    return parent[x] = find(parent[x]);
}


/*  union */
static void union2(int u, int v) {
    u = find(u);
    v = find(v);

    if (u != v) {
       parent[u] = v;
    }
}


/*  union 최적화 */
static void union(int u, int v) {
    u = find(u);
    v = find(v);

    // 이미 같은 트리에 있으면 합치지 않는다.
    if (u == v) return;
    
    // 항상 높이가 더 낮은 트리를 높은 트리 밑에 넣는다.
    if (rank[u] < rank[v]) {
      parent[u] = v; //u의 P를 v로 변경
    } else {
      parent[v] = u;  //v의 P를 u로 변경

      if(rank[u] == rank[v]) rank[u]++;
    }
}


	
```