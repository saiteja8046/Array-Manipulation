#include <stdio.h>
#define MAXN 100005
long long tree[4 * MAXN]; 
long long arr[MAXN];
int N, Q;
void build(int node, int start, int end) {
    if (start == end) {
        tree[node] = arr[start];
    } else {
        int mid = (start + end) / 2;
        build(2 * node, start, mid);
        build(2 * node + 1, mid + 1, end);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }
}
void update(int node, int start, int end, int idx, long long value) {
    if (start == end) {
        arr[idx] = value;
        tree[node] = value;
    } else {
        int mid = (start + end) / 2;
        if (idx <= mid)
            update(2 * node, start, mid, idx, value);
        else
            update(2 * node + 1, mid + 1, end, idx, value);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }
}
long long query(int node, int start, int end, int l, int r) {
    if (r < start || end < l) {
        return 0;
    }
    if (l <= start && end <= r) {
        return tree[node];
    }
    int mid = (start + end) / 2;
    long long p1 = query(2 * node, start, mid, l, r);
    long long p2 = query(2 * node + 1, mid + 1, end, l, r);
    return p1 + p2;
}

int main() {
    scanf("%d %d", &N, &Q);
    for (int i = 1; i <= N; i++) {
        scanf("%lld", &arr[i]);
    }

    build(1, 1, N); 
    for (int i = 0; i < Q; i++) {
        char type[10];
        int a, b;
        scanf("%s %d %d", type, &a, &b);
        if (type[0] == 's') {
            printf("%lld\n", query(1, 1, N, a, b));
        } else if (type[0] == 'u') {
            update(1, 1, N, a, b);
        }
    }

    return 0;
}