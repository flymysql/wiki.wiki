## 需求背景
nebula 支持 List / Set 类型
一、需求背景
List / Set 是重要的基础数据类型，在 nebula 最新版中，缺少对 List / Set 数据类型的支持，大部分场景下，只能转化为多属性，或者平行边来实现，结果会带来使用上的各种不变。转换为多属性会导致属性的定义冗长，以及属性的频繁变更；转化为平行边会导致数据的冗余，以及一些超级节点的问题。故期望增加对 List / Set 数据类型的支持，以满足各种业务场景的需求；
List 优先级最高，Set 优先级次之；
二、实现目标
期望实现对 List /SET的数据支持，包括：
1. 支持属性定义为 List /Set 数据类型；
2. 支持存储时以  List /Set 数据类型进行存储；
3. 支持查询时能对   List /Set  数据类型进行过滤；
4. 支持查询时能返回  List /Set 数据类型的属性；
5. 支持查询时能对  List /Set 数据类型进行运算；
以上就是需求了。 
------

三、详细需求
1. 支持属性定义为   List /Set  数据类型；
涉及语法包括：
- create tag
- alter tag
- desc tag
- create edge
- alter edge
- desc edge
- show create tag/edge
说明：
- 属性定义举例：
  - CREATE TAG IF NOT EXISTS player(name string, age int, hobby List<string>, ids List<int>); 
  - 如果支持多层，则为：
    - CREATE TAG IF NOT EXISTS player(name string, age int, hobby List<List<string>>, ids List<List<int>>);
- List /Set 数据类型支持 NULL 和 Default
- 不支持以  List /Set 属性做为索引；
- List /Set 仅支持相同类型的   List /Set ，考虑到实现复杂度，第一个版本最多只允许嵌套一层，即 LIST[LIST,LIST,LIST，……]；或者 SET[SET,SET,SET,……]或者 LIST[SET,SET,SET,……]或者SET[LIST,LIST,LIST,……]
- NebulaGraph 当前支持的数据类型，List应该都能支持包括：
  - （高）数值型：INT8、INT16、INT32、INT64、FLOAT、DOUBLE（含科学计数法）
  - （中）布尔型：BOOL
  - （高）字符串型：string、fix_string
  - （中）日期时间：DATE、TIME、DATETIME、TIMESTAMP和DURATION
  - （低）地理空间：Point、LineString、Polygon
2. 支持存储时以 List / Set 数据类型进行存储；
支持以 List 数据类型进行存储；
涉及语法包括：
- insert vertex
- update vertex
- upsert vertex
- insert edge
- update edge
- upsert edge
关于 update 中，支持对 List / Set 属性的字段进行增删改；参考语法如下：
#增加
UPDATE VERTEX ON player "player101" \
        SET hobby = hobby + ["basketball"] \
        WHEN name == "Tony Parker" \
        YIELD name AS Name, age AS Age;
UPDATE VERTEX ON player "player101" \
        SET hobby = concat(hobby + "basketball") \
        WHEN name == "Tony Parker" \
        YIELD name AS Name, age AS Age;        
#删除        
UPDATE VERTEX ON player "player101" \
        SET hobby = REPLACE["basketball",""] \
        WHEN name == "Tony Parker" \
        YIELD name AS Name, age AS Age;
#修改        
UPDATE VERTEX ON player "player101" \
        SET hobby = REPLACE["football"," Soccer"] \
        WHEN name == "Tony Parker" \
        YIELD name AS Name, age AS Age;   

3. 支持查询时能对 List / Set 数据类型进行过滤；
支持 where 条件中以对属性类型为 List / Set 的进行过滤；
应尽可能考虑有良好的性能
举例：
match (v:player) where any(x IN v.player.hobby WHERE x == "basketball") return v
 
4. 支持查询时能返回 List / Set 数据类型的属性；
举例：
match (v:player) return v.player.hobby
5. 支持查询时能对 List / Set 数据类型进行运算；
应能支持 NebulaGraph 原有的谓词函数、列表函数、列表运算法
具体参见 NebulaGraph 最新版本官方文档：https://docs.nebula-graph.com.cn/3.6.0/3.ngql-guide/6.functions-and-expressions/6.list/