<table>
    <tr>
        <td colspan="2">用户登录接口 - /loginJson - POST</td>
    </tr>
    <tr>
        <td colspan="2">用户类型</td>
    </tr>
    <tr>
        <td>参数</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>Admin</td>
        <td>管理员：拥有除了超管权限。</td>
    </tr>
    <tr>
        <td>Doctor</td>
        <td>医生：可以查看关联的普通用户数据。</td>
    </tr>
    <tr>
        <td>User</td>
        <td>用户：可以查看自己手环数据。</td>
    </tr>
    <tr>
        <td colspan="2">输入参数</td>
    </tr>
    <tr>
        <td>参数</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>username</td>
        <td>提交的用户名.</td>
    </tr>
    <tr>
        <td>password</td>
        <td>提交的用户密码.</td>
    </tr>
    <tr>
        <td colspan="2">输出参数</td>
    </tr>
    <tr>
        <td>返回示例代码</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>{"datas":[],"message":"[Login Failure]","code":"0"}</td>
        <td>登录失败.</td>
    </tr>
    <tr>
        <td> {"datas":[{"id":3,"username":"ca11","realname":"Cashier-1(KV209)","usertype":"CASHIER","status":true,"shop":{"id":1,"name":"Kelantan Outlet","code":"KV 209"}}],"message":"[Login Success]","code":"1"} </td>
        <td>登录成功.</td>
    </tr>
    <tr>
        <td>{"datas":[],"message":"[Login Error]","code":"-1"}</td>
        <td>后台出错.</td>
    </tr>
</table>