---
title: SQL必知必会第五版(钟鸣、刘晓霞译本)
---
# SQL必知必会

SQL(Structed Query Language,结构化查询语言)语句中的关键字不区分大小写，SELECT同select，按照个人喜好书写即可。

使用`--`作单行注释，使用成对的`/*`和`*/`作多行注释。

## SELECT语句

### 选取列

Select子句的基本形式为`SELECT <column1>,<column2>.. FROM <table>`，从表中选择要打印的列，当要从一张表中打印多个列时，不同列名之间用逗号隔开，使用通配符星号`*`可以指代所有列，例如`SELECT * FROM <table>`。

增加DISTINCT关键字可以去除打印结果中的重复行，SQL要求DISTINCT跟在SELECT后，列名前，如`SELECT DISTINCT <column1>,<column2>... FROM <table>`，这会将所选列值完全相同的多行，只打印一行。

在微软的SQL server中，还可以增加关键字TOP限定展示行数，使用形式为`SELECT TOP <number> <column1><column2>... FROM <table>`。

### 对记录进行排序

使用`Order By`子句可以将SELECT语句的选取结果进行排序，该子句必须放在SELECT语句末尾。一般的使用形式形如`ORDER BY <column1>,<column2>....`，默认升序排列，也就是从小到大，英文字母排序使用字典序；要求根据多个列排序时，先使用最先书写的column1进行排序，只有列column1的值相等时，使用column2列的值排序，以此类推；在列名后增加关键字`DESC`（descend），表示使用该列值排序时，使用降序而非升序排列，一个DESC关键字只对一列起作用，若想列1和列2都使用降序排列，形式`ORDER BY <column1> DESC, <column2> DESC`；`<column1>`也可以直接使用数字指代SELECT语句中选取的列名，比如`SELECT <column1>,<column2>... FROM <table>`，若先使用第一列排序，再使用第二列排序，可以这样书写ORDER子句，`ORDER BY 1,2`。

### 对记录进行过滤

使用`Where`子句可以过滤SELECT语句的选取结果，该子句通过逻辑表达式求值判断哪些记录应该保留。sql中的逻辑表达式可以使用的运算符有：等于`=`，不等于`!=`，大于`>`，大于等于`>=`，小于`<`，小于等于`<=`，`IS`(用来判断列值是否为空)，`IN`(用来判断列值是否是给出集合的元素)，`NOT`(否定原有的逻辑表达式，取原逻辑表达式值为假的记录),除此之外，还有组合各个逻辑表达式成为更大表达式的连接词，`AND`和`OR`，前述的`NOT`也属于一个连接词，特别地，表示指定范围可以使用关键字`BETWEEN <value1> AND <value2>`；需要注意的是，列值为NULL的记录不参与值比较的过滤语句，只有使用`IS NULL`才包含列值为NULL的记录。

sql同时还支持对列值进行简单的算术运算，能够使用的算术运算符包括`+`、`-`、`*`和`/`，在SELECT语句和WHERE子句中均可使用，不过需要注意的是，如果在SELECT语句中，对列名执行了算术运算或汇集函数，那么需要通过AS关键字为新列重新命名，否则结果会显示未命名的一列。

SQL Server中，允许对字符串类型的值使用`+`运算符，表示连接两个字符串，sql语法要求使用单引号包含字符串类型的常量，比如`'pi'`，`'str'`。

使用关键字`LIKE`能够对值为字符串的列进行匹配筛选，在sql语法中，通配符包括`_`、`%`和`[]`，`_`短下划线指代一个任意字符，`%`百分号指代任意长度的字符串，`[]`指代一个括号内字符，比如`[abc]`指代一个字符a,b或c。

使用`()`表示一个集合，比如(1,2,3)，或者约束算术与逻辑表达式的运算顺序，比如(<column1>+3)*<column2>。

### 创建计算字段

计算字段即经过我们处理后的列，比如上一小节中提到的算术运算和汇集函数处理后的列值，如果我们没有手动使用AS命名的话，这些计算字段的列名只会显示未命名。在这里介绍一些常用的函数和汇集函数，首先是字符串处理函数`LTRIM`、`RTRIM`、`UPPER`和`LOWER`，前面两个函数分别将对应列值去除字符串左侧和右侧的空格，TRIM即修剪的含义，后面两个函数则会将对应列值下的字符串转为全大写和全小写；然后是汇集函数，汇集函数与普通函数有所不同，它不会返回整列的值，而是返回该列按照规则处理后的某个值，比如`SUM`、`MAX`、`MIN`、`AVG`和`COUNT`，功能分别为对列值求和，求列值中的最大值、最小值和平均值，以及求列值数，或者说记录数。

