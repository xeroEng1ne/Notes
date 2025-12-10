

Can be used to find strongly connected components and articulation/bridges

```cpp
const int N=2e5+5;
vector<int> g[N];

int disc[N],low[N],timer=0;

int comp[N],compCount=0;
bool inStack[N];
vector<int> st;

bool isArt[N];
vector<pair<int,int>> bridges;

void dfs(int u){
        disc[u]=low[u]=++timer;
    st.push_back(u);
    inStack[u]=true;

    for(int v : g[u]){
                if(disc[v]==0){
                    dfs(v);
            low[u]=min(low[u],low[v]);
        }
        else if(inStack[v]){
                    low[u]=min(low[u],disc[v]);
                }
    }

    if(low[u]==disc[u]){
        compCount++;
        while(true){
            int v=st.back();st.pop_back();
            inStack[v]=false;
            comp[v]=compCount;
            if(v==u) break;
        }
    }
}

void dfs(int u,int p=-1){
        disc[u]=low[u]=++timer;
    int child=0;

        for(int v : g[u]){
                    if(v==p) continue;

        if(disc[v]==0){
                        dfs(v,u);
            low[u]=min(low[u],low[v]);

            if(low[v]>disc[u]) bridges.push_back({u,v});
            if(p!=-1 && low[v]>=disc[u]) isArt[u]=true;

            child++;
        }
        else{
                        low[u]=min(low[u],disc[v]);
                    }
    }

    if(p==-1 && child>1) isArt[u]=true;
}

```
