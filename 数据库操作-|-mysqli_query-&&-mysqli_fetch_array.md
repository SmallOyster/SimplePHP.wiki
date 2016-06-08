## 数据库操作 | mysqli_query && mysqli_fetch_array

### 介绍

对数据库进行操作

---

### 用法

**mysqli_query**

运行SQL代码

语法：**$query=mysqli_query($conn,$sql);**

> $conn为已定义的数据库连接；$sql为SQL语句

返回值：布尔值（TRUE|FALSE）

注意：_一定要先定义数据库连接！！！_

-

**mysqli_fetch_array**

在执行SQL语句后，如果是SELECT（搜寻）的话就得用这个

语法：**$rs=mysqli_fetch_array($query);**

> $query为已经执行了的mysqli_query（具体也说不清楚……）

返回值：数组，$rs['xxx']的xxx为数据表中的字段名称

注意：_只有SELECT需要使用这个！！！_