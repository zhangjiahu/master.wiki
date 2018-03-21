# 馒头金融APP接口API

# <h2 id="0-0">目录</h2>


* [4.我的](#4)

* [4.1 发送短信验证码接口](#4-1)
* [4.2 用户注册 ](#4-2)
* [4.3 用户登录接口](#4-3)
* [4.4 获取已登录人注册信息](#4-4)
* [4.5 退出系统](#4-5)
* [4.6 获取个人账户汇总接口](#4-6)
* [4.7 个人外汇持仓订单（个人订单和高手跟单合并）接口](#4-7)
* [4.8 上传个人图片接口](#4-8)
* [4.9 修改昵称接口](#4-9)
* [4.10 修改密码接口](#4-10)
* [4.11 修改手机号码接口](#4-11)
* [4.12 【查看详情】获取账户信息接口](#4-12)
* [4.13 【查看详情】获取用户交易记录接口](#4-13)
* [4.14 【查看详情】-【高手跟单】获取用户高手历史跟单接口](#4-14)
* [4.15 【查看详情】-【高手跟单】获取当前跟单列表](#4-15)
* [4.16 【查看详情】获取用户高手跟单详情接口](#4-16)
* [4.17 【查看详情】获取充值记录接口](#4-17)
* [4.18 【订单交易】平仓接口](#4-18)
* [4.19 【我的银行卡】根据银行卡号前8位获取银行信息](#4-19)
* [4.20 【我的银行卡】根据个人信息获取银行列表](#4-20)
* [4.21 【我的银行卡】新增我的银行卡信息](#4-21)
* [4.22 【我的银行卡】删除我的银行卡信息](#4-22)
* [4.23 【充值提现】获取入金汇率](#4-23)
* [4.24 【充值提现】获取出金汇率](#4-24)
* [4.25 获取我的默认银行卡信息](#4-25)
* [4.26 修改我的默认银行卡信息](#4-26)
* [4.27 智付入金](#4-27)
* [4.28 出金](#4-28)
* [4.29 出金入金回调接口](#4-29)

* [5.网站（PC端）接口](#4)

* [5.1 （PC端）大额入金接口](#5-1)

---


# <h2 id="4">4.我的</h2>

## <h3 id="4-1">4.1 发送短信验证码接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/sms/sendBunSms
    
说明：发送短信验证码

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|psmsRecnum|手机号码：13429111968|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息：发送成功|String|否|
|data|返回结果|Object|是|

说明：无

```json
{
   "is_succ": true,
   "error_msg": "发送成功",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="4-2">4.2 用户注册  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/signup
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|username|昵称|String|是|
|realName|真实名称|String|是|
|phone|手机号码|String|是|
|id_no|身份证号码|String|是|
|password|登录密码|String|是|
|securityCode|验证码|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

说明：无

**返回码：**

|参数名称|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|102|手机号码不正确|
|104|开户失败 real mt4失败|
|105|获取不到第三方用户信息|
|109|第三方user_id已经绑定过老虎账户|
|117|身份证号码第三方用户名称不能为空|
|303|验证失败|

```json
{
    "is_succ": true,
    "error_msg": "",
    "error_code": 0,
    "data": ""
}
```
---

## <h3 id="4-3">4.3 获取登录认证信息  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/doLogin
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|accountCode|登录账号：13429111968|String|是|
|accountPassword|登录密码：123456|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|sessionId|验证令牌：5E6C6A0EBBC53E5CAA8348F9FCFDFCAD|String|是|
|bunUserid|user_id即，注册人的唯一标示只要作用于老虎外汇|String|是|
|bunPhone|手机号码|String|是|
|bunIdno|身份证号码|String|是|
|bunUsername|张子敬|String|是|
|bunAccountuuid|登录账户的唯一标示|String|是|
|bunMt4id|MT4的登录id|String|是|
|bunAttestation|是否实名认证，默认为0，即未认证|String|是|
|bunImgeurl|个人图片链接URL|String|是|

说明：无

```json
{
   "is_succ": true,
   "error_msg": "登录成功！",
   "error_code": 0,
   "data":    {
      "sessionId": "5E6C6A0EBBC53E5CAA8348F9FCFDFCAD",
      "bunUserid": "2A14EEDFF128452888BF0EAA5928BBA9",
      "bunPhone": "13429111968",
      "bunIdno": "340827198810214931",
      "bunUsername": "张子敬",
      "bunAccountuuid": "2A14EEDFF128452888BF0EAA5928BBA9",
      "bunMt4id": "501090",
      "bunAttestation": "0",
      "bunImgeurl": "http://yuanchuanghui.oss-cn-hangzhou.aliyuncs.com/Images/2016/09/14746117314451J~HMW{[VCP@5Z@[U30@V@OS.png"
   }
}
```
---

## <h3 id="4-4">4.4 获取已登录人注册信息  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/doCurrentInfo
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：5E6C6A0EBBC53E5CAA8348F9FCFDFCAD|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|sessionId|验证令牌：5E6C6A0EBBC53E5CAA8348F9FCFDFCAD|String|是|
|bunUserid|user_id即，注册人的唯一标示只要作用于老虎外汇|String|是|
|bunPhone|手机号码|String|是|
|bunIdno|身份证号码|String|是|
|bunName|真实姓名|String|是|
|bunUsername|用户昵称|String|是|
|bunName|用户真实姓名|String|是|
|bunAccountuuid|登录账户的唯一标示|String|是|
|bunMt4id|MT4的登录id|String|是|
|bunAttestation|是否实名认证，默认为0，即未认证|String|是|
|bunImgeurl|个人图片链接URL|String|是|

说明：无

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    {
      "sessionId": "5E6C6A0EBBC53E5CAA8348F9FCFDFCAD",
      "bunUserid": "2A14EEDFF128452888BF0EAA5928BBA9",
      "bunPhone": "13429111968",
      "bunIdno": "340827198810214931",
      "bunUsername": "张子敬",
      "bunName": "张子敬",
      "bunAccountuuid": "2A14EEDFF128452888BF0EAA5928BBA9",
      "bunMt4id": "501090",
      "bunAttestation": "0",
      "bunImgeurl": "http://yuanchuanghui.oss-cn-hangzhou.aliyuncs.com/Images/2016/09/14746117314451J~HMW{[VCP@5Z@[U30@V@OS.png"
   }
}
```
---

## <h3 id="4-5">4.5 退出系统  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/doLogout
    
说明：退出系统

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：5E6C6A0EBBC53E5CAA8348F9FCFDFCAD|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

说明：无

```json
{
   "is_succ": true,
   "error_msg": "退出成功",
   "error_code": 0,
   "data": ""
}
```
---
