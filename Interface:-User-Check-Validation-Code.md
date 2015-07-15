<table>
    <tr>
        <td colspan="2">用户注册接口 - /api/checkValidationCode - POST</td>
    </tr>
    <tr>
        <td colspan="2">输入参数</td>
    </tr>
    <tr>
        <td>参数</td>
        <td>说明</td>
    </tr>
    <tr>
        <td>mobile</td>
        <td>提交的手机号.</td>
    </tr>
    <tr>
        <td>smsCode</td>
        <td>手机验证码.</td>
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
        <td>{"code":"0","message":"The validation code is not correct."}</td>
        <td>验证失败。</td>
    </tr>
    <tr>
        <td>{"code":"-1","message":"Register User Error Happened."}</td>
        <td>后台出错.</td>
    </tr>
    <tr>
        <td>{"code":"1","message":"Activated successfull."}</td>
        <td>验证成功。</td>
    </tr>
   </table>