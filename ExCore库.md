|函数名|参数和参数解释|说明|
|:------------:|---------|-----|
|extendFor|exeBlolowerk(执行块)&nbsp;&nbsp;&nbsp;<br>upper(循环次数上限)<br>lower(循环次数下限)|详见脚本教程|
|sFor|code(执行块)<br>upper(循环次数上限)<br>lower(循环次数下限)|取不到上限且不会多执行一次的循环|
|xFor|code(执行块)<br>upper(循环次数上限)<br>lower(循环次数下限)|一定能执行一次且能取到上限|
|wFor|code(执行块)<br>upper(循环次数上限)<br>lower(循环次数下限)|取得到上限且不会多执行一次|
|bFor|code(执行块)<br>upper(循环次数上限)<br>lower(循环次数下限)|取不到上限且不会多执行一次,允许带有条件退出,条件语句在写的时候要写到code块内的结尾,<br>若需要使用索引中断则索引应该+1后进行比较,不建议使用索引中断|
