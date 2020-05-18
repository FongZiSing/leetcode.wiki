- [搜索](#搜索)
  - [查找最大值](#查找最大值)
  - [查找最小值](#查找最小值)
  - [查找指定值](#查找指定值)
  - [二分查找](#二分查找)
- [排序](#排序)
  - [二分插入排序](#二分插入排序)
  - [归并排序](#归并排序)
- [字符串处理](#字符串处理)
  - [split函数实现](#split函数实现)
- [数据读取](#数据读取)
  - [使用istreambuf_iterator读取整个文件](#使用istreambuf_iterator读取整个文件)
<br/>
<br/>



## ◈ 搜索

#### 查找最大值
```c++
vector<int>::iterator max_index = max_element(arr.begin(), arr.end());
```
<br/>


#### 查找最小值
```c++
vector<int>::iterator min_index = min_element(arr.begin(), arr.end());
```
<br/>


#### 查找指定值
```c++
vector<int>::iterator index = find(arr.begin(), arr.end(), value);
```
<br/>


#### 二分查找
```c++
vector<int>::iterator lower_index = lower_bound(arr.begin(), arr.end(), value);
vector<int>::iterator upper_index = lower_bound(arr.begin(), arr.end(), value);
bool existed = binary_search(arr.begin(), arr.end(), value);
```
<br/>



## ◈ 排序

#### 二分插入排序
```c++
for(auto last = arr.begin() + 1; last != arr.end(); ++last) {
    auto value = *last;
    auto first = lower_bound(arr.begin(), last, value);
    copy_backward(first, last, last + 1);
    *first = value;
}
```
<br/>


#### 归并排序
```c++
void mergesort(vector<int>::iterator first, vector<int>::iterator last) {
    int n = std::distance(first, last);
    if(n == 0 || n == 1) return;
    else {
        vector<int>::iterator mid = first + n/2;
        mergesort(first, mid);
        mergesort(mid, last);
        inplace_merge(first, mid, last);
    }
}
```
<br/>



## ◈ 字符串处理

#### split函数实现
```c++
#include <vector>
#include <string>
#include <sstream>
#include <utility>
using namespace std;

vector<string> split(const string & str, const char delim) {
    vector<string> res;
    istringstream iss(str);
    string temp;
    while(getline(iss, temp, delim)) {
        res.emplace_back(move(temp));
    }
    return res;
}
```
<br/>



## ◈ 数据读取

#### 使用istreambuf_iterator读取整个文件
```c++
#include <string>
#include <fstream>
#include <iterator>
using namespace std;

inline string readFile(const string & filename) {
    ifstream in(filename);
    istreambuf_iterator<char> begin(in), end;
    string content(begin, end);
    in.close();
    return content;
}
```