### 对记录进行分组

在SELECT选取，WHERE过滤后，我们可以通过`GROUP BY`子句对剩余的记录进行分组，同时搭配`HAVING`子句对组进行过滤。与WHERE过滤条件设置不同的是，GROPU BY中的分组条件必须是SELECT选取进行展示的列值，`SELECT cust_id,cust_name FROM Customers GROUP BY cust_id,cust_name`这一sql语句中，如果删去GROUP BY子句中的cust_name列，则执行会报错，因为缺少了SELECT中的cust_name列，这也会产生一种影响，SELECT语句执行结果中永远不会出现部分合并的行（如果结果中两条记录的列值完全相同，默认SSMS会合并展示），GROUP BY cust_id不会因为两条记录cust_name相同，cust_id不同，就将两条记录的cust_name值合并单元格展示。

GROUP BY子句也允许使用计算字段进行分组，只要该计算字段同样在SELECT语句中出现即可，但不允许使用汇聚函数进行分组，这是符合直觉的。微软的SQL SERVER不支持使用逻辑表达式结果进行分组，但可以用其他语句达成对应效果。HAVING语句可以对分组进行过滤，筛去不符合条件的分组，允许使用汇聚函数。

分组后，ORDER BY子句的效果就变成对不同分组分别应用排序。

### 子查询

子查询指在一个SELECT语句中书写另一个SELECT语句用于记录或分组筛选。我们现阶段常搭配IN关键字使用，子查询返回一列值，若父查询中的记录对应列值在子查询返回值的集合中，则保留，反之，则丢弃，例如

```SQL
SELECT cust_id,cust_name FROM Customers
GROUP BY cust_id,cust_name
HAVING cust_id IN (SELECT cust_id,cust_name FROM Customers WHERE cust_id < 1000000004)
```

这种子查询的使用方法可以应用在记录过滤的WHERE子句和分组过滤的GROUP子句中。除此之外，子查询还可以作为计算字段，使用SELECT语句输出，只要确保子查询语句返回一列即可，例如

```SQL
SELECT cust_name,  
       cust_state, 
       (SELECT COUNT(*)  
        FROM Orders  
        WHERE Orders.cust_id = Customers.cust_id) AS orders
FROM Customers  
ORDER BY cust_name; 
```

### 联结

联结的含义可以理解为将多张表组合成一张表进行联结，这就需要我们指定组合方式，从而分为分为内联结和外联结。首先是内联结，一种常用的内联结为等值联结，对于不同的两张表，我们使用在两张表中同时存在的一列进行组合，并要求该列列值相等的记录组合在一起，这就是等值联结，它给出的用于指导联结的公式是一个等式。

内联结的标准形式为，在SELECT...FROM语句后增加`INNER JOIN <table> ON <formula>`语句，table即要联结的另一张表的表名（FROM指定了联结的一张表），formula即内联结公式，用来判断如何根据两张表的记录生成一张新总表的记录，等值联结使用等式，不过允许使用逻辑表达式和算术表达式，在不使用等式的情况下，可以组合出一些与等值联结不同的联结结果。

在等值联结中，因为使用的是两张表共有的公共列，所以需要在列名前指定表名，以保证无歧义，否则执行会报错，形如`<table>.<column>`。

除这种标准写法外，sql还有更常用的一种内联结简便写法，将需要联结的表都通过`<table1>,<table2>...`的形式写入FROM关键字，形如`SELECT .... FROM <table1>,<table2>...`，再在WHERE语句中写明指导不同表之间如何进行联结的公式，形如`WHERE <famula>`，等值联结此处的famula为等式。

需要注意的是，如果使用简便写法，省略了WHERE子句，那么SSMS将按照笛卡积的方式联结两张表，也就是第一张表的任一记录与第二张表的所有记录逐一进行组合，形成新表下的纪录，最终新表中的记录数将为表一记录数乘以表二记录数。

