<table>
    <tr>
        <td colspan="2">用户登录接口 - /api/userRegister - POST</td>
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
        <td>realname</td>
        <td>提交的用户姓名.</td>
    </tr>
    <tr>
        <td colspan="2">输出参数</td>
    </tr>
    <tr>
        <td>返回示例代码</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>{"code":"0","message":"The Username is exist, please input a new one."}</td>
        <td>登录失败.</td>
    </tr>
    <tr>
        <td>{"code":"-1","message":"Register User Error Happened."}</td>
        <td>后台出错.</td>
    </tr>
    <tr>
        <td>{"code":"1","message":"Register User Successfully."}</td>
        <td>后台出错.</td>
    </tr>
   </table>