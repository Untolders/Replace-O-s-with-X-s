You are given a grid[][] of size n*m, where every element is either 'O' or 'X'. You have to replace all 'O' or a group of 'O' with 'X' that are surrounded by 'X'.

A 'O' (or a set of 'O') is considered to be surrounded by 'X' if there are 'X' at locations just below, just above, just left and just right of it.

Examples:
```
Input: 
grid[][] = [['X', 'X', 'X', 'X'], 
          ['X', 'O', 'X', 'X'], 
          ['X', 'O', 'O', 'X'], 
          ['X', 'O', 'X', 'X'], 
          ['X', 'X', 'O', 'O']]
Output: 
[['X', 'X', 'X', 'X'], 
['X', 'X', 'X', 'X'], 
['X', 'X', 'X', 'X'], 
['X', 'X', 'X', 'X'], 
['X', 'X', 'O', 'O']]
Explanation: We only changed those 'O' that are surrounded by 'X'
```
```
Input: 
grid[][] = [['X', 'O', 'X', 'X'], 
          ['X', 'O', 'X', 'X'], 
          ['X', 'O', 'O', 'X'], 
          ['X', 'O', 'X', 'X'], 
          ['X', 'X', 'O', 'O']]
Output: 
[['X', 'O', 'X', 'X'], 
['X', 'O', 'X', 'X'], 
['X', 'O', 'O', 'X'], 
['X', 'O', 'X', 'X'], 
['X', 'X', 'O', 'O']]
Explanation: There's no 'O' that's surround by 'X'.
```
```
Input: 
grid[][] = [['X', 'X', 'X'], 
          ['X', 'O', 'X'], 
          ['X', 'X', 'X']]
Output: 
[['X', 'X', 'X'], 
['X', 'X', 'X'], 
['X', 'X', 'X']]
Explanation: There's only one 'O' that's surround by 'X'.
```
Constraints:
1 ≤ grid.size() ≤ 100
1 ≤ grid[0].size() ≤ 100

```cpp
class Solution {
  public:
  void dfs(vector<vector<char>>&grid, vector<vector<bool>>&vis,
    int r, int c){
        
        int n=grid.size();
        int m=grid[0].size();
        
        if(r<0 || c<0 || r>=n || c>=m)return;
        if(grid[r][c]=='X' || vis[r][c]==true)return;
        
        //grid[r][c]='X';
        vis[r][c]=true;
        
        dfs(grid, vis, r-1, c);
        dfs(grid, vis, r+1, c);
        dfs(grid, vis, r, c-1);
        dfs(grid, vis, r, c+1);
        
        
    }
  
    void fill(vector<vector<char>>& grid) {
        // Code here
        int n=grid.size();
        int m=grid[0].size();
        
        vector<vector<bool>>vis(n, vector<bool>(m,false));
        
        
        
        for(int i=0;i<m;i++){
            if(grid[0][i]=='O' and vis[0][i]==false){
                dfs(grid, vis, 0, i);
            }
        }
        
        for(int i=0;i<m;i++){
            if(grid[n-1][i]=='O' and vis[n-1][i]==false){
                dfs(grid, vis, n-1, i);
            }
        }
        
        for(int i=1;i<n-1;i++){
            if(grid[i][0]=='O' and vis[i][0]==false){
                dfs(grid, vis, i, 0);
            }
        }
        
        for(int i=1;i<n-1;i++){
            if(grid[i][m-1]=='O' and vis[i][m-1]==false){
                dfs(grid, vis, i, m-1);
            }
        }
        
        for (int i = 0; i < n; i++) {
          for (int j = 0; j < m; j++) {
            if (grid[i][j] == 'O' && !vis[i][j])
                grid[i][j] = 'X';
          }
       }
    }
};
```