特别地，使用联结，会组合两张表中的记录，形成一条新的记录，即便两条来自不同表的记录拥有列名相同值相同的一列，新纪录中仍然会保留两个同名列以及它们的列值。在等值联结中，我们更需要注意这个问题，如果我们要使用SELECT语句展示联结后的所有列，那我们应确保公共列只被写出一次，比如`SELECT <table1>.*,<table2>.a,<table2>.b.... FROM <table1>,<table2>...`，我们通过table1.*选择展示表一的所有列，并通过手动指定，仅展示表2独有的列。

#### 自联结

自联结指联结的两张表是同一张表，为了保证无歧义，必须对表使用别名(因为两张表完全相同)，与为列或者计算字段别名的方式相同，在FROM关键字列出表名后，使用AS关键字，写出指定表的别名，形如`SELECT ... FROM <table1> AS <table1_alias>....`，表别名可以在前方的SELECT语句和下方的子句中使用。

### 外联结

在内联结中，两表中的某些记录都可能因为没有根据内联结公式找到另外一张表中可组合的记录而被丢弃，同一联结公式，使用外联结，则可以保留这些被丢弃的记录。根据保留记录的来源不同，又可以分为左外联结，右外联结和全外联结。

外联结的标准写法是在SELECT语句后追加子句`[LEFT|RIGHT|FULL] OUTER JOIN <table> ON <formula>`，左外联结仅保留FROM后联结表中没有在右联结表中找到组合记录的记录，右外联结仅保留右联结表中没有在左联结表中找到组合记录的记录，全外联结保留左右两张表中没有在另一表中找到组合记录的记录。左外联结的一个示例如下：

```SQL
SELECT A.* FROM Customers AS A
LEFT OUTER JOIN Customers AS B ON A.cust_id < B.cust_id
```

符合直觉的，因外联结而保留的记录，其有关另一表中的列值全为NULL。

### 创建新表

在SQL server中，可以使用`SELECT ... INTO <table1> FROM ...`语句将创建一张新表table1，并将SELECT语句的查询结果写入。其他SSMS一般使用`CREATE TABLE <table> AS SELECT ...`语句实现相同效果。

## INSERT语句

INSERT语句用于向已有表中插入新纪录，一般形式为`INSERT INTO <table>[(<column1>,<column2>,...)] VALUES(<value1>,<value2>,...),(<value3>,<value4>,...)`，table即要插入新记录的表的表名，column等为表中要插入数据的列名，value等为要插入的数据，如果写出了(column1,column2...)，则value等与column一一对应着作为新纪录的列值，value1为新记录中column1列的列值，value2为新纪录column2列的列值；若table后不写要写入的列，则VALUES后的每条新记录要给出表中所有列对应的列值，对应顺序为书写顺序，value1对应写入表中从左往右数第1列，以此类推；若table后仅写出部分列名，则VALUES后每条新记录都只能给出与列名数相等的值，同时其余没有被列出的列名，在新记录中的列值为NULL，若列值限制不得为NULL，会导致语句执行失败。

要插入的值可以是SELECT语句的执行结果，一般形式如`INSERT INTO ... SELECT ....`。INSERT语句不允许插入与已有记录各列值完全相同的新纪录，这会导致执行错误。

## UPDATE语句

UPDATE语句用于向已有表更新记录中的某已有列的列值，一般形式为`UPDATE <table> SET <column1> = <value1>,<column2> = <value2>,....[WHERE ...]`，table为要更新表的表名，column等为要更新值的列名，value等为对应列要更新的值，WHERE子句用来筛选要更新列值的记录，在省略WHERE子句时，该语句会更新所有记录指定列的列值，该语句还能用来删除某些记录指定列的值，即把对应列值设为NULL，形如`UPDATE... SET <column> = NULL WHERE ...`。

## DELETE语句

DELETE语句用于删除已有表中的已有记录，一般形式为`DELETE FROM <table> [WHERE ...]`，table为要删除记录的表名，WHERE子句用来筛选要删除的子句，如果省略WHERE子句，将会删除表中的所有记录，但不会删除该表，只会将表变为空表。

如果确定要删除所有记录且不再需要删除记录，可以使用`TRUNCATE <table>`语句，table为要删除所有记录的表表名。