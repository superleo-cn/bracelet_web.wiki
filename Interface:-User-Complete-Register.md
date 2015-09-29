<table>
    <tr>
        <td colspan="2">用户注册接口 - /api/completeRegister - POST</td>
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
        <td>gender</td>
        <td>提交的性别.</td>
    </tr>
    <tr>
        <td>birthday</td>
        <td>提交的生日.(dd/MM/yyyy)</td>
    </tr>
    <tr>
        <td>weight</td>
        <td>提交的体重(kg)</td>
    </tr>
    <tr>
        <td>height</td>
        <td>提交的身高(cm)</td>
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
        <td>{"code":"0","message":"The user doesn't exist."}</td>
        <td>更新失败。</td>
    </tr>
    <tr>
        <td>{"code":"-1","message":"Completed Registration Error Happened."}</td>
        <td>后台出错.</td>
    </tr>
    <tr>
        <td>{"code":"1","message":"Completed registration successfully."}</td>
        <td>更新成功。</td>
    </tr>
   </table>