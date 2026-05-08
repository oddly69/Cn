# DAA Practical C Codes

Each program below takes user input. Copy one code block at a time into a `.c` file and compile it.

Compile:

```bash
gcc program.c -o program
./program
```

## 1. Selection Sort

Time Complexity: Best, Average, Worst = O(n^2)  
Space Complexity: O(1)

```c
#include <stdio.h>

int main() {
    int n, i, j, min, temp;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    int a[n];
    printf("Enter elements: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    for (i = 0; i < n - 1; i++) {
        min = i;
        for (j = i + 1; j < n; j++) {
            if (a[j] < a[min]) {
                min = j;
            }
        }
        temp = a[i];
        a[i] = a[min];
        a[min] = temp;
    }

    printf("Sorted array: ");
    for (i = 0; i < n; i++) {
        printf("%d ", a[i]);
    }

    printf("\nTime Complexity: O(n^2)\n");
    return 0;
}
```

## 2. Merge Sort

Time Complexity: Best, Average, Worst = O(n log n)  
Space Complexity: O(n)

```c
#include <stdio.h>

void merge(int a[], int low, int mid, int high) {
    int i = low, j = mid + 1, k = 0;
    int temp[100];

    while (i <= mid && j <= high) {
        if (a[i] <= a[j]) {
            temp[k++] = a[i++];
        } else {
            temp[k++] = a[j++];
        }
    }

    while (i <= mid) {
        temp[k++] = a[i++];
    }

    while (j <= high) {
        temp[k++] = a[j++];
    }

    for (i = low, k = 0; i <= high; i++, k++) {
        a[i] = temp[k];
    }
}

void mergeSort(int a[], int low, int high) {
    if (low < high) {
        int mid = (low + high) / 2;
        mergeSort(a, low, mid);
        mergeSort(a, mid + 1, high);
        merge(a, low, mid, high);
    }
}

int main() {
    int n, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    int a[n];
    printf("Enter elements: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    mergeSort(a, 0, n - 1);

    printf("Sorted array: ");
    for (i = 0; i < n; i++) {
        printf("%d ", a[i]);
    }

    printf("\nTime Complexity: O(n log n)\n");
    return 0;
}
```

## 3. Quick Sort

Time Complexity: Best/Average = O(n log n), Worst = O(n^2)  
Space Complexity: O(log n)

```c
#include <stdio.h>

int partition(int a[], int low, int high) {
    int pivot = a[high];
    int i = low - 1;
    int j, temp;

    for (j = low; j < high; j++) {
        if (a[j] <= pivot) {
            i++;
            temp = a[i];
            a[i] = a[j];
            a[j] = temp;
        }
    }

    temp = a[i + 1];
    a[i + 1] = a[high];
    a[high] = temp;

    return i + 1;
}

void quickSort(int a[], int low, int high) {
    if (low < high) {
        int p = partition(a, low, high);
        quickSort(a, low, p - 1);
        quickSort(a, p + 1, high);
    }
}

int main() {
    int n, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    int a[n];
    printf("Enter elements: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    quickSort(a, 0, n - 1);

    printf("Sorted array: ");
    for (i = 0; i < n; i++) {
        printf("%d ", a[i]);
    }

    printf("\nAverage Time Complexity: O(n log n)\n");
    printf("Worst Time Complexity: O(n^2)\n");
    return 0;
}
```

## 4. Fractional Knapsack

Time Complexity: O(n^2) using simple sorting  
Space Complexity: O(1)

```c
#include <stdio.h>

int main() {
    int n, i, j;
    float capacity, profit[20], weight[20], ratio[20];
    float totalProfit = 0.0, temp;

    printf("Enter number of items: ");
    scanf("%d", &n);

    printf("Enter profit and weight of each item:\n");
    for (i = 0; i < n; i++) {
        scanf("%f %f", &profit[i], &weight[i]);
        ratio[i] = profit[i] / weight[i];
    }

    printf("Enter knapsack capacity: ");
    scanf("%f", &capacity);

    for (i = 0; i < n - 1; i++) {
        for (j = i + 1; j < n; j++) {
            if (ratio[i] < ratio[j]) {
                temp = ratio[i]; ratio[i] = ratio[j]; ratio[j] = temp;
                temp = profit[i]; profit[i] = profit[j]; profit[j] = temp;
                temp = weight[i]; weight[i] = weight[j]; weight[j] = temp;
            }
        }
    }

    for (i = 0; i < n; i++) {
        if (capacity >= weight[i]) {
            totalProfit += profit[i];
            capacity -= weight[i];
        } else {
            totalProfit += ratio[i] * capacity;
            break;
        }
    }

    printf("Maximum profit = %.2f\n", totalProfit);
    printf("Time Complexity: O(n^2)\n");
    return 0;
}
```

## 5. Kruskal's Algorithm

Time Complexity: O(E log E) normally, O(E^2) here due to simple sorting  
Space Complexity: O(V)

