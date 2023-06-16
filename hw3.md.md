# 老鼠走迷宮
# 複製自CHATGPT

```python
def solve_maze(maze):
    rows = len(maze)
    cols = len(maze[0])
    start = (0, 0)
    end = (rows - 1, cols - 1)
    visited = set()

    if dfs(maze, start, end, visited):
        print("迷宫有解，路徑如下：")
        print_maze(maze)
    else:
        print("迷宫無解")

def dfs(maze, current, end, visited):
    if current == end:
        return True

    visited.add(current)
    x, y = current
    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]  # 右、左、下、上

    for dx, dy in directions:
        nx = x + dx
        ny = y + dy

        if 0 <= nx < len(maze) and 0 <= ny < len(maze[0]) and maze[nx][ny] == 0 and (nx, ny) not in visited:
            if dfs(maze, (nx, ny), end, visited):
                maze[nx][ny] = 2  # 標記路徑
                return True

    return False

def print_maze(maze):
    for row in maze:
        print(' '.join(str(cell) for cell in row))
```
# 使用示例
```
maze = [
    [0, 1, 0, 0, 0],
    [0, 1, 0, 1, 0],
    [0, 0, 0, 0, 0],
    [0, 1, 1, 1, 0],
    [0, 0, 0, 0, 0]
]

solve_maze(maze)
```
首先，我們定義了一個 solve_maze 函數，它接受一個表示迷宮的二維列表作為輸入。函數中定義了迷宮的起點和終點，以及一個用於記錄已訪問節點的集合。

然後，我們調用 dfs 函數進行深度優先搜索。 dfs 函數採用遞歸的方式進行搜索，以查找從當前節點到達終點的路徑。在每一步中，我們檢查當前節點是否為終點，如果是，則表示找到了一條路徑，返回 True。否則，我們將當前節點添加到已訪問節點的集合中，並遍歷當前節點的相鄰節點。

在遍歷相鄰節點時，我們檢查節點是否在迷宮範圍內，以及是否為可通過的路徑。如果相鄰節點滿足這些條件，並且未被訪問過，我們將遞歸調用 dfs 函數來繼續搜索。如果遞歸調用返回 True，表示找到了一條路徑，我們將當前節點標記為路徑（用數字 2 表示），然後返回 True。

如果在所有相鄰節點的搜索中沒有找到路徑，那麼我們返回 False。

最後，我們在 solve_maze 函數中根據搜索結果打印相應的信息。如果存在路徑，我們打印出迷宮的解決方案，其中路徑用數字 2 表示。如果不存在路徑，則打印提示信息。

使用給定的示例迷宮，代碼將打印出迷宮的解決方案，其中路徑用數字 2 表示。你可以根據需要修改迷宮的表示方式和大小，並觀察代碼的運行結果。