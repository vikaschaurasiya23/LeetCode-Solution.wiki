`class Solution {`
`public:`
    `vector<int> findSmallestSetOfVertices(int*  n, vector<vector<int>>& edges) {`
        `map<int,int>mp;`
        `for(int i=0;i<edges.size();i++)`
        `{`
            `mp[edges[i][1]]=1;`
        `}`
        `vector<int>res;`
        `for(int i=0;i<n;i++)`
        `{`
           `if(!mp[i])`
           `{`
                `res.push_back(i);                `
           `}`
        `}`
        `return res;`
    `}`
`};`