```c
#include <stdio.h>

struct Edge {
    int u, v, w;
};

int parent[20];

int find(int x) {
    while (parent[x] != x) {
        x = parent[x];
    }
    return x;
}

void unite(int a, int b) {
    int rootA = find(a);
    int rootB = find(b);
    parent[rootA] = rootB;
}

int main() {
    int vertices, edges, i, j, count = 0, minCost = 0;
    struct Edge e[50], temp;

    printf("Enter number of vertices: ");
    scanf("%d", &vertices);

    printf("Enter number of edges: ");
    scanf("%d", &edges);

    printf("Enter edges as: source destination weight\n");
    for (i = 0; i < edges; i++) {
        scanf("%d %d %d", &e[i].u, &e[i].v, &e[i].w);
    }

    for (i = 0; i < vertices; i++) {
        parent[i] = i;
    }

    for (i = 0; i < edges - 1; i++) {
        for (j = i + 1; j < edges; j++) {
            if (e[i].w > e[j].w) {
                temp = e[i];
                e[i] = e[j];
                e[j] = temp;
            }
        }
    }

    printf("Edges in Minimum Spanning Tree:\n");
    for (i = 0; i < edges && count < vertices - 1; i++) {
        if (find(e[i].u) != find(e[i].v)) {
            printf("%d - %d : %d\n", e[i].u, e[i].v, e[i].w);
            minCost += e[i].w;
            unite(e[i].u, e[i].v);
            count++;
        }
    }

    printf("Minimum cost = %d\n", minCost);
    printf("Time Complexity: O(E^2) with simple sorting\n");
    return 0;
}
```

## 6. Floyd Warshall Algorithm

Time Complexity: O(n^3)  
Space Complexity: O(n^2)

```c
#include <stdio.h>

#define INF 99999

int main() {
    int n, i, j, k;

    printf("Enter number of vertices: ");
    scanf("%d", &n);

    int dist[n][n];

    printf("Enter adjacency matrix, use 99999 for infinity:\n");
    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++) {
            scanf("%d", &dist[i][j]);
        }
    }

    for (k = 0; k < n; k++) {
        for (i = 0; i < n; i++) {
            for (j = 0; j < n; j++) {
                if (dist[i][k] + dist[k][j] < dist[i][j]) {
                    dist[i][j] = dist[i][k] + dist[k][j];
                }
            }
        }
    }

    printf("Shortest distance matrix:\n");
    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++) {
            if (dist[i][j] == INF) {
                printf("INF ");
            } else {
                printf("%d ", dist[i][j]);
            }
        }
        printf("\n");
    }

    printf("Time Complexity: O(n^3)\n");
    return 0;
}
```

## 7. Longest Common Subsequence

Time Complexity: O(mn)  
Space Complexity: O(mn)

```c
#include <stdio.h>
#include <string.h>

int max(int a, int b) {
    return a > b ? a : b;
}

int main() {
    char x[100], y[100];
    int dp[100][100];
    int i, j, m, n;

    printf("Enter first string: ");
    scanf("%s", x);

    printf("Enter second string: ");
    scanf("%s", y);

    m = strlen(x);
    n = strlen(y);

    for (i = 0; i <= m; i++) {
        for (j = 0; j <= n; j++) {
            if (i == 0 || j == 0) {
                dp[i][j] = 0;
            } else if (x[i - 1] == y[j - 1]) {
                dp[i][j] = 1 + dp[i - 1][j - 1];
            } else {
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    printf("Length of LCS = %d\n", dp[m][n]);

    printf("Time Complexity: O(mn)\n");
    return 0;
}
```

## 8. 8-Queen Problem Using Backtracking

Time Complexity: O(n!)  
Space Complexity: O(n)

```c
#include <stdio.h>
#include <stdlib.h>

#define N 8

int board[N][N];

int isSafe(int row, int col) {
    int i, j;

    for (i = 0; i < col; i++) {
        if (board[row][i]) {
            return 0;
        }
    }

    for (i = row, j = col; i >= 0 && j >= 0; i--, j--) {
        if (board[i][j]) {
            return 0;
        }
    }

    for (i = row, j = col; i < N && j >= 0; i++, j--) {
        if (board[i][j]) {
            return 0;
        }
    }

    return 1;
}

int solve(int col) {
    int i;

    if (col == N) {
        return 1;
    }

    for (i = 0; i < N; i++) {
        if (isSafe(i, col)) {
            board[i][col] = 1;
            if (solve(col + 1)) {
                return 1;
            }
            board[i][col] = 0;
        }
    }

    return 0;
}

int main() {
    int i, j;

    if (solve(0)) {
        printf("One solution for 8-Queen problem:\n");
        for (i = 0; i < N; i++) {
            for (j = 0; j < N; j++) {
                printf("%c ", board[i][j] ? 'Q' : '.');
            }
            printf("\n");
        }
    } else {
        printf("No solution found.\n");
    }

    printf("Time Complexity: O(n!)\n");
    return 0;
}
```

## 9. Sum of Subsets Using Backtracking

