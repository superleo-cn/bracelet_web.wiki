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
        <td>{"code":"0","message":"[Login Failure]"}</td>
        <td>登录失败.</td>
    </tr>
    <tr>
        <td>{"code":"-1","message":"[Login Failure]"}</td>
        <td>后台出错.</td>
    </tr>
    <tr>
        <td> 
<pre>
{  
  "code":"1",
  "message":"[Login Success]",
  "datas":{  
    "id":1,
    "username":"leo",
    "password":"123",
    "realname":"Leo",
    "userType":"User",
    "status":true,
    "createBy":"admin",
    "modifiedBy":null,
    "createDate":1422115200000,
    "modifiedDate":null,
    "lastLoginDate":null
  }
}
</pre>
        </td>
        <td>登录成功.</td>
    </tr>
   </table>