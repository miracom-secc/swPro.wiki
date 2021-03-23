
/* 전처리  1 */
	static void dfs(int here, int depth) {
	    visited[here] = true;
	    depths[here] = depth;
	    
	    for (int a=0; a<adjList[here].size(); a++) {
	    	int there = adjList[here].get(a);
	        if (visited[there]) continue;
	        
	        parent[there][0] = here; //뿌리에 달려있는 노드의 부모는 호출한 정점
	        dfs(there, depth + 1);
	    }
	}
	
	/* 전처리  2 */
	static void fillParent() {
	    for (int j = 1; j < 21; j++) {
	        for (int i = 1; i <= N; i++) {
	        	// 2^j 노드 = 2^(J-1)노드의 부모(j-1)
	        	parent[i][j] = parent[parent[i][j - 1]][j - 1];
	        }
	    }
	}

	/* LCA */
	static int lca(int x, int y) {
	    // y를 더 깊은 depth에 있는 값으로 고정
		if (depths[x] > depths[y]) {
	    	// y를 더 큰값으로 치환
	    	int temp = y;
	    	y = x;
	    	x = temp;
	    }
	    
	    // 같은 depth에서 시작하기 위해 같은 depth로 올려준다
	    for (int i = 20; i >= 0; i--) {
	        // (1 << i) => 비트마스크 : 1을 왼쪽으로 쉬프트 2의 N승 표현
	    	if (depths[y] - depths[x] >= (1 << i)) 
	            y = parent[y][i];
	    }
	    
	    // 부모가 같을 경우 x가부 부모
	    if (x == y) return x;
	    
	    //공통부모 찾기
	    for (int i = 20; i >= 0; i--) {
	        if (parent[x][i] != parent[y][i]) {
	            x = parent[x][i];
	            y = parent[y][i];
	        }
	    }
	    
	    return parent[x][0];
	}`

`