## 注册


## 登录

~~~javascript

var data = {
    username: 'hugohyp',
    password: 'hyp19841105'
};
$.ajax({
    url: '/api/login',
    type: 'ajax',
    method: 'post',
    dataType: 'json',
    data: data
});

~~~
