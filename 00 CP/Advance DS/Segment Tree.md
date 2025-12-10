

Easy Segment Tree

```cpp
vector<int> tree;
int n;

void build(vector<int> arr){
    n=arr.size();
    tree.resize(2*n);
    copy(arr.begin(),arr.end(),tree.begin()+n);
    for(int v=n-1;v>=1;v--){
                tree[v]=min(tree[2*v],tree[2*v+1]); // change this
    }
}

int query(int l, int r){
    l+=n;
    r+=n;
    int ans=1e9; // change this
        while(l<=r){
        if(l%2==1){
            ans=min(ans,tree[l]); //change this
            l++;
        }
        if(r%2==0){
            ans=min(ans,tree[r]); //change this
            r--;
        }
        l/=2;
        r/=2;
    }
    return ans;
}

void update(int i, int newVal){
    i+=n;
    tree[i]=newVal;
    while(i>1){
        i/=2;
        tree[i]=min(tree[2*i],tree[2*i+1]); //change this
    }
}
```

With lazy propagation for range updates
```cpp
template<typename Node, typename Update>
struct segTree {
    int n;
    vector<Node> tree;
    vector<Update> lazy;
    vi seglen;

    segTree()=default;
    segTree(vl &arr){
        build(arr);
    }

    void build(const vl& arr){
        n=(int)arr.size();
        if(n==0){ tree.clear(); lazy.clear(); seglen.clear(); return;}
        tree.assign(2*n,Node());
        lazy.assign(n,Update::id());
        seglen.assign(2*n,0);
        fo(i,0,n){
            tree[n+i]=Node(arr[i]);
            seglen[n+i]=1;
        }
        fob(v,n-1,1){
            seglen[v]=seglen[2*v]+seglen[2*v+1];
            Node t;Node l=tree[2*v],r=tree[2*v+1];
            t.merge(l,r);
            tree[v]=t;
        }
    }
    void update(int left,int right,const Update& upd){
        if(n==0) return;
        int l=left+n,r=right+n;
        push_to(l);push_to(r);
        int l0=l,r0=r;
        while(l<=r){
            if(l&1) apply_node(l++,upd);
            if(!(r&1)) apply_node(r--,upd);
            l>>=1;r>>=1;
        }
        rebuild(l0);rebuild(r0);
    }

    void update(int id,ll val){
        if(n==0) return;
        int p=id+n;
        push_to(p);
        tree[p]=Node(val);
        rebuild(p);
    }

    Node query(int left,int right){
        if(n==0) return Node();
        int l=left+n,r=right+n;
        push_to(l);push_to(r);

        Node leftNode=Node(),rightNode=Node();
        bool haveL=false,haveR=false;

        while(l<=r){
            if(l&1){
                if(!haveL){ leftNode=tree[l++]; haveL=true;}
                else{ Node t; t.merge(leftNode,tree[l++]); leftNode=t; }
            }
            if(!(r&1)){
                if(!haveR){ rightNode=tree[r--]; haveR=true; }
                else{ Node t; t.merge(tree[r--],rightNode); rightNode=t;}
            }
            l>>=1;r>>=1;
        }

        if(!haveL && !haveR) return Node();
        if(!haveL) return rightNode();
        if(!haveR) return leftNode();
        Node res;res.merge(leftNode,rightNode);
        return res;
    }

    Node get(int id){
        return query(id,id);
    }

private:
    inline void apply_node(int p, const Update& u){
        u.apply(tree[p],seglen[p]);
        if(p<n) lazy[p]=Update::compose(u,lazy[p]);
    }
    inline void push_to(int p){
        if(n==0) return;
        int h=32-__builtin_clz(n);
        fob(s,h,1){
            int i=p>>s;
            if(i<=0 || i>=n) continue;
            if(lazy[i].is_id()) continue;
            apply_node(i<<1,lazy[i]);
            apply_node(i<<1,lazy[i]);
            lazy[i]=Update::id();
        }
    }
    inline void rebuild(int p){
        while(p>1){
            p>>=1;
            Node t;Node l=tree[p<<1],r=tree[p<<1|1];
            t.merge(l,r);
            if(!lazy[p].is_id()){
                Update tag=lazy[p];
                tag.apply(t,seglen[p]);
            }
            tree[p]=t;
        }
    }
};

// Definition
struct Node {
    ll val;
    Node() : val(0) {} //identity
    Node(ll v) : val(v) {}
    void merge(Node &l,Node& r){
        
    }
struct Update {
    Update();                          // identity tag
    static Update id();                // return identity tag
    bool is_id() const;                // is identity?
    Update(ll v);                      // optional: construct from scalar (for point set)
    void apply(Node &nd, int len) const; // apply this tag to a node covering 'len' items
    static Update compose(const Update &newer, const Update &older);
    // must represent: apply( compose(newer, older), x ) == apply(newer, apply(older, x))
};

```
