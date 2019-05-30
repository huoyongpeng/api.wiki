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

## 获取数据列表

~~~javascript
var request = {
    dataSchemaId: 1,
    startTime: '2018-01-01 00:00:00',
    endTime: '2020-02-02 00:00:00',
    page: 2,
    rows: 5
};
$.ajax({
    url: 'http://localhost/api/record/listByDataSchemaId',
    data: request,
    contentType: "application/json;charset=utf-8",
    method: 'get',
    dataType: 'json'
});
~~~