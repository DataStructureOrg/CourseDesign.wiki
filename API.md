# 函数功能参数表

## 增加医院 int addHospital

增加医院，应包含在增加地点的同时，与之相同的还有增加呼救点集合。

### 参数表

|参数类型|形参名称|参数描述|
|---|---|---|
|int |locationId|地点位置（地点在locations中的位置）|

### 返回值
|返回值|结果说明|
|---|---|
|-1|地点位置不合法|
|i>0|增加成功，返回医院在医院集合中的位置位置|

<br />

## 增加地点 int addLocation

初始化地点

### 参数表

|参数类型|形参名称|参数描述|
|---|---|---|
|char*|locationName|地点名称|
|int |type|地点类型|
|int |locationId = -1|地点编号（推荐省略，目前应该只有文件读写时用到，应避免覆盖情况）|

### 返回值
|返回值|结果说明|
|---|---|
|-1|地点名称为空|
|-2|地点类型不合法|
|i>=0|增加成功，返回地点位置|

<br />

## 单向增加道路 inline void addOneWay
单向增加道路，不安全，不建议使用
建议使用 addWay函数
初始化地点


### 参数表

|参数类型|形参名称|参数描述|
|---|---|---|
|int|location_a|a点位置|
|int |location_b|b点位置|
|const int |time|a->b时间|

<br />
## 增加道路 int addWay

在ab间建设道路道路，至多一条，后覆盖前

### 参数表

|参数类型|形参名称|参数描述|
|---|---|---|
|int |location_a|地点a|
|int |location_b|地点b|
|const int |time|两点间车程|
### 返回值
|返回值|结果说明|
|---|---|
|-1|地点位置不合法|
|-2|两点间车程不合法|
|1|增加成功|

[返回文档](https://github.com/DataStructureOrg/CourseDesign/wiki/%E6%95%91%E6%8A%A4%E8%BD%A6%E8%B0%83%E5%BA%A6%E8%AF%BE%E8%AE%BE-%E5%88%9D%E6%AD%A5%E8%AE%BE%E6%83%B3)