Time Complexity: O(2^n)  
Space Complexity: O(n)

```c
#include <stdio.h>

int n, target;
int set[20], subset[20];

void findSubset(int index, int currentSum) {
    int i;

    if (currentSum == target) {
        printf("Subset: ");
        for (i = 0; i < index; i++) {
            if (subset[i]) {
                printf("%d ", set[i]);
            }
        }
        printf("\n");
        return;
    }

    if (index == n || currentSum > target) {
        return;
    }

    subset[index] = 1;
    findSubset(index + 1, currentSum + set[index]);

    subset[index] = 0;
    findSubset(index + 1, currentSum);
}

int main() {
    int i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    printf("Enter elements: ");
    for (i = 0; i < n; i++) {
        scanf("%d", &set[i]);
    }

    printf("Enter target sum: ");
    scanf("%d", &target);

    printf("Subsets with required sum:\n");
    findSubset(0, 0);

    printf("Time Complexity: O(2^n)\n");
    return 0;
}
```

## 10. 15-Puzzle Using Branch and Bound

This is a simple branch and bound version for a 4 x 4 puzzle. Use `0` for the blank space.

Time Complexity: Exponential in worst case  
Space Complexity: Exponential in worst case

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define N 4
#define MAX 10000

struct Node {
    int mat[N][N];
    int x, y;
    int level;
    int cost;
    struct Node *parent;
};

struct Node *queue[MAX];
int qSize = 0;

int goal[N][N] = {
    {1, 2, 3, 4},
    {5, 6, 7, 8},
    {9, 10, 11, 12},
    {13, 14, 15, 0}
};

int rowMove[] = {1, 0, -1, 0};
int colMove[] = {0, -1, 0, 1};

int isSafe(int x, int y) {
    return x >= 0 && x < N && y >= 0 && y < N;
}

int calculateCost(int mat[N][N]) {
    int i, j, count = 0;

    for (i = 0; i < N; i++) {
        for (j = 0; j < N; j++) {
            if (mat[i][j] != 0 && mat[i][j] != goal[i][j]) {
                count++;
            }
        }
    }

    return count;
}

struct Node *newNode(int mat[N][N], int x, int y, int newX, int newY,
                     int level, struct Node *parent) {
    int i, j, temp;
    struct Node *node = (struct Node *)malloc(sizeof(struct Node));

    for (i = 0; i < N; i++) {
        for (j = 0; j < N; j++) {
            node->mat[i][j] = mat[i][j];
        }
    }

    temp = node->mat[x][y];
    node->mat[x][y] = node->mat[newX][newY];
    node->mat[newX][newY] = temp;

    node->x = newX;
    node->y = newY;
    node->level = level;
    node->cost = calculateCost(node->mat);
    node->parent = parent;

    return node;
}

void insertQueue(struct Node *node) {
    if (qSize < MAX) {
        queue[qSize++] = node;
    }
}

struct Node *deleteMin() {
    int i, minIndex = 0;
    struct Node *temp;

    for (i = 1; i < qSize; i++) {
        if (queue[i]->cost + queue[i]->level <
            queue[minIndex]->cost + queue[minIndex]->level) {
            minIndex = i;
        }
    }

    temp = queue[minIndex];
    queue[minIndex] = queue[qSize - 1];
    qSize--;

    return temp;
}

void printMatrix(int mat[N][N]) {
    int i, j;

    for (i = 0; i < N; i++) {
        for (j = 0; j < N; j++) {
            printf("%2d ", mat[i][j]);
        }
        printf("\n");
    }
    printf("\n");
}

void printPath(struct Node *root) {
    if (root == NULL) {
        return;
    }

    printPath(root->parent);
    printMatrix(root->mat);
}

void solve(int initial[N][N], int x, int y) {
    int i, newX, newY;
    struct Node *root = newNode(initial, x, y, x, y, 0, NULL);
    insertQueue(root);

    while (qSize > 0) {
        struct Node *min = deleteMin();

        if (min->cost == 0) {
            printf("Solution path:\n");
            printPath(min);
            printf("Total moves = %d\n", min->level);
            return;
        }

        for (i = 0; i < 4; i++) {
            newX = min->x + rowMove[i];
            newY = min->y + colMove[i];

            if (isSafe(newX, newY)) {
                struct Node *child = newNode(min->mat, min->x, min->y,
                                             newX, newY, min->level + 1, min);
                insertQueue(child);
            }
        }
    }

    printf("Solution not found within queue limit.\n");
}

int main() {
    int initial[N][N];
    int i, j, x = 0, y = 0;

    printf("Enter 4x4 initial puzzle matrix, use 0 for blank:\n");
    for (i = 0; i < N; i++) {
        for (j = 0; j < N; j++) {
            scanf("%d", &initial[i][j]);
            if (initial[i][j] == 0) {
                x = i;
                y = j;
            }
        }
    }

    solve(initial, x, y);

    printf("Worst Case Time Complexity: Exponential\n");
    return 0;
}
```

