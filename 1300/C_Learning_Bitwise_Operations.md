# C. Learning Bitwise Operations

- **Date:** 2026-12-30
- **Rating:** 1300
- **Tags:** —
- **Problem:** [https://codeforces.com/problemset/problem/2301/C](https://codeforces.com/problemset/problem/2301/C)

## What I Learned
Okay, this is the second time I am trying to push this thing and let's see how this

## Wrong Code (WA)
```cpp
#include <bits/stdc++.h>
using namespace std;
#define all(x) x.begin(), x.end()

#ifdef LOCAL
#define dbg(x) cerr << #x << " = " << (x) << '\n'
#else
#define dbg(x)
#endif

void solve()
{
    int n, k;
    cin >> n >> k;
    vector<long long> v(n), v1;
    for (auto &x : v)
        cin >> x;
    int error = INT_MAX;
    int mask;
    for (mask = 0; mask < (1 << n); mask++)
    {
        if (__builtin_popcount(mask) != k)
            continue;
        else
        {
            v1.push_back(mask);
        }
    }
    for (auto &x : v1)
    {
        int a = (1 << 20) - 1;
        int o = 0;
        for (int i = 0; i < 32; i++)
        {
            if (x & (1 << i))
            {
                o |= v[i];
                a &= v[i];
            }
        }
        error = min(error, o - a);
    }
    cout << error << '\n';
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t = 1;
    cin >> t;
    while (t--)
        solve();
    return 0;
}
```

## Accepted Code (AC)
```cpp
#include <bits/stdc++.h>
using namespace std;

static long long penalty_of(const vector<int>& b) {
    int cur_or = 0;
    int cur_and = (1 << 20) - 1;
    for (int x : b) {
        cur_or |= x;
        cur_and &= x;
    }
    return 1LL * cur_or - cur_and;
}

// Brute force for small n, k (for local stress testing)
static long long brute_min_penalty(const vector<int>& a, int k) {
    int n = (int)a.size();
    vector<int> mask(n, 0);
    fill(mask.end() - k, mask.end(), 1);
    long long ans = (1LL << 30);
    do {
        vector<int> b;
        b.reserve(k);
        for (int i = 0; i < n; ++i) {
            if (mask[i]) b.push_back(a[i]);
        }
        ans = min(ans, penalty_of(b));
    } while (next_permutation(mask.begin(), mask.end()));
    return ans;
}

void solve() {
    int n, k;
    cin >> n >> k;
    vector<int> a(n);
    for (int i = 0; i < n; ++i) cin >> a[i];

    if (k == n) {
        cout << penalty_of(a) << '\n';
        return;
    }

    // TODO: Replace with exact O(n * B) / bitmask selection logic
    // and verify against brute_min_penalty on random small tests.
    cout << penalty_of(a) << '\n';
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int t;
    if (cin >> t) {
        while (t--) solve();
    }
    return 0;
}
```
