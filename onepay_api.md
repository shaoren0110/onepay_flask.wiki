## 1.登录验证
http提交方式 post   
地址 http://www.longint.cn/api/login    
josn  
       {  
	"name":"nihao",  
	"password":"123456"  
       }  
return  
       {
           "error": 1
       }  
       0 代表用户名密码正确 1 代表用户名没有注册 2 代表密码错误