[P1001.md](https://github.com/user-attachments/files/36489399/P1001.md)

# P1001 A+B Problem

题目链接：https://www.luogu.com.cn/problem/P1001

## 题意
输入两个整数 a 和 b，输出它们的和。洛谷入门第一题。

## 思路
- 读入两个数
- 相加
- 输出结果

## 代码

```cpp
#include <iostream>
using namespace std;

int main() {
    int a, b;
    cin >> a >> b;
    cout << a + b << endl;
    return 0;
}
```

## 复杂度
- 时间复杂度：O(1)
- 空间复杂度：O(1)

## 踩坑
- 记得 `return 0;`
- 数太大时普通 int 会溢出，这题数据范围小不用管，但其他题要注意用 long long
