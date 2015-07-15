<table>
    <tr>
        <td colspan="2">用户注册接口 - /api/checkStatus - POST</td>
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
        <td>mobile</td>
        <td>提交的手机号码.</td>
    </tr>
    <tr>
        <td>passCode</td>
        <td>手环的出厂ID</td>
    </tr>
    <tr>
        <td colspan="2">输出参数</td>
    </tr>
    <tr>
        <td>返回示例代码</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>{"code":"0","message":"The bracelet has been activated already."}</td>
        <td>注册失败.(手环以已激活)</td>
    </tr>
    <tr>
        <td>{"code":"0","message":"The Mobile or Username is exist, please input a new one."}</td>
        <td>注册失败.(用户名或手机已存在)</td>
    </tr>
    <tr>
        <td>{"code":"-1","message":"Register User Error Happened."}</td>
        <td>后台出错.</td>
    </tr>
    <tr>
        <td>{"code":"1","message":"The account is available."}</td>
        <td>注册成功.(同时发出短信)</td>
    </tr>
   </table>