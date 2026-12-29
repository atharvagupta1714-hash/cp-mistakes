# M. Minimum LCM

- **Date:** 2026-12-30
- **Rating:** 1000
- **Tags:** math, number theory
- **Problem:** [https://codeforces.com/problemset/problem/1765/M](https://codeforces.com/problemset/problem/1765/M)

## What I Learned
So this is the third time, like I am pushing this up and let's see how results are. So this is the real problem that I want to lick interest. So in this question, we learn that when we are like told to final seems sometimes looking towards divisors can also help

## Wrong Code (WA)
```cpp
#include <bits/stdc++.h>
using namespace std;

#ifdef LOCAL
#define dbg(x) cerr << #x << " = " << (x) << '\n'
#else
#define dbg(x)
#endif

void solve() {
    int n;cin>>n;
    int lcm=INT_MAX;
    int A,B;
    float ans=pow(10,9);
    for(int i=1;i<n/2 +1;i++){
        int a=i,b=n-i;
        float lcm= ((n)*(1.0)/2)/gcd(a,b);//1
        
        if (lcm<ans){//
            A=a;B=b;
            ans=min(lcm,ans);
        }
    }
    cout<<A<<" "<<B<<endl;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t = 1;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

## Accepted Code (AC)
```cpp
#include <bits/stdc++.h>
using namespace std;

void solve() {
    long long n;
    cin >> n;

    long long smallest_prime = n;
    for (long long d = 2; d * d <= n; ++d) {
        if (n % d == 0) {
            smallest_prime = d;
            break;
        }
    }

    long long a = n / smallest_prime;
    long long b = n - a;
    cout << a << ' ' << b << '\n';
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
