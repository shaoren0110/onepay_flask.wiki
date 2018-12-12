## 1.登录验证
http提交方式 post   
地址 http://www.longint.cn/api/login    
数据格式 json  
       {  
	"name":"nihao",  
	"password":"123456"  
       }  
服务器返回  
       {
           "error": 1
       }  
       0 代表用户名密码正确 1 代表用户名没有注册 2 代表密码错误

## 2.提交支付信息
http提交方式 post   
地址 http://www.longint.cn/api/onepay  
数据格式 json    
{  
	"time":"2018/12/11 13:45:00",  
	"type":"1",  
	"money":"1.00"    
}  
type 1 支付宝 2 微信  
服务器返回    
       {  
           "error": 0  
       }    
       0 成功 1 失败  

## 3.清除支付标志(由于目前简单由支付标志判断是否支付成功)  
http提交方式 get     
地址 http://www.longint.cn/api/clear    
服务器返回    
       {
           "error": 0  
       }  