##### 小麦品种查询系统
###### 注意事项：
1. 控制器方发：App\Http\Controllers\admin（注意不要在控制器中写sql语句）
2. 模型层：操作数据库，返回控制器（如果有需要在控制器中处理数据）
3. 控制器返回前台数据用公共函数（Helpers/function.php）中的responseToJson(code,msg,result)返回。
4. 前台element组件写在resources/assets/
