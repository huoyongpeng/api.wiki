## 添加一条数据
~~~javascript
var request = {
    dataSchemaId: t1,
    entityId: 130428199012121111,
    columns: [{
        "id": "1",
        "value": "111"
    }, {
        "id": "2",
        "value": "23"
    }, {
        "id": "3",
        "value": "A"
    }]
};
$.ajax({
    url: 'api/record/addRecord',
    data: JSON.stringify(request),
    contentType: "application/json;charset=utf-8",
    method: 'post',
    dataType: 'json'
});
~~~

## 获取单条数据

~~~javascript

$.ajax({
    url: 'api/record/getDetail/1',
    contentType: "application/json;charset=utf-8",
    method: 'get',
    dataType: 'json'
});
~~~
