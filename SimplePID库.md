|函数名|参数和参数解释|说明|
|:-----:|----------|----|
|PIcontrol|targetValue(目标值)<br>targetObject(需要控制的值)<br>函数返回值：返回一个经过比例积分调整过的值|比例积分控制|
|PDcontrol|targetValue(目标值)<br>targetObject(需要控制的值)<br>函数返回值：返回一个经过比例微分调整过的值|比例微分控制|
|PIDcontrol|targetValue(目标值)<br>targetObject(需要控制的值)<br>函数返回值：返回一个经过比例微分积分调整过的值|比例微分积分控制|
|template|mode(表示模式的编号，这里的编号分别是0、1、2三个数字，<br>每个数字对应的使用情况不同，应该在使用时根据情况更改)|内置参数调整模板函数|

4.内置参数调整模板函数：template(mode)

控制器对象参数介绍：
ki:积分控制系数, kd:微分控制系数, kp:比例控制系数
