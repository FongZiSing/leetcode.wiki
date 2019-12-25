## 写在前面
stl很强大，很多基础的东西已经实现，只是我们对它还不够了解。

<br/>
<br/>

## 目录
- [排序算法](#排序算法)
  - [二分插入排序](#二分插入排序)

<br/>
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
其中`lower_bound`的功能是在指定区间内查找，`copy_backward`的功能是向后拷贝。