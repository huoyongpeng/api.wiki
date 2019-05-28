## 创建新部门
~~~javascript

var json = {
    name: '消化科'
};
$.ajax({
    url: 'api/admin/department/add',
    data: JSON.stringify(json),
    contentType: "application/json;charset=utf-8",
    method: 'post',
    dataType: 'json'
});

~~~

## 编辑部门

~~~javascript

var json = {
    name: '消化科A'
};
$.ajax({
    url: 'api/admin/department/',
    data: JSON.stringify(json),
    contentType: "application/json;charset=utf-8",
    method: 'post',
    dataType: 'json'
});

~~~

## 删除部门

~~~javascript

$.ajax({
    url: 'api/admin/department/delete/1', // 1为部门id
    method: 'post',
    dataType: 'json'
});

~~~

## 根据id获取部门

~~~javascript

$.ajax({
    url: 'api/admin/department/get/1', // 1为部门id
    method: 'get',
    dataType: 'json'
});

~~~