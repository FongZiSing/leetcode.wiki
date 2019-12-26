stl很强大，很多基础的东西已经实现，只是我们对它还不够了解。
只需要
```c++
#include <algorithm>
```
我们就可以使用很多已经实现好的函数。

<br/>
<br/>

## 目录
- [搜索算法](#搜索算法)
  - [查找最大/最小值](#查找最大/最小值)
  - [二分查找](#二分查找)
- [排序算法](#排序算法)
  - [二分插入排序](#二分插入排序)
  - [归并排序](#归并排序)

<br/>
<br/>

## 搜索算法

#### 查找最大/最小值
假设给定一个数组`vector<int> nums`  
一般我们可以自己写for循环查找最大/最小值，但实际上stl提供了相应的函数。
```c++
vector<int>::iterator max = max_element(nums.begin(), nums.end());
vector<int>::iterator min = min_element(nums.begin(), nums.end());
```

<br/>

#### 二分查找
stl提供了三个二分查找函数，分别是`lower_bound`，`upper_bound`，`binary_search`
`lower_bound`，`upper_bound`返回查找元素的位置，若不存在，则返回查找元素应该在的位置。  
`binary_search`返回`true/false`  
![](binary_search.png)


<br/>


## 排序算法

#### 二分插入排序
假设给定一个数组`vector<int> nums`
```c++
for(auto last = nums.begin()+1; last != nums.end(); ++last) {
    auto value = *last;
    auto first = lower_bound(nums.begin(), last, value);
    copy_backward(first, last, last+1);
    *first = value;
}
```
其中，stl提供的`lower_bound`函数，功能是在指定区间内查找；提供的`copy_backward`函数，功能是向后拷贝。

<br/>

#### 归并排序
假设给定一个数组`vector<int> nums`，可以自己实现归并排序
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
其中，stl提供的`distance`函数，功能是计算两个元素之间的距离；提供的`inplace_merge`函数，功能是合并两个有序数组。
> 缺点：开销大，递归的空间开销 + 额外的内存开销。  
> 优点：实现简单，概念简单。  
> &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ———— 《stl源码剖析》侯捷著