
# 承兑商APP端API 设计文档
* [1.登陆](#登陆)
* [2.注册](#注册)
* [3.忘记密码](#忘记密码)
* [4.审核状态](#审核状态)
* [5.抢单](#抢单)
* [6.支付](#支付)
* [7.订单](#订单)
* [8.个人设置](#个人设置)
	* [1.个人设置信息](#个人设置信息) 
	* [2.推送设置](#推送设置) 
	* [3.收款账户信息](#收款账户信息) 
	* [4.身份认证](#身份认证) 
* 	[9.退出](#退出)
*  [10.session验证](#session验证)

****
所有的请求的header应该带有session的信息，这个还没有考虑好，所以请求里面还没有写。

****

## 1. 登陆
  
```
url：otc/login
method：post
request body：
{
	phone:"13112345678",
	email:"123@163.com",
	password:"123456"
}
response
{
	uid:1,
	user_status: "success",
	audit_status: “audited”
} 
状态字段值
uid：主键
user_status: success,failed//登陆状态值，成功，失败
aduit_status: audited,unaudited//已审核,未审核 
```
## 2. 注册
	
  
```
url: otc/register
method: post
request body
{
	phone:"13112345678",
	email:"123@163.com",
	password:"123456qwe"
}

response body
成功返回
{
	status:"success",
}
失败返回
{
	errCode:"10001",
	errMsg:"phone number is already exist",
}
status: 状态返回 
errCode:错误码
errMsg: 错误信息描述
```
## 3. 忘记密码

忘记密码使用应该是邮箱或者手机号，发送随机数给对应的手机或者邮箱
	
**获取验证码**
```
url: otc/verification/codes
method: post
request body
{
	account:"13112345678"
}
account: 可以为邮箱或者手机号

response:
{
	status:"success"	
}
status: 验证码发送成功状态,success,failed
```
**确认输入验证码是否正确**
```
url: otc/verification/verify/codes
method: post
request body
{
	account:"13112345678"
	code:"123456"
}

response:
{
	status:"success"
}

status：验证码是否正确，success，failed
```

```
修改密码
url: otc/{uid}/update-password
method: PUT
request body
{
	account:"13112345678",
	password:"asdfqwer1234"
}

response body 
{
	status:"success"
}
```

## 4. 审核状态

**获取审核状态**
```
url: otc/audit?uid=123
method: get
request param
uid : 登陆用户的id

response body:
{
	audit_status: “unaudited”
}
```
## 5. 抢单
1. 抢单列表
	方案：
		使用websocket推送
		使用自动接单，订单不会推送到此界面

推送消息格式
```
{
	order_id:"123123123123",
	user_id:"123",
	user_nickname:"sk",
	quantity:123,
	price:6.5,
	order_status:"unpaid",
	merchant_order_type:"2"
	pay_type:"1",
	name:"",
	bank_account:"",
	bank:"",
	bankBranch:"",
	gr_code:"",
	create_timestamp:15144444444
}
order_id: 订单id
user_id: 用户id
user_nickname: 用户昵称
quantity：订单数量
price: 订单价格
order_status:订单状态
merchant_order_type：承兑商订单类型 （1:buy 2:sell）
承兑商订单类型为1时，下面的字段会有值
pay_type: 支付类型 1:银行卡 2:微信 3:支付宝
name:账户名(支付宝,微信)
bank_account: 银行卡账号
bank：所属银行
bankBranch: 银行分行
gr_code: 二维码地址
```

**接受订单**
```
url: otc/orders/accept/{order_id}
method: post

path value:
order_id: 订单id

request body:
{
	uid:""
}

订单接受成功
{
	status:"success"
}
```


**取消订单**
```
url: otc/orders/cancel/{order_id}
method: post

path value:
order_id: 订单id

订单取消成功
{
	status:"success"
}

```
**订单确认收款**
```
url: otc/orders/verify/{order_id}
method: post

path value:
order_id: 订单id

订单确认收款成功
{
	status:"success"
}
```



## 6.支付

**去付款**
二次输入密码确认,订单信息里面会有支付的信息
```
url: otc/orders/pay/{order_id}
method: post

path value:
order_id: 订单id

订单确认收款成功
{
	status:"success"
}
```

**确认付款成功**
```
url: otc/orders/pay-success/{order_id}
method: post

path value:
order_id: 订单id

订单确认收款成功
{
	status:"success"
}
```

## 7.订单
**订单列表数据获取**
可能需要支持字段搜索
```
url: otc/orders
method: get

request param:

merchant_order_type:承兑商订单类型（1:buy 2:sell）
sort_filed: 1：抢单时间 2: 完成时间


response body:
{
[
	order_id:"",
	order_status:"1",
	user_id:"123",
	user_nickname:"sk",
	quantity:123,
	price:6.5,
	order_status:"unpaid",
	merchant_order_type:"2",
	grap_timestamp:15115151151
	accomplish_timestamp:""
]
}
order_id: 订单id
user_id: 用户id
user_nickname: 用户昵称
quantity：订单数量
price: 订单价格
order_status:订单状态
merchant_order_type：承兑商订单类型 （1:buy 2:sell）
grap_timestamp: 抢单时间
accomplish_timestamp: 订单完成时间
```

## 8. 个人设置

### 1.个人设置信息
**获取个人设置信息**
```
url： otc/infos/{uid}
method: get

path value:
uid: 用户id

response body:
{
	nickname:"sk",
	available_count:0
	frozen_count:12345
	total_count:12345
}
```
**修改昵称**
```
url: otc/infos/{uid}
method: put

path value:
uid: 用户id

request body:
{
	nickname: "sk1"
}

修改成功返回
response body:
{
	status:"success"
}
```

### 2.推送设置
**获取推送设置信息**
```
url: otc/settings/{uid}
method: get

path value:
uid:用户id

response body:
{
	push_status:1
}
push_status:推送状态(1:开启，0:关闭)
```
**修改推送设置**
```
url: otc/settings/{uid}
method: put

path value:
uid:用户id

request body:
{
	push_status:0
}

修改成功返回
response body:
{
	status:"success"
}
```
### 3. 收款账户信息
**获取收款账户信息**
```
url: otc/settings/payment-account/{uid}
method: get

path value:
uid: 用户id

response body:
{
	[
		id:1,
		uid:1,
		pay_type:1
		name: ""
		bank_account: "6666" 
		bank："招商银行"
		bankBranch: "上海分行"
		gr_code: ""
	],	
	[
		id: 2,
		uid:1,
		pay_type:2
		name: "sky"
		bank_account: ""
		bank：""
		bankBranch: ""
		gr_code: "http://code.img"
	],
	[
		id: 3,
		uid:1,
		pay_type:3
		name: "sky"
		bank_account: ""
		bank：""
		bankBranch: ""
		gr_code: "http://code.img"
	]
}
id: 主键，无实际意义
pay_type: 支付类型 1:银行卡 2:微信 3:支付宝
name:账户名(支付宝,微信)
bank_account: 银行卡账号
bank：所属银行
bankBranch: 银行分行
gr_code: 二维码地址
```


**添加收款账户信息**

```
url: otc/settings/payment-account/{uid}
method: post

path value:
uid: 用户id

request body:
{
	pay_type:3
	name: "sky"
	bank_account: ""
	bank：""
	bankBranch: ""
	gr_code: "http://code.img"
}
pay_type: 支付类型 1:银行卡 2:微信 3:支付宝
name:账户名(支付宝,微信)
bank_account: 银行卡账号
bank：所属银行
bankBranch: 银行分行
gr_code: 二维码地址

添加成功返回
response body:
{
	status: "success"
}
```
**修改收款账户信息**
需要先确定是否有正在进行的订单，如果有不允许修改
```
url: otc/settings/payment-account/{uid}
method: put

path value:
uid: 收款账号信息主键

request body:
{
	id:1
	pay_type:3,
	name: "sky",
	bank_account: "",
	bank："",
	bankBranch: "",
	gr_code: "http://code.img"
}
id: 收款账号信息主键
pay_type: 支付类型 1:银行卡 2:微信 3:支付宝
name:账户名(支付宝,微信)
bank_account: 银行卡账号
bank：所属银行
bankBranch: 银行分行
gr_code: 二维码地址

修改成功返回
response body:
{
	status: "success"
}
```
**删除收款账户信息**
需要先确定是否有正在进行的订单，如果有不允许删除
```
url: otc/settings/payment-account/{uid}
method: delete

path value:
uid: 用户id 

request body:
{
	id: 1
}
id: 收款账号信息主键

删除成功返回
response body:
{
	status: "success"
}
```
### 4. 身份认证
**获取身份认证信息**
```
url: otc/settings/identity/{uid}
method: get

response body:
{
	phone:"13112345678",
	email:"123@163.com",
	idcard: 1234123123123123
	
}
phone: 手机号
email: 邮箱
idcard：身份证号
```

**添加身份认证信息**
```
url: otc/settings/identity/{uid}
method: post

path value:
uid: 用户id

request body:
{
	phone:"13112345678",
	email:"123@163.com",
	idcard: 1234123123123123
}
phone: 手机号
email: 邮箱
idcard：身份证号
```

**修改身份认证信息**
修改手机号或者邮箱的认证信息？不确定是否需要
```
url: otc/settings/identity
method: put

```

## 9.退出

```
url: otc/logout
method: post

response body:
{
	status: "success"
}
```

## 10.session验证

```
url: otc/verification/sessions/{uid}
method: get

response body:
{
	expire: "0"
}
expire: 是否过期，1：过期 0：未过期
```