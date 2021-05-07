```
/* 유향그래프에서의 간선종류 */
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class DFS_Spaning_Tree {

	static int N, counter, discovered[], finished[];
	static List<Edge> adj[];
	
	public static void main(String[] args) {
		
		discovered = new int[N+1];
		finished = new int[N+1];
		
		Arrays.fill(discovered, -1);
		
		adj = new ArrayList[N+1];
		counter = 0;
		dfs(0);
	}
	
	static void dfs(int here) {
		discovered[here] = ++counter; // 발견 순번 저장
		
		// 인접 정점 탐색
		for (Edge there : adj[here]) {
			
			//아직 방문한 적이 없다면 방문
			if (discovered[there.v] == -1) {
				System.out.println("Tree Edge");
				dfs(there.v);
				
			// 만약 there가 here 보다 늦게 발견되었다면 there는 here의 자손 (순방향 노드)
			} else if (discovered[here]  < discovered[there.v]) {
				System.out.println("Forward Edge");
			
			// 탐색이 종료되지 않은 상황에서 there가 here 보다 먼저 발견되었다면 
                        // there는 here의 선조(역방향 노드)
			} else if (finished[there.v] == 0) {
				System.out.println("Backword Edge");
			
			// 나머지는 다 교차 간선
			} else {
				System.out.println("Cross Edge");
			}
		}
		
		finished[here] = 1;
	}

}

/* 무향그래프에서의 절단점 찾기 */
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class DFS_Spaning_Tree2 {

	static int N, counter, discovered[];
	static boolean isCutVertex[];
	static List<Edge> adj[];
	
	public static void main(String[] args) {
		
		discovered = new int[N+1];
		isCutVertex = new boolean[N+1];
		
		Arrays.fill(discovered, -1);
		
		adj = new ArrayList[N+1];
		counter = 0;
		int ret = findCutVertex(0, true);
		System.out.println(ret);
	}
	
	// here를 루트로 하는 서브트리에 있는 절단점을 찾는다.
	// 반환 값은 해당 서브트리에서 역방향 간선으로 갈 수 있는 정점 중 가장 일찍 반견된 정점의 발견 시점.
	// 처음 호출될 때는 isRoot = true로 둔다.
	static int findCutVertex(int here, boolean isRoot) {
		int ret = discovered[here] = counter++; // 발견 순번 저장
		
		//루트인 경우의 절단점 판정을 윈해 자손 서브트리의 갯수를 센다.
		int children = 0;

		// 인접 정점 탐색
		for (Edge there : adj[here]) {
			
			//아직 방문한 적이 없다면 방문
			if (discovered[there.v] == -1) {
				++children;
				
				//이 서브트리에서 갈 수 있는 가장 높은 정점의 번호
				int subtree = findCutVertex(there.v, false);
				
				// 루트가 아니고 발견 노드가 자기 이하에 있다면 현재 위치는 절단점!
                                // 더 위로 연결되어 있으면 (역방향 간선 존재) 절단점 아님
				if (!isRoot && subtree >= discovered[here]) isCutVertex[here] = true;
				
				ret = Math.min(ret, subtree);
			} else {
				ret = Math.min(ret, discovered[there]);
			}
			
		}
		
		// 루트인 경우 절단점 판정은 서브트리의 개수로 한다.
		if(isRoot && children >= 2) isCutVertex[here] = true;
		
		return ret;
	}

}


```