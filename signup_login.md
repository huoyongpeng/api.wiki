## 注册新用户
~~~javascript

var data = {
    userName: 'testuser',
    password: 'testpassword',
    email: 'testuser@gmail.com',
    phone: '18612345678'
};
$.ajax({
    url: '/api/signUp',
    type: 'ajax',
    method: 'post',
    dataType: 'json',
    data: data
});

~~~

## 登录

~~~javascript

var data = {
    userName: 'testuser',
    password: 'testpassword'
};
$.ajax({
    url: '/api/login',
    type: 'ajax',
    method: 'post',
    dataType: 'json',
    data: data
});

~~~
