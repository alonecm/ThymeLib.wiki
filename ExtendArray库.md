### 1.队列对象QueueObject

|函数名|参数和返回值解释|函数说明|
|:-----:|:----------:|:----:|
|clear|-----|清空当前队列|
|length|返回：队列长度|获取队列长度|
|getElement|index(需要获取的元素索引)<br>返回：指定索引所对应的元素|获取指定索引对应的元素|
|getContent|返回：队列的全部元素|获取队列的全部元素|
|getCut|start(起始索引)<br>length(裁切长度)|获取队列裁切后的数组对象|
|Enqueue|element(需要入队的元素)|入队|
|Dequeue|-----|出队|

### 2.栈对象StackObject

|函数名|参数和返回值解释|函数说明|
|:-----:|:----------:|:----:|
|clear|-----|清空当前栈|
|length|返回：栈长度|获取栈长度|
|getElement|index(需要获取的元素索引)<br>返回：指定索引所对应的元素|获取指定索引对应的元素|
|getContent|返回：栈的全部元素|获取栈的全部元素|
|getCut|start(起始索引)<br>length(裁切长度)|获取栈裁切后组成的数组对象|
|push|element(需要入栈的元素)|入栈|
|pop|-----|出栈|

### 3.列表对象ListObject

|函数名|参数和返回值解释|函数说明|
|:-----:|:----------:|:----:|
|initialize|-----|初始化|
|add|element(追加的元素)|追加元素|
|addRange|arr(追加时取样的集合)|追加多个元素|
|clear|-----|清空当前列表|
|length|返回：列表长度|获取列表长度|
|insert|index(需要插入的索引位置)<br>new_element(插入的元素)|插入元素|
|insertRange|index(需要插入的索引位置)<br>arr(插入时取样的集合)|插入多个元素|
|getElement|index(需要获取的元素索引)<br>返回：指定索引所对应的元素|获取指定索引对应的元素|
|setElement|index(需要修改的元素索引)<br>new_element(新的元素)|修改指定索引对应的元素|
|remove|element(需要移除的元素)|移除第一个指定元素|
|removeAll|element(需要移除的元素)|移除所有指定元素|
|removeAt|index(需要移除的元素索引)|移除指定索引处的元素|
|getContent|返回：列表的全部元素|获取列表的全部元素|
|getCut|start(起始索引)<br>length(裁切长度)|获取列表裁切后组成的数组对象|

### 4.可写数组WritableArrayObject

|函数名|参数和返回值解释|函数说明|
|:-----:|:----------:|:----:|
|initialize|-----|初始化|
|setValue|arr(初始化用的数组，设置长度不应超过数组声明长度)|设定初值|
|length|返回：数组长度|获取数组长度|
|getContent|返回：数组全部元素|获取数组全部元素|
|getElement|index(需要获取的元素索引)<br>返回：指定索引所对应的元素|获取指定索引对应的元素|
|setElement|index(需要修改的元素索引)<br>new_element(新的元素)|修改指定索引对应的元素|
|getCut|start(起始索引)<br>length(裁切长度)|获取列表裁切后组成的数组对象|
|expand|expend_size(扩大大小)|扩大数组（追加）|
|shrink|shrink_size(缩小大小)|缩小数组（切尾）|
|copyTo|target_WritableArray(目标可写数组)<br>source_start(当前数组中要拷贝的起点索引)<br>target_start(目标数组中要拷贝到的起点索引)<br>copyLength(拷贝长度)|拷贝指定范围的数据到指定数组中|
|swap|index1(第一个元素的索引)<br>index2(第二个元素的索引)|交换两元素|


### 5.只读数组对象ReadOnlyArrayObject

|函数名|参数和返回值解释|函数说明|
|:-----:|:----------:|:----:|
|length|返回：数组长度|获取数组长度|
|getContent|返回：数组全部元素|获取数组全部元素|
|getElement|index(需要获取的元素索引)<br>返回：指定索引所对应的元素|获取指定索引对应的元素|
|getCut|start(起始索引)<br>length(裁切长度)|获取列表裁切后组成的数组对象|


### 6.原始数组处理ExArray
|函数名|参数和返回值解释|函数说明|
|:-----:|:----------:|:----:|
|getLength|arr(需要检查的数组)<br>返回：数组长度|获取数组长度|
|getEmpty|返回：空数组|获取空数组|
|getCustomArray|element(需要重复的元素)<br>length(重复长度)<br>返回：给定重复元素的数组|获取自定义重复内容的数组|
|getLast|arr(需要获取元素的数组)<br>返回：给定数组的最后一个元素|获取最后一位元素|
|getFirst|arr(需要获取元素的数组)<br>返回：给定数组的第一个元素|获取第一位元素|
|modify|arr(需要修改元素的数组)<br>index(需要修改的索引)<br>new_element(新的元素)<br>返回：修改过的数组|获取对原始数组修改过元素的数组|
|cut|arr(需要裁切的数组)<br>start(裁切起点索引)<br>length(裁切长度)<br>返回：裁切数组|裁切数组|
|addElement|arr(需要追加元素的数组)<br>element(需要追加的元素)<br>返回：追加元素后的数组|追加元素|
|swapElement|arr(需要交换元素的数组)<br>p1(元素索引1)<br>p2(元素索引2)<br>返回：交换元素后的数组|交换两个指定位置处的元素|
|insertElement|arr(需要插入元素的数组)<br>index(需要插入的位置)<br>element(需要插入的元素)<br>返回：插入元素后的数组|插入元素|
|removeAllElement|arr(需要移除元素的数组)<br>element(需要移除的元素)<br>返回：移除全部符合要求元素后的数组|移除符合要求的全部元素|
|removeElement|arr(需要移除元素的数组)<br>element(需要移除的元素)<br>返回：移除第一个符合要求的元素后的数组|移除符合要求的第一个元素|
|removeAt|arr(需要移除元素的数组)<br>index(需要移除的索引)<br>返回：移除指定索引的元素后的数组|移除指定索引的元素|
|indexOf|arr(需要获取指定元素位置的数组)<br>element(用于获取位置的指定元素)<br>返回：给定元素在数组中的第一个索引位置|获取第一个指定元素的索引|