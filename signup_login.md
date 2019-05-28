## 注册新用户
~~~javascript

var json = {
    userName: 'testuser',
    password: 'testpassword',
    email: 'testuser@gmail.com',
    phone: '18612345678'
};
$.ajax({
    url: '/api/signUp',
    type: 'ajax',
    method: 'post',
    data: JSON.stringify(json),
    contentType: "application/json;charset=utf-8",
    data: data
});

~~~

## 登录

~~~javascript

var json = {
    username: 'hugohyp',
    password: 'hyp19841105'
};
$.ajax({
    url: 'api/login',
    data: JSON.stringify(json),
    contentType: "application/json;charset=utf-8",
    method: 'post',
    dataType: 'json'
});

~~~
