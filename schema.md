## 添加新的Schema
~~~javascript
var schema = {
    cnName: '皮肤科',
    enName: 'dermatology'
};
$.ajax({
    url: 'api/schema/add',
    data: JSON.stringify(schema),
    contentType: "application/json;charset=utf-8",
    method: 'post',
    dataType: 'json'
});
~~~

## 给已有的schema添加新的列
~~~javascript
var column = {
    enName: 'bloodPressure',
    cnName: '血压',
    dataType: 'LONG',
    dataSchemaId: 2 // schema id
};
$.ajax({
    url: 'api/schema/column/add',
    data: JSON.stringify(column),
    contentType: "application/json;charset=utf-8",
    method: 'post',
    dataType: 'json'
});

~~~


## 创建新的Schema，一次性创建完整的Schema
示例：
~~~javascript

function addSchema() {
  var schema = {
    cnName: '糖尿病',
    enName: 'diabete'
  };
  var columns = [];
  var first = {
    enName: 'bloodPressure',
    cnName: '血压',
    dataType: 'LONG'
  };
  var second = {
    enName: 'sugarLevel',
    cnName: '血糖浓度',
    dataType: 'LONG'
  };
  var third = {
    enName: 'type',
    cnName: '类型',
    dataType: 'STRING'
  };
  columns.push(first);
  columns.push(second);
  columns.push(third);
  var request = {
    schema: schema,
    columns: columns
  };
  $.ajax({
    url: 'api/schema/addCompleteSchema',
    data: JSON.stringify(request),
    contentType: "application/json;charset=utf-8",
    method: 'post',
    dataType: 'json'
});
}

~~~