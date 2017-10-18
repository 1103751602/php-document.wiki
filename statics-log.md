# 游戏统计日志收集 api文档

```code
正式服务器地址是 http://log.4gvv.com/api/log/
api接口全部为小写
注:为了保证签名一致,本文档中所列出的api参数都必传,没有可以指定默认值或者''值
```

返回json格式参考:
```code
{
   "error":0,   -  错误代码,非0为失败/错误
   "msg":"添加成功!", - 错误信息
}
```

常用错误码:
```code
{
   0    - 没错误
   1001 - 签名参数为空
   1002 - 签名过期,每个签名有效时间为2分钟
   1003 - 签名错误
   3000 - 内部服务器错误
}
```

签名:
```code
除sign 参数的所有参数按照升序排序,然后按照以下格式进行md5加密,下面为php例子
md5(md5(urldecode("name=value&time=123456&game_id=game_id")) . "秘钥");
注意:android和ios中的null需要转变为'',否则有可能导致两边签名不一致
签名时中文需要decode
```

## 目录
1. [打开](#1-open)
2. [注册](#reg)
3. [登录和选服登录](#login)
4. [创建订单](#orders)
5. [更新订单](#upOrders)
6. [角色等级](#level)


<a name="1-open"></a>
## 1. 打开

名称：
```code
open
```
参数：
```code
game_id  -  游戏id,必传
channel  -  渠道,必传
cps_id  -  子渠道
os  -  操作系统,(ios, android,other),必传
device - 设备类型,如:OPPO-OPPOR9s,必传
serial - 设备唯一标识,android传serial,ios传idfa,必传
idfa - 只需要ios传,android 默认为空
carrier - 移动运营商,(移动,联通,电信,其它)
network - 网络(wifi,2G,3G,4G,其它)
ip - ip地址,必传
continent - 用户所在大洲(亚洲,北美洲等简写,亚洲为AS)
country - 国家简写大写字母,如中国为CHN
region - 省份拼音,首字母大写,如广东(Guangdong)
city - 城市拼音,首字母大写,如广州(Guangzhou)
sdk_ver - sdk版本号,必传
is_stats - 是否统计,默认为1
t - 当前时间戳,必填
sign - 签名
```

返回：
```code
{
      "error": "",      
      "msg": ''
}
```

<a name="reg"></a>
## 2. 注册

名称：
```code
reg
```

参数：
```code
game_id  -  游戏id,必传
channel  -  渠道,必传
account - 用户账号,必传
cps_id  -  子渠道
os  -  操作系统,(ios, android,other),必传
device - 设备类型,如:OPPO-OPPOR9s,必传
serial - 设备唯一标识,android传serial,ios传idfa,必传
idfa - 只需要ios传,android 默认为空
mobile - 手机号
ip - ip地址,必传
continent - 用户所在大洲(亚洲,北美洲等简写,亚洲为AS)
country - 国家简写大写字母,如中国为CHN
region - 省份拼音,首字母大写,如广东(Guangdong)
city - 城市拼音,首字母大写,如广州(Guangzhou)
sdk_ver - sdk版本号,必传
is_stats - 是否统计,默认为1
t - 当前时间戳,必填
sign - 签名
```

返回：
```code
{
      "error": 0,      
      "msg": 'dd',   
}
```

<a name="login"></a>
## 3. 登录和选服登录

名称：
```code
login
注:刚注册的用户第一次进入游戏服务器也需要调用选服登录接口
```

参数：
```code
game_id  -  游戏id,必传
channel  -  渠道,必传
account - 用户账号,必传
cps_id  -  子渠道
os  -  操作系统,(ios, android,other),必传
device - 设备类型,如:OPPO-OPPOR9s,必传
serial - 设备唯一标识,android传serial,ios传idfa,必传
idfa - 只需要ios传,android 默认为空
server_id - 服务器id,选服登录时为必传,其它为空
carrier - 移动运营商,(移动,联通,电信,其它)
network - 网络(wifi,2G,3G,4G,其它)
role_id - 角色id,必传
ip - ip地址,必传
continent - 用户所在大洲(亚洲,北美洲等简写,亚洲为AS)
country - 国家简写大写字母,如中国为CHN
region - 省份拼音,首字母大写,如广东(Guangdong)
city - 城市拼音,首字母大写,如广州(Guangzhou)
sdk_ver - sdk版本号,必传
is_stats - 是否统计,默认为1
t - 当前时间戳,必填
sign - 签名
```

返回：
```code
{
      "error": 0,      
      "msg": 'dd',   
}
```

<a name="orders"></a>
## 4. 创建订单

名称：
```code
orders
```

参数：
```code
game_id  -  游戏id,必传
channel  -  渠道,必传
account - 用户账号,必传
cps_id  -  子渠道
os  -  操作系统,(ios, android,other),必传
device - 设备类型,如:OPPO-OPPOR9s,必传
serial - 设备唯一标识,android传serial,ios传idfa,必传
idfa - 只需要ios传,android 默认为空
server_id - 服务器id,选服登录时为必传,其它为空
role_id - 角色id,必传
ip - ip地址,必传
sdk_ver - sdk版本号,必传
is_stats - 是否统计,默认为1

trade_id - cp 订单号,必传
appgame_order_id - 任玩游戏订单号,必传
currency - 货币单位,人民币为CNY,必传
product_name - 产品名称,必传
amount - 实际付费金额,为0
amount_in_currency - 商品金额
payment_agent - 
payment_method - 支付方式
balance_amount - 余额
provider_amount - 渠道金额
txn_id - 
sandbox - 是否沙盒数据
created_at - 创建时间


t - 当前时间戳,必填
sign - 签名
```

返回：
```code
{
    "tid":0, - 直播id
    "img":"", - 如果有上传图片,会返回图片的url
    "error_code": 0
}
```

<a name="upOrders"></a>
## 5. 更新订单

名称：
```code
upOrders
```

参数：
```code
game_id - 游戏id,必填
appgame_order_id - 任玩游戏订单id,必填
completed_at - 完成时间
canceled_at - 取消时间
status - 状态, COMPLETE-完成, CANCELED-取消
t - 当前时间戳,必填
sign - 签名
```

返回：
```code
{
    "error_code": 0,
    "msg":""
}
```

<a name="level"></a>
## 6. 角色等级

名称：
```code
level
```

参数：
```code
game_id - 游戏id,必填
channel - 渠道,必填
account - 账号,必填
cps_id - 子渠道号
level_num - 等级,必填
server_id - 服务器id,必填
role_id - 角色id,必填
t - 当前时间戳,必填
sign - 签名
```

返回：
```code
{
    "error_code": 0,
    "msg":""
}
```
