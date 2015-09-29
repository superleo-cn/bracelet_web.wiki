<table>
    <tr>
        <td colspan="2">用户更新接口 - /api/updateProfile - POST</td>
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
        <td>realname</td>
        <td>用户名昵称.</td>
    </tr>
    <tr>
        <td>gender</td>
        <td>提交的用户性别.(F:女性; M:男性)</td>
    </tr>
    <tr>
        <td>birthday</td>
        <td>提交的用户生日.</td>
    </tr>
    <tr>
        <td>height</td>
        <td>提交的用户的身高. 单位(cm)</td>
    </tr>
    <tr>
        <td>weight</td>
        <td>提交的用户的体重.单位(kg)</td>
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
        <td>更新失败.</td>
    </tr>
    <tr>
        <td>{"code":"-1","message":"updateProfile User Error Happened."}</td>
        <td>后台出错.</td>
    </tr>
    <tr>
        <td>{"code":"1","message":"Update successfully."}</td>
        <td>更新成功.</td>
    </tr>
   </table>