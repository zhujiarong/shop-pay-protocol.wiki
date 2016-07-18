# Webei Pay Protocol

## Reference
* Domain
	* pay.webei.cn
* Common Req Params
	*  `timestamp` 时间戳
	*  `signature` 签名
	
	

#### Pay.Req 支付请求

	router: /pay/order/shop
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
 `amount`   		 |string   | YES | 订单金额
 `out_trade_no`   |string   | YES | 商户订单号
 `buy_id`			 |int      |YES  |购买者微贝id
 `channel_id`		 |int		 |YES  |商户微贝id
 `brief`    		 |string   | YES | 订单简介
 `type`    		 |int      |FALSE | 支付类型 0 成返回json，1 成功返回二维码base64图片,`default type = 0`


#### Pay.Resp


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | `code=200`成功
`appid`   		|string   | FALSE | 微信商户id
`timestamp`   	|string   | FALSE |微信时间戳
`nonce_str`   	|string   | FALSE | 微信随机字符
`package`   		|string   | FALSE | 微信预付费id
`sign_type`   	|string   | FALSE | 微信加密类型
`pay_sign `   	|string   | FALSE | 微信签名
`data`   	|string   | FALSE | 微信二维码支付图片的base64字符串，`type=1`的时候返回
`err`   	|string   | FALSE | 错误信息


#### Query.Req 查询商户余额

	router: /pay/user/balance
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`channel_id`   		 |int   | YES | 商户微贝id
`type`   		 		 |int   | YES | 0：可提现金额   1：冻结金额，默认为0


#### Query.Resp


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`data`   	|string   | FALSE | 余额
`err`   	|string   | FALSE | 错误信息


#### Add.Req 添加商户

	router: /pay/user/addchannel
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`channel_id`   		 |int   | YES | 商户微贝id


#### Add.Resp


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息


#### Recent.Req 获取最近7天信息

	router: /pay/user/recent
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`channel_id`   		 |int   | YES | 商户微贝id


#### Add.Resp

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息
`data`   	|RecentInfo   | FALSE | 错误信息

####  RecentInfo

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`recent_cash`   	|float64   |YES | 商户7天的提现收入
`channel_cash`   	|float64   |YES | 商户可提现余额
`channel_uncash`   	|float64   |YES | 商户不可提现余额
`orders`   	        |OrderInfo[]   | FALSE | 错误信息

####  OrderInfo

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`trade_number `   	|string   |YES | 支付订单号
`extend_number `   	|string   |YES | 电商订单号
`wx_out_trade_no `   	|string   | YES | 微信订单号
`amount `   	|float64   |YES |金额
`time `   	|string   |YES | 订单支付成功日期

#### Withdraw.Req 提现

	router: /pay/withdraw
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`channel_id`   		 |int      | YES | 商户微贝id
`account_id`   		 |int      | YES | 提现方式id
`amount`   		 |string   | YES | 订单金额


#### Withdraw.Resp


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息

#### Records.Req 提现记录

	router: /pay/withdraw/records
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`channel_id`   		 |int   | YES | 商户微贝id
`size`   		 |int   | FALSE | 请求条目数，默认为10条
`page`   		 |int   | FALSE | 请求的页码，默认为第1页，最小为1


#### Records.Resp


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息
`totalpage`   	|int   | FALSE | 总页数
`data`   	|UserCash[]   | FALSE | 提现记录


#### UserCash:


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`total_fee`   	|float64  |YES | 提现总金额
`poundage_fee`  |float64  |YES | 提现扣除的手续费
`reality_fee`   |float64  |YES | 提现成功真实金额
`account_id `   |int      |YES | account_id
`account_msg`   |string   |YES | 打款账户的信息留存
`time`   	|string   |YES | 提现申请时间


#### Records.Req 增加提现方式

	router: /pay/withdraw/account/add
	method: post

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`channel_id`   		 |int   | YES | 商户微贝id
`bank_code`   		 |string   | FALSE | 银行编号
`bank_company_name`  |string   | FALSE | 银行卡开卡公司名
`bank_open_name`     |string   | FALSE | 个人银行卡开户名
`bank_opening`       |string   | FALSE | 开户行
`bank_account`   	 |string   | FALSE | 银行账号 
`wx_openid`   		 |string   | FALSE | 微信openid
`wx_nickname`        |string   | FALSE | 微信昵称
`account_state`        |int   | FALSE | 类型 默认 0 微信，1 个人银行 2 公司对公

#### Records.Resp

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息
`data`   	|int      | FALSE | 添加成功的提现方式的account_id


#### Records.Req 删除提现方式

	router: /pay/withdraw/account/delete
	method: post

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`account_id`   		 |int   | YES | 提现方式id

#### Records.Resp

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息
`data`   	|int      | FALSE | 被删除的提现方式account_id


#### Records.Req 认证提现方式

	router: /pay/withdraw/account/certify
	method: post

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`account_id`   		 |int   | YES | 提现方式id

#### Records.Resp

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息

#### Records.Req 提现方式列表

	router: /pay/withdraw/accounts
	method: post

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`channel_id`   		 |int   | YES | 商户微贝id
`type`   		 |int   | YES | 默认 0:全部; 1:返回通过认证
`size`   		 |int   | FALSE | 请求条目数，默认为10条
`page`   		 |int   | FALSE | 请求的页码，默认为第1页，最小为1

#### Records.Resp

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息
`totalpage`   	|int   | FALSE | 总页数
`data`   	|AccountInfo[]   | FALSE | 提现记录

#### AccountInfo:

Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`id`   	|int  |YES | account_id
`bank_code`  |int  |YES | 银行编号
`bank_company_name`   |string  |YES | 银行卡开卡公司名
`bank_open_name`   |string      |YES | 个人银行卡开户名
`bank_opening`   |string   |YES | 开户行
`bank_account`   	|string   |YES | 银行账号 
`wx_openid`   	|string   |YES | 微信openid
`wx_nickname`   	|string   |YES | 微信昵称

#### Unfreeze.Req 金额解冻

	router: /pay/order/unfreeze
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`wx_trade_no`   |string   | YES | 订单号


#### Unfreeze.Resp


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息


#### Refund.Req 退款

	router: /pay/refund
	method: post


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`wx_trade_no`   |string   | YES | 订单号
`amount`   		 |string   | YES | 订单金额


#### Refund.Resp


Field        | type         |Nec? | Describe
-------------|---------|-----|---------
`code`   	|string   |YES | 200:成功
`err`   	|string   | FALSE | 错误信息
