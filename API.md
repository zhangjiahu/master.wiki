# 馒头金融APP接口API

# <h2 id="0-0">目录</h2>

* [1.首页](#1)

>* [1.1 获取跟单高手列表接口](#1-1)
* [1.2 复制高手接口](#1-2)
* [1.3 取消复制高手(会强平所有定单)接口](#1-3)
* [1.4 取消复制高手(并跟随高手平仓)接口 （无）](#0-0)
* [1.5 获取高手详细信息接口](#1-5)
* [1.6 获取高手历史平仓数量（数据统计中圆形图）接口](#1-6)
* [1.7 获取高手详细信息（走势图）接口](#1-7)
* [1.8 获取高手当前交易接口](#1-8)
* [1.9 获取高手历史交易接口](#1-9)
* [1.10 获取轮播图接口](#1-10)
* [1.11 获取高手简介信息接口](#1-11)

* [2.微盘](#2)

>* [2.1 获取全部交易品种汇总](#2-1)
* [2.2 新增交易品种信息](#2-2)
* [2.3 获取交易品种列表信息](#2-3)
* [2.4 删除交易品种信息](#2-4)
* [2.5 获取交易品种详情接口](#2-5)
* [2.6 交易品种详情中K线图获取交易历史记录](#2-6)
* [2.7 【订单交易】开仓或者建仓接口](#2-7)
* [2.8 修改止盈止损接口](#2-8)
* [2.9 获取用户所在组点差配置](#2-9)

* [3.发现](#3)

>* [3.1 获取发现功能列表接口](#3-1)
* [3.2 获取发现功能内容接口](#3-2)
* [3.3 获取行情分析接口](#3-3)
* [3.4 获取行情分析详细内容接口](#3-4)

* [4.我的](#4)

>* [4.1 发送短信验证码接口](#4-1)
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

>* [5.1 （PC端）大额入金接口](#5-1)

---

# <h2 id="1">首页</h2>

## <h3 id="1-1">1.1 获取跟单高手列表接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/getMasterList
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|page|分页|Integer|是|
|pagesize|取多少条|Integer|是|

说明：page每次返回会自动加1。

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|bunmtUsercode|高手码|String|是|
|bunmtUsername|高手昵称|String|是|
|bunmtAvatarpath|高手图片|String|是|
|bunmtMaxretract|最大回撤|Double|是|
|bunmtProfitrate|收益率|Double|是|
|bunmtWeekrate|7日变化率|Integer|是|
|bunmtHistorysum|历史复制人数|Integer|是|
|bunmtMinamount|最少复制金额|Double|是|

说明：请求成功以后才会返回，无需登录

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "num": 3,
   "page": 1,
   "pagesize": 10,
   "data":    [
            {
         "bunmtUsercode": "705694",
         "bunmtUsername": "testSonggaV_G1",
         "bunmtAvatarpath": "http://demo.tigerwit.com/avatar/705694_150.jpg",
         "bunmtMaxretract": 0,
         "bunmtProfitrate": 0,
         "bunmtWeekrate": 0,
         "bunmtHistorysum": 25,
         "bunmtMinamount": 100
      },
            {
         "bunmtUsercode": "1269759",
         "bunmtUsername": "testSonggaV_G0",
         "bunmtAvatarpath": "http://demo.tigerwit.com/avatar/1269759_150.jpg",
         "bunmtMaxretract": 0,
         "bunmtProfitrate": 0,
         "bunmtWeekrate": 0,
         "bunmtHistorysum": 55,
         "bunmtMinamount": 1000
      },
            {
         "bunmtUsercode": "9930",
         "bunmtUsername": "zhangjiahu",
         "bunmtAvatarpath": "http://demo.tigerwit.com/avatar/9930_150.jpg",
         "bunmtMaxretract": 0,
         "bunmtProfitrate": 0,
         "bunmtWeekrate": 0,
         "bunmtHistorysum": 0,
         "bunmtMinamount": 500
      }
   ]
}
```
---

## <h3 id="1-2">1.2 复制高手接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/getCopyMaster
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token：2404256F2002FBE8257BB407C67877E8|String|是|
|amount|跟随(购买)金额RMB|String|是|
|from_id|高手user_code|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

说明：无
**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|复制成功|
|2|复制资金不足|
|4|系统错误|
|9|不能复制自己|
|101|传递参数错误|
|105|获取不到第三方用户信息|
|300|请求错误|
|303|验证失败|
|400|复制失败|
|405|复制的不是高手|
|406|不能重复提交|
|407|复制高手不得少于复制高手的最低金额|
|408|你已经复制过该高手，请取消跟随再复制|

```json
{
    "is_succ": true,
    "error_msg": "复制成功",
    "error_code": 0,
    "data": ""
}
```
---

## <h3 id="1-3">1.3 取消复制高手(会强平所有定单)  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/cancelCopy
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token：2404256F2002FBE8257BB407C67877E8|String|是|
|from_id|高手user_code|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|order_id|入库定单id|Integer|是|
|from_id|复制高手的高手id|String|是|
|username|高手名称|String|是|
|total_profit|累计收益|Double|是|
|usd_asset|高手分成|Double|是|
|balance|结余金额|Double|是|

说明：无
**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|取消复制成功|
|101|传递参数错误|
|105|获取不到第三方用户信息|
|106|不存在跟单关系|
|107|非交易时段不能取消|
|300|请求错误|
|303|验证失败|
|400|解除复制高手并强平失败|

```json
{
    "is_succ": true,
    "error_msg": "取消复制高手成功",
    "error_code": 0,
    "data": {
        "order_id": 14,
        "from_id": "1655",
        "username": "wumo",
        "total_profit": 0,
        "usd_asset": 0,
        "balance": 1061.93
    }
}
```
---

## <h3 id="1-5">1.5 获取高手详细信息  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/getMasterInfo
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|user_code|高手user_code|String|是|
|sessionId|登录认证token|String|否|

说明：sessionId不为空且有效时候，可以获取高手是否已经跟单，默认未跟单。

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|username|高手名称|String|是|
|usercode|高手usercode|Integer|是|
|min_copy_amount|最少复制金额|Double|是|
|history_sum|历史复制人数|Integer|是|
|total_profit|总收益|Double|是|
|max_retract|最大回撤|Double|是|
|split_ratio|分成比例|Double|是|
|last_profit_close_rate|准确率|Double|是|
|last_max_volume|最大开仓|Double|是|
|last_total_close|总平仓|Integer|是|
|win_count|总盈利订单|Integer|是|
|lose_count|总亏损订单|Integer|是|
|avg_position_time|平均持仓时间|String|是|
|win_sell_count|成功的做空交易|Integer|是|
|win_buy_count|成功的做多交易|Integer|是|
|last_profit_rate|上一交易日收益率|Double|是|
|last_week_profit_rate|近7日收益率|Double|是|
|avg_month_close|月平均交易笔数|Double|是|
|avatar_path|高手图片|String|是|
|isCopy|是否已经复制跟单：0 跟单；1 未跟单|String|是|


说明：无
**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|请求成功|
|101|传递参数错误|
|300|请求错误|
|303|验证失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    {
      "user_code": "9930",
      "username": "zhangjiahu",
      "max_retract": 0,
      "profit_rate": null,
      "last_week_copy_rate": null,
      "history_sum": 0,
      "min_copy_amount": 500,
      "total_profit": 0,
      "split_ratio": 20,
      "last_profit_close_rate": 0,
      "last_max_volume": 0,
      "last_total_close": 0,
      "win_count": 0,
      "lose_count": 0,
      "avg_position_time": "0天00时00分",
      "win_sell_count": 0,
      "win_buy_count": 0,
      "last_profit_rate": 0,
      "last_week_profit_rate": 0,
      "avg_month_close": 0,
      "avatar_path": "http://demo.tigerwit.com/avatar/9930_150.jpg",
      "isCopy": "1"
   }
}
```
---

## <h3 id="1-7">1.7 获取高手详细信息（走势图）  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/getMasterLineChart
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|from_id|高手user_code|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|timestamp|时间戳|Integer|是|
|value|收益率(百分比)|Double|是|

说明：无

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|请求成功|
|101|传递参数错误|
|300|请求错误|
|303|验证失败|

```json
{
    "is_succ": true,
    "error_msg": "",
    "error_code": 0,
    "line_chart": [
        {
            "timestamp": 1418572800,
            "value": 2.46
        },
        {
            "timestamp": 1418659200,
            "value": 2.46
        },
        {
            "timestamp": 1448985600,
            "value": 270.45
        },
        {
            "timestamp": 1449072000,
            "value": 273.58
        }
    ]
}
```
---

## <h3 id="1-8">1.8 获取高手当前交易  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/getMasterOrder
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|from_id|高手user_code|String|是|
|page|分页|Integer|是|
|pagesize|取多少条|Integer|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|num|总条数|Integer|是|
|data|返回结果|Object|是|
|symbol|交易品种（英文）|String|是|
|symbol_cn|交易品种（中文）|String|是|
|action|买入：0，卖出：1|Integer|是|
|position_time|距离现在的时间 时间戳 秒数|Integer|是|
|close_price|平仓价格 (金钱)|String|是|
|open_price|开仓价格 (金钱)|String|是|
|profit|收益率 (百分比)|String|是|
|points|盈亏点数|String|是|
|order_id|老虎订单id|Integer|是|

说明：无

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|请求成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|验证失败|

```json
{
    "is_succ": true,
    "error_msg": "",
    "num": 8,
    "data": [
        {
            "position_time": 62289255,
            "profit": "5.61",
            "symbol": "EURUSD",
            "symbol_cn": "欧元美元",
            "points": "51",
            "open_price": "1.37508",
            "close_price": "1.37457",
            "order_id": -995000,
            "action": 1
        }
    ]
}
```
---

## <h3 id="1-9">1.9 获取高手历史交易  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/getMasterHistory
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|from_id|高手user_code|String|是|
|page|分页|Integer|是|
|pagesize|取多少条|Integer|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|num|总条数|Integer|是|
|data|返回结果|Object|是|
|symbol|交易品种|String|是|
|symbol_cn|交易品种（中文）|String|是|
|action|买入：0，卖出：1|Integer|是|
|ago|持仓时间 时间戳 秒数|Integer|是|
|position_time|距离现在的时间 时间戳 秒数|Integer|是|
|close_price|平仓价格 (金钱)|String|是|
|open_price|开仓价格 (金钱)|String|是|
|profit|收益率 (百分比)|String|是|
|points|盈亏点数|String|是|
|order_id|老虎订单id|Integer|是|
|close_type|平仓类型 手动平仓：0，止损：1，止盈：2，强制：3|Integer|是|
|close_time|平仓时间|String|是|

说明：无

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|请求成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|验证失败|

```json
{
    "is_succ": true,
    "error_msg": "",
    "num": 1115,
    "data": [
        {
            "close_type": 0,
            "position_time": 15744988,
            "ago": 939,
            "profit": "-1.15",
            "symbol": "GBPUSD",
            "symbol_cn": "英镑美元",
            "points": "-115",
            "open_price": "1.53749",
            "close_price": "1.53634",
            "order_id": 17954,
            "action": 0,
            "close_time": "2015-10-11 11:11:11"
        }
    ]
}
```
---

## <h3 id="1-10">1.10 获取轮播图接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/flashview/getFlashviewList
    
说明：无

**请求参数：**

无

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|num|总条数|Integer|是|
|data|返回结果|Object|是|
|flawUuid|轮播图唯一标示|String|是|
|flawIcon|图片地址|String|是|
|flawTitle|轮播标题|String|是|
|flawOrd|排序号|String|是|
|flawOpen|打开方式|String|是|


说明：无

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|请求成功|
|300|请求失败|
|301|请求超时|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    [
            {
         "flawUuid": "A7802D00C8484767ACAECEC6BDD24352",
         "flawIcon": "http://manter.oss-cn-hangzhou.aliyuncs.com/Images/2016/11/14800626210561flower.jpg",
         "flawTitle": "轮播二",
         "flawOrd": 20,
         "flawOpen": "1"
      },
            {
         "flawUuid": "56176D904FB648EC843CEC1C857CBF5B",
         "flawIcon": "http://manter.oss-cn-hangzhou.aliyuncs.com/Images/2016/11/14800626442915QQ图片20160720171249.jpg",
         "flawTitle": "轮播三",
         "flawOrd": 30,
         "flawOpen": "1"
      },
            {
         "flawUuid": "EB01DA452D0D49A4B963E787FC6D4503",
         "flawIcon": "http://manter.oss-cn-hangzhou.aliyuncs.com/Images/2016/11/14800618413612butterfly.jpg",
         "flawTitle": "蝴蝶",
         "flawOrd": 40,
         "flawOpen": "1"
      }
   ]
}
```
---

## <h3 id="1-11">1.11 获取高手简介接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/master/getMasterIntro
    
说明：无

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|bunmtUsercode|高手user_code：9930|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|num|总条数|Integer|是|
|data|返回结果|Object|是|
|bunmtUsercode|高手码|String|是|
|bunmtUsername|高手昵称|String|是|
|bunmtAvatarpath|图片地址|String|是|
|bunmtIntro|高手简介|String|是|

说明：无

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|请求成功|
|300|请求失败|
|301|请求超时|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    {
      "bunmtUsercode": "9930",
      "bunmtUsername": "张加虎",
      "bunmtAvatarpath": "http://demo.tigerwit.com/avatar/9930_150.jpg",
      "bunmtIntro": "<p><span style=\"color: rgb(51, 51, 51); font-family: 宋体; font-size: 14px; line-height: 25px; background-color: rgb(255, 255, 255);\">该书为太极大师<\/span><a class=\"innerlink\" title=\"张志俊\" href=\"http://www.baike.com/sowiki/%E5%BC%A0%E5%BF%97%E4%BF%8A?prd=content_doc_search\" style=\"color: rgb(2, 104, 205); text-decoration: none; font-family: 宋体; font-size: 14px; line-height: 25px; white-space: normal; background-color: rgb(255, 255, 255);\">张志俊<\/a><span style=\"color: rgb(51, 51, 51); font-family: 宋体; font-size: 14px; line-height: 25px; background-color: rgb(255, 255, 255);\">的传奇经历，1974年在<\/span><a class=\"innerlink\" title=\"郑州\" href=\"http://www.baike.com/sowiki/%E9%83%91%E5%B7%9E?prd=content_doc_search\" style=\"color: rgb(2, 104, 205); text-decoration: none; font-family: 宋体; font-size: 14px; line-height: 25px; white-space: normal; background-color: rgb(255, 255, 255);\">郑州<\/a><span style=\"color: rgb(51, 51, 51); font-family: 宋体; font-size: 14px; line-height: 25px; background-color: rgb(255, 255, 255);\">拜陈氏太极拳第十代宗师<\/span><a class=\"innerlink\" title=\"陈照奎\" href=\"http://www.baike.com/sowiki/%E9%99%88%E7%85%A7%E5%A5%8E?prd=content_doc_search\" style=\"color: rgb(2, 104, 205); text-decoration: none; font-family: 宋体; font-size: 14px; line-height: 25px; white-space: normal; background-color: rgb(255, 255, 255);\">陈照奎<\/a><span style=\"color: rgb(51, 51, 51); font-family: 宋体; font-size: 14px; line-height: 25px; background-color: rgb(255, 255, 255);\">为师。30多年练功不辍，其间与各路门派比武数百次，无一败绩。该书将张志俊先生的传奇一生叙述得淋漓尽致，全用故事写出，故事中又融进了拳法、拳理以及对比武各派武术的感悟。张志俊先生对擂时总只需一招制敌，神奇无比。该书的作者<\/span><a class=\"innerlink\" title=\"中央电视台\" href=\"http://www.baike.com/sowiki/%E4%B8%AD%E5%A4%AE%E7%94%B5%E8%A7%86%E5%8F%B0?prd=content_doc_search\" style=\"color: rgb(2, 104, 205); text-decoration: none; font-family: 宋体; font-size: 14px; line-height: 25px; white-space: normal; background-color: rgb(255, 255, 255);\">中央电视台<\/a><span style=\"color: rgb(51, 51, 51); font-family: 宋体; font-size: 14px; line-height: 25px; background-color: rgb(255, 255, 255);\">导演<\/span><a class=\"innerlink\" title=\"姚宇\" href=\"http://www.baike.com/sowiki/%E5%A7%9A%E5%AE%87?prd=content_doc_search\" style=\"color: rgb(2, 104, 205); text-decoration: none; font-family: 宋体; font-size: 14px; line-height: 25px; white-space: normal; background-color: rgb(255, 255, 255);\">姚宇<\/a><span style=\"color: rgb(51, 51, 51); font-family: 宋体; font-size: 14px; line-height: 25px; background-color: rgb(255, 255, 255);\">已跟拍张志俊先生三年，9月左右将于中央1、4、10套节目播出张志俊先生的节目。<\/span><\/p>"
   }
}
```
---

# <h2 id="2">2.微盘</h2>

## <h3 id="2-1">2.1 微盘获取全部交易品种  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/getSymbolsApp
    
说明：无

**请求参数：**
无

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

说明：请求成功以后才会返回，无需登录

```json
{
    "error_code": 0,
    "error_msg": "",
    "is_succ": true,
    "data": [
        {
            "AUDCAD": "澳元加元"
        },
        {
            "AUDCAD50": "澳元加元"
        }
    ]
}
```
---

## <h3 id="2-2">2.2 新增交易品种信息  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/addPersymbols

说明：新增个人的交易品种信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token：2404256F2002FBE8257BB407C67877E8|String|是|
|bunspTradeuuid|交易品种编码|String|是|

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
   "error_msg": "保存成功",
   "error_code": 0,
   "data": ""
}
```
---


## <h3 id="2-3">2.3 获取交易品种列表信息  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/getPersymbols
说明：根据验证token获取个人的交易品种列表信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token：2404256F2002FBE8257BB407C67877E8|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|symbol_en|交易品种编码|String|是|
|symbol_cn|交易品种名称|String|是|
|symbol_ord|交易品种排序号|Integer|是|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    [
            {
         "symbol_en": "XAUUSD",
         "symbol_cn": "黄金",
         "symbol_ord": 10
      },
            {
         "symbol_en": "XAGUSD",
         "symbol_cn": "白银",
         "symbol_ord": 20
      },
            {
         "symbol_en": "EURUSD",
         "symbol_cn": "欧元美元",
         "symbol_ord": 30
      },
            {
         "symbol_en": "AUDUSD",
         "symbol_cn": "澳元美元",
         "symbol_ord": 40
      }
   ]
}
```
---

## <h3 id="2-4">2.4 删除交易品种信息  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/delPersymbols
说明：根据交易品种编码删除个人添加的交易品种

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token：2404256F2002FBE8257BB407C67877E8|String|是|
|bunspTradeuuid|交易品种编码|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

```json
{
   "is_succ": true,
   "error_msg": "删除成功",
   "error_code": 0,
   "data": ""
}
```
---


## <h3 id="2-5">2.5 获取交易品种详情接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/getSymbolsInfo
说明：获取交易品种详情（点击交易品种查看详情信息）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|symbol|交易品种标示：XAUUSD|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|symbol_en|交易品种[英文]|String|是|
|symbol_cn|交易品种[中文]|String|是|
|digits|小数位数|Integer|是|
|stops_level|止损水平|Integer|是|
|gtc_pendings|直到取消挂单:0 当日有效（包括止损止盈）;1 一直有效（直至客户取消）;2 当日有效（不包括止损止盈）|Integer|是|
|contract_size|合约数量|Integer|是|
|profit_mode|利润计算:0 外汇;1 差价合约;2 期货|Integer|是|
|swap_type|库存费类型:3 USD(具体的数据 比如$1.11);2 百分比(具体的百分多少);|Integer|是|
|swap_long|买入库存费|double|是|
|swap_short|卖出库存费|double|是|
|margin_mode|预付款计算:0 外汇;1 差价合约;2 期货;3 指数差价合约;4 差价合约 - 放大比率|Integer|是|
|margin_hedged|预付款对冲|Integer|是|


**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|151|没有找到该交易品种|
|300|请求错误|
|303|验证失败|

```json
{
   "is_succ": true,
   "error_msg": "请求成功",
   "error_code": 0,
   "data":    {
      "symbol_en": "XAUUSD",
      "symbol_cn": "黄金",
      "digits": 2,
      "stops_level": 150,
      "gtc_pendings": 1,
      "contract_size": 100,
      "profit_mode": 1,
      "swap_type": 3,
      "swap_long": -1.7,
      "swap_short": -0.3,
      "margin_mode": 1,
      "margin_hedged": 1000,
      "margin_initial": 1000,
      "margin_divider": 1
   }
}
```
---

## <h3 id="2-6">2.6 交易品种详情中K线图获取交易历史记录  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/getSymbolsHistory
说明：根据请求参数获取相应的交易历史记录

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|symbol|交易品种：XAUUSD|String|是|
|limit|取多少条，注意不能低于2条|String|是|
|stop_time|结束时间，例如 2016-09-27 09:42:00|String|是|
|type|1=>一分钟, 5=> 5分钟, 15=>15分钟,30=>30分钟,60=>1个小时,240=>4个小时,1440=>1天,10080=>1个礼拜, 43200=>1个月份|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|time|时间|string|是|
|open_price|开仓价格|string|是|
|high|最高价|string|是|
|low|最低价|string|是|
|close|收盘价|string|是|
|vol|交易手数|Integer|是|

**返回码说明：**

|返回码|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息|
|127|传递类型不合法|
|128|没有该交易品种|
|129|开始时间和结束时间不能为空|
|303|验证失败|

```json
{
   "error_code": 0,
   "error_msg": "请求成功",
   "is_succ": true,
   "data":    [
            {
         "time": "2016-09-27 04:35:00",
         "open_price": "1338.69",
         "high": "1338.83",
         "low": "1338.50",
         "close": "1338.56",
         "vol": 226
      },
            {
         "time": "2016-09-27 04:40:00",
         "open_price": "1338.57",
         "high": "1338.61",
         "low": "1338.03",
         "close": "1338.20",
         "vol": 239
      }
   ]
}
```
---

## <h3 id="2-7">2.7 开仓或者建仓接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/foreignorder/openTrader
说明：用户下单（【买涨】或者【买跌】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|cmd|交易类型 [0=>'买', 1=>'卖', 2=>'挂单买入', 3=>'挂单卖出', 4=>'挂单追涨', 5=>'挂单追空', 6=>'存款', 7=>'信用']|String|是|
|symbol|交易品种|String|是|
|volume|开仓手数|String|是|
|tp|止盈价格[没有为0]|String|是|
|sl|止损价格[没有为0]|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|ticket|定单号|String|是|
|symbol_en|交易品种(英文)|String|是|
|symbol_cn|交易品种(中文)|String|是|
|action|交易类型 [0=>'买涨', 1=>'买跌', 2=>'挂单买涨', 3=>'挂单买跌', 4=>'挂单追涨', 5=>'挂单追空', 6=>'存款', 7=>'信用']|Integer|是|
|open_price|开仓价格|Double|是|
|volume|交易手数|Double|是|
|occupy_asset|占用保证金|Double|是|
|tp|止盈价格|String|是|
|sl|止损价格|String|是|
|margin_rate|预付款与存款货币的比率|Double|是|
|open_time|开仓时间|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|144|定单类型错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "is_succ": true,
    "error_msg": "交易成功",
    "error_code": 0,
    "data": {
        "ticket": 770814,
        "symbol_en": "AUDCAD",
        "action": 0,
        "symbol_cn": "澳元加元",
        "open_price": 85.58,
        "volume": 0.01,
        "tp": 0,
        "sl": 0,
        "occupy_asset": 10
    }
}
```
---

## <h3 id="2-8">2.8 修改止盈止损  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/updateTrader
	
说明：用户下单以后修改止盈止损价格

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|ticket|定单id]|String|是|
|sl|止损价格|String|是|
|tp|止盈价格|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|修改成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|142|不能修改别人定单|
|300|请求错误|
|303|安全验证失败|
|400|修改失败|

```json
{
    "is_succ": true,
    "error_msg": "修改成功",
    "error_code": 0,
    "data":""
}
```
---


## <h3 id="2-9">2.9 获取用户所在组点差配置  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/accountConfig
	
说明：获取用户所在组点差配置

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|登录标示：ADB97954EE95EAD408171AACAA19D653|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|mt4_id|用户mt4_id|String|是|
|quote_host|报价服务器域名|String|是|
|quote_port|报价服务器端口|Integer|是|
|group|用户所在组|String|是|
|spread_gold|黄金100倍杠杆点差|Integer|是|
|spread_gold_L|黄金50倍杠杆点差|Integer|是|
|spread_gold_M|黄金200倍杠杆点差|Integer|是|
|spread_silver|白银100倍杠杆点差|Integer|是|
|spread_silver_L|白银50倍杠杆点差|Integer|是|
|spread_silver_M|白银200倍杠杆点差|Integer|是|
|spread_oil_energy|石油能源100倍杠杆点差|Integer|是|
|spread_cfd|CFD100倍杠杆点差|Integer|是|
|spread_forex|货币对100倍杠杆点差|Integer|是|
|spread_forex_L|货币对50倍杠杆点差|Integer|是|
|spread_forex_M|货币对200倍杠杆点差|Integer|是|

**说明：**
① 报价 :可以配置报价源
② 组-品种-点差：用来计算市场价格有关

**产品分类：**
黄金：XAUUSD
白银：XAGUSD
石油能源：XNGUSD,XBRUSD,XTIUSD
CFD指数产品：AUS200,EUSTX50,GER30,HK50,JPN225,SPA35,NAS100,UK100,US30,USA500,FRA40
货币对：AUDCAD,AUDCHF,AUDJPY,AUDNZD,AUDUSD,CADCHF,CADJPY,CHFJPY,EURAUD,EURCHF,EURGBP,EURJPY,EURNZD,EURUSD,EURCAD,GBPAUD,GBPCAD,GBPUSD,GBPNZD,GBPJPY,GBPCHF,NZDCAD,NZDCHF,NZDJPY,NZDUSD,USDCNH,USDCAD,USDCHF,USDHKD,USDJPY


```json
{
    "error_code": 0,
    "error_msg": "",
    "is_succ": true,
    "data": {
        "mt4_id": "500965",
        "group": "elexD",
        "quote_host": "quote.tigerwit.com",
        "quote_port": 9999,
        "spread_gold": 28,
        "spread_gold_L": 28,
        "spread_gold_M": 28,
        "spread_silver": 280,
        "spread_silver_L": 280,
        "spread_silver_M": 280,
        "spread_oil_energy": 15,
        "spread_cfd": 0,
        "spread_forex": 16,
        "spread_forex_L": 16,
        "spread_forex_M": 16
    }
}
```
---

# <h2 id="3">3.发现</h2>

## <h3 id="3-1">3.1 获取发现功能列表接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/news/getFindList
    
说明：获取发现功能列表

**请求参数：**

无


**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息：发送成功|String|否|
|data|返回结果|Object|是|
|newsUuid|发现唯一标示|String|是|
|newsIsdel|是否删除：0删除；1有效|String|是|
|newsIsshow|是否显示内容：0不显示；1显示|String|是|
|newsOrd|排序号|Integer|是|
|newsTitle|发现标题|String|是|
|newsIcon|发现图标|String|是|
|newsColorstart|图标颜色-起始|String|是|
|newsColorend|图标颜色-结束：没有结束色值，没有渐变|String|是|
|newsOpen|打开方式 ：1普通跳转；2拨打电话|String|是|
|newsOpenurl|打开地址|String|是|
|newsIntro|发现功能描述|String|是|

说明：无

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    [
            {
         "newsUuid": "0BD9DF051F5F4D42A2E3C2EFAC8027B8",
         "newsIsdel": "1",
         "newsIsshow": "1",
         "newsOrd": 10,
         "newsTitle": "产品介绍",
         "newsIcon": "http://manter.oss-cn-hangzhou.aliyuncs.com/Images/2016/12/14809080233561documentary@3x.png",
         "newsColorstart": "#d0021b",
         "newsColorend": "",
         "newsOpen": "1",
         "newsOpenurl": "http://www.baidu.com",
         "newsIntro": "跟单规则、交易规则、法律咨询"
      },
            {
         "newsUuid": "D7A9D1B56EB14AD39F2CEF656E3E5AE5",
         "newsIsdel": "1",
         "newsIsshow": "1",
         "newsOrd": 40,
         "newsTitle": "行情分析",
         "newsIcon": "http://manter.oss-cn-hangzhou.aliyuncs.com/Images/2016/12/14809080418550Trade@3x.png",
         "newsColorstart": "#00a0E9",
         "newsColorend": "",
         "newsOpen": "1",
         "newsOpenurl": "",
         "newsIntro": "外汇、原油、贵金属"
      },
            {
         "newsUuid": "7A27F3E620774B0693BC9AAB84415DBC",
         "newsIsdel": "1",
         "newsIsshow": "0",
         "newsOrd": 50,
         "newsTitle": "咨询热线",
         "newsIcon": "http://manter.oss-cn-hangzhou.aliyuncs.com/Images/2016/12/14809080541693phone@3x.png",
         "newsColorstart": "#13aa5b",
         "newsColorend": "",
         "newsOpen": "2",
         "newsOpenurl": "",
         "newsIntro": "18989893657"
      }
   ]
}
```
---

## <h3 id="3-2">3.2 获取发现功能内容接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/news/getFindInfo
    
说明：获取发现功能详情

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|newsUuid|发现唯一标示|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息：发送成功|String|否|
|data|返回发现详情|Object|是|

说明：无

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data": "<ul class=\"lemmaWgt-lemmaTitle lemmaWgt-lemmaTitle- list-paddingleft-2\" style=\"margin: 0px 0px 10px; padding: 0px; width: 700px; font-family: arial, tahoma, &#39;Microsoft Yahei&#39;, 宋体, sans-serif; color: rgb(51, 51, 51); font-size: 12px; line-height: 18px; white-space: normal; background-color: rgb(255, 255, 255);\"><li><h1 style=\"margin: 0px 10px 0px 0px; padding: 0px; font-size: 34px; display: inline; line-height: 1.15; font-weight: 400; vertical-align: sub;\">外汇行情<\/h1><\/li><li><h1 style=\"margin: 0px 10px 0px 0px; padding: 0px; font-size: 34px; display: inline; line-height: 1.15; font-weight: 400; vertical-align: sub;\"><br/><\/h1><\/li><\/ul><p>外汇行情即外汇市场的发展和存在趋势，是各银行(指总行，分支行与总行<a target=\"_blank\" href=\"http://baike.baidu.com/view/196589.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇牌价<\/a>相同)根据中国人民银行公布的人民币市场<a target=\"_blank\" href=\"http://baike.baidu.com/view/280296.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">中间价<\/a>以及国际外汇市场行情，制定的各种<a target=\"_blank\" href=\"http://baike.baidu.com/view/33856.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外币<\/a>与人民币之间的买卖价格。<\/p><p><br/><\/p><ol style=\"list-style-type: none;\" class=\" list-paddingleft-2\"><li><p><span style=\"font-size: 22px;\">外汇行情简述<\/span><span class=\"text\" style=\"display: inline-block; font-size: 16px; vertical-align: top; width: 120px;\"><\/span><\/p><\/li><\/ol><p><a class=\"lemma-anchor para-title\" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><\/p><p><br/><\/p><p>外汇行情即外汇市场的发展和存在趋势，是各银行(指总行，分支行与总行<a target=\"_blank\" href=\"http://baike.baidu.com/view/196589.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇牌价<\/a>相同)根据中国人民银行公布的人民币市场<a target=\"_blank\" href=\"http://baike.baidu.com/view/280296.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">中间价<\/a>以及国际外汇市场行情，制定的各种<a target=\"_blank\" href=\"http://baike.baidu.com/view/33856.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外币<\/a>与人民币之间的买卖价格。这种价格在同一天中不变，不同日期则价格可有变动。<\/p><p><a class=\"lemma-anchor para-title\" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><\/p><h2 class=\"title-text\" style=\"margin: 0px; padding: 0px 8px 0px 18px; font-size: 22px; color: rgb(0, 0, 0); float: left; font-weight: 400; background-image: initial; background-attachment: initial; background-size: initial; background-origin: initial; background-clip: initial; background-position: initial; background-repeat: initial;\">外汇行情牌价<\/h2><p><br/><\/p><p><br/><\/p><p>&nbsp;&nbsp;人民币自诞生以后，一直属于非<a target=\"_blank\" href=\"http://baike.baidu.com/view/465049.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">自由兑换货币<\/a>，其牌价由央行中国人民银行决定，仅作为调控进出口贸易和改善<a target=\"_blank\" href=\"http://baike.baidu.com/view/487278.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">国际收支平衡<\/a>的政策手段。人民币牌价大致分为二个阶段即改革开放前的<a target=\"_blank\" href=\"http://baike.baidu.com/view/387.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率<\/a>和改革开放后的<a target=\"_blank\" href=\"http://baike.baidu.com/view/387.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率<\/a>。1978年改革开放以前，从1949年到1952年国民经济恢复时期，人民币牌价不以黄金为基础，实行管理浮动制，<a target=\"_blank\" href=\"http://baike.baidu.com/view/400742.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">物价<\/a>为确定汇率的依据；从1955年3月至1971年11月，<a target=\"_blank\" href=\"http://baike.baidu.com/view/108174.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">布雷顿森林体系<\/a>处于稳定时期，<a target=\"_blank\" href=\"http://baike.baidu.com/view/968292.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">人民币汇率<\/a>在近16年时间内维持在2.4618元水平（1美元兑换）；从1973年到1979年间，人民币汇率只做过几次调整，到1978年，人民币对美元汇率<a target=\"_blank\" href=\"http://baike.baidu.com/view/280296.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">中间价<\/a>为1.684元（1美元兑换）[1]。改革开放后，<a target=\"_blank\" href=\"http://baike.baidu.com/view/968292.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">人民币汇率<\/a>经历了挂牌价和调剂价的双轨制阶段、汇率并轨后的柔性盯住美元制阶段、亚洲金融危机后的刚性盯住美元制阶段、2005年7月21日的<a target=\"_blank\" href=\"http://baike.baidu.com/view/168754.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率制度<\/a>改革。1979年至1994年<a target=\"_blank\" href=\"http://baike.baidu.com/view/958855.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率双轨制<\/a>阶段是人民币贬值幅度最大的时期，由1979年的1.555元（1美元兑换）贬至1994年的8.619元（年度均价），贬值幅度达4.5倍。<a target=\"_blank\" href=\"http://baike.baidu.com/view/958855.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率双轨制<\/a>期间，还存在表面上面额与人民币等值的外汇兑换券。这期间存在被政府禁止的外汇黑市，初期以炒卖外汇兑换券为主，之后直接炒卖<a target=\"_blank\" href=\"http://baike.baidu.com/view/33856.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外币<\/a>，外汇（外汇兑换券与外币）黑市价大大高于官方规定的<a target=\"_blank\" href=\"http://baike.baidu.com/view/387.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率<\/a>，前期最高相差近一倍，之后渐渐回落直至接近官方挂牌价；进入1990年以后，<a target=\"_blank\" href=\"http://baike.baidu.com/view/127144.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">场外交易<\/a>的（黑市价）外汇价格转向弱低于官方挂牌价，与此同时，外汇兑换券渐渐淡出市场。从1994年开始到2005年<a target=\"_blank\" href=\"http://baike.baidu.com/view/168754.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率制度<\/a>改革以前，人民币兑美元一直维持在8.27元以上（1美元兑换）。2005年<a target=\"_blank\" href=\"http://baike.baidu.com/view/168754.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率制度<\/a>改革以后，人民币渐渐进入升值阶段，人民币从<a target=\"_blank\" href=\"http://baike.baidu.com/view/1349507.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">汇率改革<\/a>前的8.2765元（1美元兑换）升值至2007年年末的7.3046元[2]，升值幅度达到11.74%。<br/><\/p><p><a class=\"lemma-anchor para-title\" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><\/p><h2 class=\"title-text\" style=\"margin: 0px; padding: 0px 8px 0px 18px; font-size: 22px; color: rgb(0, 0, 0); float: left; font-weight: 400; background-image: initial; background-attachment: initial; background-size: initial; background-origin: initial; background-clip: initial; background-position: initial; background-repeat: initial;\">外汇行情交易<\/h2><p><br/><\/p><p><br/><\/p><p>&nbsp;&nbsp;外汇行情交易就是一国<a target=\"_blank\" href=\"http://baike.baidu.com/view/26698.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">货币<\/a>与另一国货币进行交换。与其他金融市场不同，外汇市场没有具体地点，也没有中央<a target=\"_blank\" href=\"http://baike.baidu.com/view/339032.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">交易所<\/a>，而是通过银行、企业和个人间的电子网络进行交易。 &quot;外汇交易&quot;是同时买入一对<a target=\"_blank\" href=\"http://baike.baidu.com/view/26698.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">货币<\/a>组合中的一种货币而卖出另外一种货币。 外汇是以<a target=\"_blank\" href=\"http://baike.baidu.com/view/394541.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">货币对<\/a>形式交易， 例如欧元/美元(EUR/USD)或美元/日元 (USD/JPY).<a target=\"_blank\" href=\"http://baike.baidu.com/view/1412439.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇交易方式<\/a>分为<a target=\"_blank\" href=\"http://baike.baidu.com/view/261333.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">现汇交易<\/a>、<a target=\"_blank\" href=\"http://baike.baidu.com/view/64700.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">远期交易<\/a>、<a target=\"_blank\" href=\"http://baike.baidu.com/view/636637.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">套汇交易<\/a>、<a target=\"_blank\" href=\"http://baike.baidu.com/view/876684.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">套利交易<\/a>、<a target=\"_blank\" href=\"http://baike.baidu.com/view/77216.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">掉期交易<\/a>、<a target=\"_blank\" href=\"http://baike.baidu.com/view/636636.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇期货交易<\/a>、<a target=\"_blank\" href=\"http://baike.baidu.com/view/1102780.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇期权交易<\/a>。 以后将出现由银行和互联网投资公司合办的<a target=\"_blank\" href=\"http://baike.baidu.com/view/1587536.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇交易平台<\/a>，这样为个人投资降低了不必要的成本。<\/p><p><a class=\"lemma-anchor para-title\" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><\/p><h2 class=\"title-text\" style=\"margin: 0px; padding: 0px 8px 0px 18px; font-size: 22px; color: rgb(0, 0, 0); float: left; font-weight: 400; background-image: initial; background-attachment: initial; background-size: initial; background-origin: initial; background-clip: initial; background-position: initial; background-repeat: initial;\">外汇开户流程<\/h2><p><br/><\/p><p><br/><\/p><p>&nbsp;&nbsp;第一步：申请开户并提交开户资料1、登陆经济商网站申请开设真实帐户,下载您开户所需要的身份证明填写资料2、将您开户所需证明文件您需要提供您的身份证正反面扫描件发电邮至交易券商的邮箱，或者通过客服及相关工作人员提交。<\/p><p>第二步：查收电子邮箱,获得交易帐号 完成第一步的开户表格和提交证件，后台才会审核相关资料，经审核通过后,经过电子邮件通知你的开户申请已经得到批准,并告知你帐号和向帐号内注入资金的操作方法(关于注入资金的操作方法可以查看“如何存取款”栏).<\/p><p>第三步：为新开帐户注资金,激活帐户 资金一般在收到交易帐号后汇出.<a target=\"_blank\" href=\"http://baike.baidu.com/view/8138005.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">一般交易<\/a>商都会规定最低入金限制可通过<a target=\"_blank\" href=\"http://baike.baidu.com/view/3230487.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">电汇方式<\/a>注入资金.电汇的资金可在二个工作日内完成入帐,资金一旦到帐,交易商会通过电子邮件发送第2封通知函，告知登录真实交易平台所需要的登录名和密码。<\/p><p>完成以上三个步骤,就可以在<a target=\"_blank\" href=\"http://baike.baidu.com/view/650201.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">交易商<\/a>所提供的交易平台上自由的对外汇、黄金、原油/天然气、农产品、各国股票指数进行投资了,做到真正的<a target=\"_blank\" href=\"http://baike.baidu.com/view/1114585.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">金融投资<\/a>与国际接轨。<\/p><p><a class=\"lemma-anchor para-title\" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><a class=\"lemma-anchor \" style=\"color: rgb(19, 110, 194); position: absolute; top: -50px;\"><\/a><\/p><h2 class=\"title-text\" style=\"margin: 0px; padding: 0px 8px 0px 18px; font-size: 22px; color: rgb(0, 0, 0); float: left; font-weight: 400; background-image: initial; background-attachment: initial; background-size: initial; background-origin: initial; background-clip: initial; background-position: initial; background-repeat: initial;\">外汇行情安全<\/h2><p><br/><\/p><p><br/><\/p><p>&nbsp;&nbsp;开户之前首先你要看<a target=\"_blank\" href=\"http://baike.baidu.com/view/881905.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇交易商<\/a>他受的监管机构,因为国内还没有开放<a target=\"_blank\" href=\"http://baike.baidu.com/view/451633.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">外汇保证金交易<\/a>。监管机构中美国NFA(美国全国期货协会)首选，NFA是众多 监管机构当中最规范的,受美国NFA监管的平台杠杆都是50倍。其次英国FSA(英国金融服务局)是全球最大的外汇监管机构。许多平台都在他的监管之下,你选中的平台你先要查看它是受哪个 国家的监管机构监管的,有ID号可以到该国政府的监管网站查询。<br/><\/p><p>1.监管机构 [1]美国NFA首选，NFA是众多监管机构当中最规范的。它先进先出原则以及50：1的低杠杆。先进先出原则的确对交易者的交易习惯形成重大影响，但是有些聪明的平台通过开设账户子帐户的方式巧妙的规避了这种影响，50倍杠杆的上限只对那些超重仓以及<a target=\"_blank\" href=\"http://baike.baidu.com/view/675870.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">全仓<\/a>的<a target=\"_blank\" href=\"http://baike.baidu.com/view/116159.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">投机者<\/a>有影响。[2]英国FSA，究其监管规范程度，其实跟NFA差很远，甚至都有些不负责任！但英国在世界金融届的地位使得FSA排在老二的地位。不过最近FSA对投资者提供了保护计划保证了我们的利益不受侵犯。[3]澳大利亚ASIC。ASIC是监管最为严厉的监管机构，但并不一定比NFA规范。<\/p><p>2.平台性能性质 经验告诉我们，任何平台都可能出现问题，但是亏损从来都不是因为平台的问题而导致的，而是你偏偏牵强进去！现在主流的平台都会对自身的技术问题而造成客户的<a target=\"_blank\" href=\"http://baike.baidu.com/view/654238.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">损失<\/a>进行赔偿，只要你提供确凿证据,而不是你一厢情愿的去认为平台如何如何。关于浮动与固定<a target=\"_blank\" href=\"http://baike.baidu.com/view/596788.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">点差<\/a>，正常银行间交易，其点差都是浮动的，所以人们对浮动比较反感是一种不理性的认识。<\/p><p>3.出金速度 用户最关心的还是在金融市场赚了钱以后出金是否安全及时,在受美国NFA以及英国FSA监管的平台如果券商拖的出金时间超过1个月,用户可以直接写信投诉到美国NFA或者英国FSA,赔偿金将会是惊人的。其次大型券商都会为防止国际洗钱以及保障客户资金只接受开户人本人的入金与出金。出金帐户人姓名需要与开户帐户人姓名一致。一般从申请取款到银行帐户收到钱需要20天左右的时间,这其中包括券商对申请的审核,美国国家<a target=\"_blank\" href=\"http://baike.baidu.com/view/978878.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">银行监管<\/a>对资金汇出的审核,中国央行对<a target=\"_blank\" href=\"http://baike.baidu.com/view/8220045.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">境外资金<\/a>流入的审核以及从中国央行<a target=\"_blank\" href=\"http://baike.baidu.com/view/102393.htm\" style=\"color: rgb(19, 110, 194); text-decoration: none;\">转帐<\/a>到用户开户银行所需的时间。<\/p><p><br/><\/p>"
}
```
---

## <h3 id="3-3">3.3 获取行情分析接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/marketinfo/getMarketList
    
说明：获取行情分析数据列表（按日期倒序排列）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|page|分页|Integer|是|
|pagesize|取多少条|Integer|是|

说明：page每次返回会自动加1，初始值为0。


**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息：发送成功|String|否|
|data|返回结果|Object|是|
|bmarDate|列表日期：2017/01/03|String|是|
|bmarUuid|行情分析唯一标示|String|是|
|bmarRelday|发布日期|String|是|
|bmarReltime|发布时间|String|是|
|bmarTitle|行情标题|String|是|
|bmarType|行情类别：1 无图发布；2 有图发布|String|是|
|bmarImg|行情图片：默认为空，有图发布时候是图片地址|String|是|
|bmarIntro|行情摘要信息|String|是|
|bmarOpenurl|行情分析查看详情连接|String|是|

说明：无

```json
{
    "is_succ": true,
    "error_msg": "",
    "error_code": 0,
    "data": [
        {
            "bmarDate": "2017/01/03",
            "list": [
                {
                    "bmarUuid": "7A27F3E620774B0693BC9AAB84415DBC",
                    "bmarRelday": "2017/01/03",
                    "bmarReltime": "19:30",
                    "bmarType": "1",
                    "bmarTitle": "中国外汇监管非\"惜汇如金\"跟风换汇需三思",
                    "bmarImg": "",
                    "bmarIntro": "近日，中国央行发布了《金融机构大额交易和可疑交易报告管理办法》，自2017年7月1日起实施。",
                    "bmarOpenurl": ""
                }
            ]
        },
        {
            "bmarDate": "2017/01/03",
            "list": [
                {
                    "bmarUuid": "7A27F3E620774B0693BC9AAB84419DBC",
                    "bmarRelday": "2017/01/03",
                    "bmarReltime": "19:30",
                    "bmarType": "2",
                    "bmarTitle": "外汇局澄清：个人购外汇不允许境外购房并非新政",
                    "bmarImg": "https://manter.oss-cn-hangzhou.aliyuncs.com/Images/bread.png",
                    "bmarIntro": "",
                    "bmarOpenurl": ""
                }
            ]
        }
    ]
}
```
---

## <h3 id="3-4">3.4 获取行情分析详情接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/marketinfo/getMarketInfo
    
说明：获取行情分析详情信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|bmarUuid|行情分析详细信息|String|是|

说明：无


**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息：发送成功|String|否|
|data|行情分析详细信息|Object|是|


说明：无

```json
{
    "is_succ": true,
    "error_msg": "",
    "error_code": 0,
    "data": [
        {
            "bmarDate": "2017/01/03",
            "list": [
                {
                    "bmarUuid": "7A27F3E620774B0693BC9AAB84415DBC",
                    "bmarRelday": "2017/01/03",
                    "bmarReltime": "19:30",
                    "bmarType": "1",
                    "bmarTitle": "中国外汇监管非\"惜汇如金\"跟风换汇需三思",
                    "bmarImg": "",
                    "bmarIntro": "近日，中国央行发布了《金融机构大额交易和可疑交易报告管理办法》，自2017年7月1日起实施。",
                    "bmarOpenurl": ""
                }
            ]
        },
        {
            "bmarDate": "2017/01/03",
            "list": [
                {
                    "bmarUuid": "7A27F3E620774B0693BC9AAB84419DBC",
                    "bmarRelday": "2017/01/03",
                    "bmarReltime": "19:30",
                    "bmarType": "2",
                    "bmarTitle": "外汇局澄清：个人购外汇不允许境外购房并非新政",
                    "bmarImg": "https://manter.oss-cn-hangzhou.aliyuncs.com/Images/bread.png",
                    "bmarIntro": ""
                }
            ]
        }
    ]
}
```
---

## <h3 id="3-4">3.4 获取行情分析详细内容接口  [（返回目录）](#0-0)</h3>

    POST https://www.mantou360.com:88/public/bun/marketinfo/getMarketInfo
    
说明：获取发现功能详情

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|bmarUuid|行情分析唯一标示|String|是|

说明：无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息：发送成功|String|否|
|data|返回发现详情|Object|是|

说明：无

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data": "<p><span style=\"color: rgb(69, 69, 69); font-family: 宋体, Helvetica, sans-serif; font-size: 14px; line-height: 22.96px; text-indent: 24px; background-color: rgb(246, 246, 246);\">&nbsp;&nbsp;周四下午，离岸、在岸人民币兑美元飙升，离岸人民币连续升破6.86、6.85、6.84、6.83、6.82、6.81、6.80关口。行情显示，离岸人民币一度涨破6.80关口，最高至6.7997，创6年来最大周涨幅，目前离岸人民币有所回落，跌回6.80下方。在岸人民币兑美元一度涨破6.88关口，现有所回落，报6.8818。在岸-离岸价格倒挂一度接近1000点。<\/span><\/p>"
}
```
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

## <h3 id="4-6">4.6 获取个人账户汇总接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/getExchange
说明：根据请求参数获取个人外汇账户汇总

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|margin|已用预付款|double|是|
|margin_free|可用预付款（保证金）|double|是|
|margin_level|预付款比例|double|是|
|equity|净值（账户净值）|double|是|
|balance|结余包括信用（账户余额）|double|是|
|balance_not_include_credit|结余不包括信用|double|是|
|credit|信用|double|是|

说明：浮动收益 = 余额＋信用－净值
     预付款比例 = (已用预付款/可用预付款)*100%

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息|
|303|安全验证失败|
|400|MT4系统问题|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    {
      "margin": 0,
      "margin_free": 200,
      "margin_level": 0,
      "equity": 200,
      "balance": 200,
      "balance_not_include_credit": 200,
      "credit": 0
   }
}
```
---

## <h3 id="4-7">4.7 个人外汇持仓订单（个人订单和高手跟单）接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/foreignorder/getPositionOrders
说明：这里持仓单接口汇总信息（【个人中心】->【交易中订单】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|ticket|订单号|string|是|
|usercode|高手码：如果为空则不是跟单订单|string|是|
|username|高手昵称：如果为空则不是跟单订单|string|是|
|open_price|开仓价|string|是|
|close_price|平仓价|string|是|
|symbol_en|交易品种英文|string|是|
|symbol_cn|交易品种中文|string|是|
|action|交易类型 [0=>'买', 1=>'卖', 2=>'挂单买入', 3=>'挂单卖出', 4=>'挂单追涨', 5=>'挂单追空', 6=>'存款', 7=>'信用']|Integer|是|
|occupy_asset|占用保证金|double|是|
|sl|止损|double|是|
|tp|止盈|double|是|
|profit|收益|double|是|
|volume|交易手数|double|是|
|open_time|开仓时间|double|是|
|swaps|库存费|double|是|
|commission|手续费|double|是|
|margin_rate|预付款与存款货币的比率|double|是|
|contract_size|合约数|Integer|是|
|stops_level|止盈止损水平|Integer|是|
|multiply|10^digits|Double|是|
|profit_currency|盈利公式结果单位|String|是|
|mathematical|计算公式：0是乘；1是除|String|是|


说明：买涨浮动收益 = （（close_price-open_price）* contract_size * 手数）- 库存费

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息|
|303|安全验证失败|
|400|MT4系统问题|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    [
            {
         "ticket": "484747",
         "usercode": "1655",
         "username": "wumo"
         "open_price": "0.74174",
         "close_price": "0.74161",
         "symbol_en": "AUDCHF",
         "symbol_cn": "澳元瑞郎",
         "action": 1,
         "occupy_asset": 0,
         "sl": 0,
         "tp": 0,
         "profit": 0.14,
         "volume": 0.01,
         "open_time": "2016-11-02 10:57:53",
         "swaps": "0",
         "commission": "0",
         "margin_rate": "1",
         "contract_size": 100000,
         "stops_level": 100,
         "multiply": 10.0,
         "profit_currency": "USDHKD",
         "mathematical": "1"
      },
            {
         "ticket": "484737",
         "usercode": "",
         "username": "",
         "open_price": "1.22517",
         "close_price": "1.22677",
         "symbol_en": "GBPUSD",
         "symbol_cn": "英镑美元",
         "action": 1,
         "occupy_asset": 0,
         "sl": 0,
         "tp": 0,
         "profit": -1.6,
         "volume": 0.01,
         "open_time": "2016-11-02 10:50:59",
         "swaps": "0",
         "commission": "0",
         "margin_rate": "1.22517",
         "contract_size": 100000,
         "stops_level": 100,
         "multiply": 10.0,
         "profit_currency": "USDHKD",
         "mathematical": "1"
      },
            {
         "ticket": "484738",
         "usercode": "",
         "username": "",
         "open_price": "1.22568",
         "close_price": "1.22638",
         "symbol_en": "GBPUSD",
         "symbol_cn": "英镑美元",
         "action": 0,
         "occupy_asset": 0,
         "sl": 0,
         "tp": 0,
         "profit": 0.7,
         "volume": 0.01,
         "open_time": "2016-11-02 10:51:13",
         "swaps": "0",
         "commission": "0",
         "margin_rate": "1.22568",
         "contract_size": 100000,
         "stops_level": 100,
         "multiply": 10.0,
         "profit_currency": "USDHKD",
         "mathematical": "1"
      }
   ]
}
```
---

## <h3 id="4-8">4.8 上传个人图片接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/uploadImages
说明：上传个人图片

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果：阿里云图片访问地址|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":  "http://yuanchuanghui.oss-cn-hangzhou.aliyuncs.com/Images/2016/09/14746117314451J~HMW{[VCP@5Z@[U30@V@OS.png"
}
```
---

## <h3 id="4-9">4.9 修改昵称接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/doUpdateUserName
说明：修改昵称

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|accountName|昵称|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "修改成功",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="4-10">4.10 修改密码接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/doUpdatePwd
说明：修改密码

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|accountPassword|当前登录密码|String|是|
|newPwd|新密码|String|是|
|cfmPwd|确认密码|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "修改成功",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="4-11">4.11 修改手机号码接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/doUpdatePhone
说明：修改密码

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|psmsRecnum|新的手机号码：13429111968|String|是|
|psmsContent|验证码：121262|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "修改成功",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="4-12">4.12 【查看详情】获取账户信息接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/getWithdrawInfo
说明：获取可出余额，信用值，交易手数（【个人中心】->【查看详情】->【账户信息】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|payment|true/真实入金 false/赠金用户|Boolean|是|
|credit|信用值|String|是|
|volume|交易手数|double|是|
|balance|余额|String|是|
|withdraw_balance|出金余额|String|是|


**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "error_code": 0,
    "error_msg": "可以提现",
    "is_succ": true,
    "data": {
        "payment": true,
        "credit": "4305.12",
        "volume": 0.04,
        "balance": "39780.98",
        "withdraw_balance": "36030.98"
    }
}
```
---

## <h3 id="4-13">4.13 【查看详情】获取用户交易记录接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/foreignorder/getTraderecord
说明：获取用户交易记录（【个人中心】->【查看详情】->【交易记录】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|page|分页：0|Integer|是|
|pagesize|取多少条：10|Integer|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|num|总条数|Integer|是|
|data|返回结果|Object|是|
|master_name|高手名称 不是跟单 为null|String|是|
|is_from|是否跟单:0 不是;1 跟单|Integer|是|
|action|交易类型 [0=>'买', 1=>'卖', 2=>'挂单买入', 3=>'挂单卖出', 4=>'挂单追涨', 5=>'挂单追空', 6=>'存款', 7=>'信用']|Integer|是|
|ticket|订单号|Integer|是|
|symbol_en|交易品种 英文|String|是|
|symbol_cn|交易品种 中文|String|是|
|open_price|开仓价格|String|是|
|close_price|平仓价格|String|是|
|profit|收益|String|是|
|volume|交易手数|double|是|
|close_type|平仓类型 手动平仓：0，止损：1，止盈：2，强制：3|Integer|是|
|close_time|平仓时间|String|是|


**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "error_code": 0,
    "error_msg": "",
    "is_succ": true,
    "num": 198,
    "data": [
        {
            "master_name": null,
            "is_from": 0,
            "action": 0,
            "ticket": 817752,
            "symbol_en": "GBPUSD",
            "symbol_cn": "英镑美元",
            "open_price": "1.41390",
            "close_price": "1.41355",
            "profit": "-0.35000",
            "volume": 0.01,
            "close_type": 0,
            "close_time": "2016-04-15 03:28:03"
        }
    ]
}
```
---

## <h3 id="4-14">4.14 【查看详情】获取用户高手跟单接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/getMasterHistoryGroup
说明：获取用户交易记录（【个人中心】->【查看详情】->【高手跟单】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|amount|跟随金额|String|是|
|username|高手名称|String|是|
|usercode|高手usercode|String|是|
|profit|收益|double|是|
|volume|交易手数|double|是|
|avatar_path|高手图片|String|是|


**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "error_code": 0,
    "error_msg": "",
    "is_succ": true,
    "data": [
        {
            "amount": "170367.55",
            "username": "testSonggaV_G0",
            "usercode": "1269759",
            "profit": "-5633.03",
            "volume": 84.43,
            "avatar_path":""
        },
        {
            "amount": "9949.74",
            "username": "testSonggaV_G1",
            "usercode": "705694",
            "profit": "-50.26",
            "volume": 1.89,
            "avatar_path":""
        }
    ]
}
```
---

## <h3 id="4-15">4.15 【查看详情】-【高手跟单】获取当前跟单列表  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/getMasterGroup
说明：【个人中心】-【查看详情】-【高手跟单】获取当前跟单列表

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|username|高手名称|String|是|
|usercode|高手usercode|String|是|
|occupy_asset|占用保证金|Double|是|
|profit|收益|Double|是|
|profit_rate|收益率(百分比)|Double|是|
|copy_asset|复制金额|Double|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "is_succ": true,
    "error_msg": "",
    "error_code": 0,
    "data": [
        {
            "profit": "915.13",
            "occupy_asset": "48790.00",
            "usercode": "3303",
            "username": "Sandy",
            "copy_asset": 6060,
            "profit_rate": "15.10"
        },
        {
            "profit": "7.00",
            "occupy_asset": "460.00",
            "usercode": "525091",
            "username": "落尘Vip",
            "copy_asset": 0,
            "profit_rate": "0.00"
        },
        {
            "profit": "-22.42",
            "occupy_asset": "260.00",
            "usercode": "525665",
            "username": "李莜阳",
            "copy_asset": 0,
            "profit_rate": "0.00"
        }
    ]
}
```
---

## <h3 id="4-16">4.16 【查看详情】获取用户高手跟单详情接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/getMasterHistoryInfo
说明：获取用户交易记录（【个人中心】->【查看详情】->【高手跟单详情】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|from_id|跟随高手usercode|Integer|是|
|page|分页|Integer|是|
|pagesize|取多少条|Integer|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|num|总条数|Integer|是|
|data|返回结果|Object|是|
|order_id|订单id|Integer|是|
|profit|收益|String|是|
|symbol|品种名称（英文）|String|是|
|symbol_cn|品种名称（中文）|String|是|
|username|高手名称|String|是|
|usercode|高手usercode|String|是|
|open_price|开仓价格|double|是|
|close_price|平仓价格|double|是|
|volume|交易手数|double|是|
|action|交易类型：0 做多（买涨）；1 做空（买跌）|Integer|是|
|profit_rate|每单收益率|String|是|
|close_type|平仓类型 手动平仓：0，止损：1；止盈：2；强制：3|Integer|是|
|close_time|平仓时间|String|是|


**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "is_succ":true,
    "error_msg":"",
    "error_code":0,
    "num":2,
    "data":[
        {
            "close_type":0,
            "profit_rate":"-21.40",
            "username":"Sandy",
            "usercode":"3303",
            "action":1,
            "open_price":2.02384,
            "close_price":2.02526,
            "symbol":"GBPCAD",
            "symbol_cn":"英镑加元",
            "volume":0.01,
            "profit":"-1.07",
            "order_id":337277,
            "close_time":"2015-11-17 18:40:13"
        },
        {
            "close_type":0,
            "profit_rate":"35.20",
            "username":"Sandy",
            "usercode":"3303",
            "action":1,
            "open_price":2.14105,
            "close_price":2.13858,
            "symbol":"GBPAUD",
            "symbol_cn":"英镑澳元",
            "volume":0.01,
            "profit":"1.76",
            "order_id":337267,
            "close_time":"2015-11-17 15:30:36"
        }
    ]
}
```
---

## <h3 id="4-17">4.17 【查看详情】获取充值记录接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/payment/getPaymentRecord
说明：获取用户交易记录（【个人中心】->【查看详情】->【充值记录】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|page|分页|Integer|是|
|pagesize|取多少条|Integer|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|num|总条数|Integer|是|
|data|返回结果|Object|是|
|status|0 无此单1 有记录 2 有请求链接生成的记录 3 支付接入商返回失败 4 确认支付成功 5 开户赠金 6 推荐好友赠金 7信用值 0 无此单 -1 已提交 -2 已撤销 -3 处理中 -4 拒绝出金 -5 出金处理完毕|Integer|是|
|direction|1入金 -1出金|Integer|是|
|rmb_amount|出入金[人民币]|double|是|
|usd_amount|出入金[美元]|double|是|
|parity|出入金汇率|double|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "error_code": 0,
    "error_msg": "",
    "is_succ": true,
    "num": 12,
    "data": [
        {
            "direction": 1,
            "time": "2016-03-14 09:49:24",
            "rmb_amount": 6660,
            "usd_amount": 1061.93,
            "parity": 6.2716,
            "status": 4
        }
    ]
}
```
---

## <h3 id="4-18">4.18 【订单交易】平仓接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/foreignorder/closeTrader
说明：用户平仓，卖出订单（【平仓】）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|验证token，如：05053821D86DB50B2A96970607EA76A9|String|是|
|ticket|定单id|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|ticket|定单号|String|是|
|symbol_en|交易品种(英文)|String|是|
|symbol_cn|交易品种(中文)|String|是|
|action|交易类型 [0=>'买涨', 1=>'买跌', 2=>'挂单买涨', 3=>'挂单买跌', 4=>'挂单追涨', 5=>'挂单追空', 6=>'存款', 7=>'信用']|Integer|是|
|profit|收益|Double|是|
|open_price|开仓价格|String|是|
|close_price|平仓价格|String|是|
|volume|平仓手数|Double|是|
|close_time|平仓时间|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|144|定单类型错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|300|请求错误|
|303|安全验证失败|

```json
{
    "is_succ": true,
    "error_msg": "交易成功",
    "error_code": 0,
    "data": {
        "ticket": 770526,
        "symbol_en": "AUDCHF200",
        "action": 0,
        "symbol_cn": "澳元瑞郎",
        "open_price": 0.73326,
        "profit": -0.31,
        "close_price": 0.73296
    }
}
```
---

## <h3 id="4-19">4.19 【我的银行卡】根据银行卡号前8位获取银行信息  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/bankcard/getBankByBin
说明：【个人中心】-【我的银行卡】根据银行卡号前8位获取银行信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|cardBin|银行卡号前8位或者更多如，51871800|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|cardCnname|银行中文名称|String|是|
|cardEnname|银行英文名称|String|是|
|cardCardname|银行卡名称|String|是|
|cardLogo|银行logo地址|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    {
      "cardUuid": "75DF0B7D50734FCEACC5E94EC48AA5AD",
      "cardCnname": "招商银行信用卡中心",
      "cardEnname": "",
      "cardCardname": "招商银行信用卡中心·MASTER信用金卡",
      "cardLogo": ""
   }
}
```
---

## <h3 id="4-20">4.20 【我的银行卡】根据个人信息获取银行列表  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/mybank/getBankCardList
说明：【个人中心】-【我的银行卡】根据个人信息获取银行列表

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：DA2C138A8D4A354C0E28CBD2251A590B|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|mybankUuid|唯一标示|String|是|
|mybankAccountuuid|登录人唯一标示|String|是|
|mybankBankuuid|银行关联唯一标示|String|是|
|mybankCnname|银行名称（中文）|String|是|
|mybankEnname|银行名称（英文）|String|是|
|mybankCardholder|持卡人姓名|String|是|
|mybankBankcard|卡号|String|是|
|mybankLogo|银行LOGO|String|是|
|mybankBranch|分行|String|是|
|mybankColorleft|背景颜色起始色值|String|是|
|mybankColorright|背景颜色结束色值|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    [
            {
         "mybankUuid": "5232BA2EA5A54B3DBC5DF93CA38065A6",
         "mybankAccountuuid": "2A14EEDFF128452888BF0EAA5928BBA9",
         "mybankBankuuid": "D29F6C2A2E7843E79FD04A7CF8D776B1",
         "mybankCnname": "建设银行",
         "mybankEnname": "CCB HZ",
         "mybankCardholder": "张加虎",
         "mybankBankcard": "6222801540701035750",
         "mybankLogo": null,
         "mybankColorleft": "#06c6d7",
         "mybankColorright": "#37b7ed",
         "mybankBranch": "杭州文辉支行"
         
      },
            {
         "mybankUuid": "14A50BD059B9474B9739E0912B95FF2F",
         "mybankAccountuuid": "2A14EEDFF128452888BF0EAA5928BBA9",
         "mybankBankuuid": "9050C30F6C5347308391139449A94537",
         "mybankCnname": "中国银行",
         "mybankEnname": "BOC",
         "mybankCardholder": "肖竹欣",
         "mybankBankcard": "6217856200013927004",
         "mybankLogo": null,
         "mybankColorleft": "#06c6d7",
         "mybankColorright": "#37b7ed",
         "mybankBranch": "杭州文二支行"
      },
            {
         "mybankUuid": "FF728374BA9B498894188B114C4118A2",
         "mybankAccountuuid": "2A14EEDFF128452888BF0EAA5928BBA9",
         "mybankBankuuid": "027247A7EB054026931C2E3AAC528C09",
         "mybankCnname": "工商银行",
         "mybankEnname": "ICBC",
         "mybankCardholder": "刘攀",
         "mybankBankcard": "6212261202029407799",
         "mybankLogo": null,
         "mybankColorleft": "#06c6d7",
         "mybankColorright": "#37b7ed",
         "mybankBranch": "杭州文三支行"
      }
   ]
}
```
---

## <h3 id="4-21">4.21 【我的银行卡】新增我的银行卡信息  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/mybank/addBankCard
说明：【个人中心】-【我的银行卡】新增我的银行卡信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：DA2C138A8D4A354C0E28CBD2251A590B|String|是|
|mybankBankuuid|银行关联唯一标示|String|是|
|mybankCardholder|持卡人姓名|String|是|
|mybankBankcard|卡号|String|是|
|mybankBranch|银行分行|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="4-22">4.22 【我的银行卡】删除我的银行卡信息  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/mybank/delBankCard
说明：【个人中心】-【我的银行卡】删除我的银行卡信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：DA2C138A8D4A354C0E28CBD2251A590B|String|是|
|mybankBankuuid|银行关联唯一标示|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="4-23">4.23 【充值提现】获取入金汇率  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/getExchangeRate
说明：【个人中心】-【充值提现】获取入金汇率

**请求参数：**

无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果，空|Object|是|
|exchange_rate|汇率|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|1|获取失败|

```json
{
    "error_code": 0,
    "error_msg": "",
    "is_succ": true,
    "exchange_rate": "6.2716"
}
```
---

## <h3 id="4-24">4.24 【充值提现】获取出金汇率  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/application/getWithdrawRate
说明：【个人中心】-【充值提现】获取出金汇率

**请求参数：**

无

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果，空|Object|是|
|withdraw_rate|汇率|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|1|获取失败|

```json
{
    "is_succ": true,
    "error_msg": "",
    "error_code": 0,
    "withdraw_rate": "6.1716"
}
```
---

## <h3 id="4-25">4.25 获取默认银行卡信息  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/mybank/getDefaultBank
说明：【充值提现】-【提现】获取默认银行卡信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：DA2C138A8D4A354C0E28CBD2251A590B|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果，空|Object|是|
|mybankUuid|唯一标示|String|是|
|mybankAccountuuid|登录人唯一标示|String|是|
|mybankBankuuid|银行关联唯一标示|String|是|
|mybankCnname|银行名称（中文）|String|是|
|mybankEnname|银行名称（英文）|String|是|
|mybankCardholder|持卡人姓名|String|是|
|mybankBankcard|卡号|String|是|
|mybankLogo|银行LOGO|String|是|
|mybankBranch|分行|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|1|获取失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    {
      "mybankUuid": "5232BA2EA5A54B3DBC5DF93CA38065A6",
      "mybankAccountuuid": "201600010",
      "mybankBankuuid": "D29F6C2A2E7843E79FD04A7CF8D776B1",
      "mybankCnname": "建设银行",
      "mybankEnname": "CCB HZ",
      "mybankCardholder": "张加虎",
      "mybankBankcard": "6222801540701035750",
      "mybankLogo": null,
      "mybankBranch": "杭州文辉支行",
      "mybankIsdefault": null
   }
}
```
---

## <h3 id="4-26">4.26 修改默认银行卡信息  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/mybank/checkBank
说明：【充值提现】-【选择银行卡】修改默认银行卡信息

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：DA2C138A8D4A354C0E28CBD2251A590B|String|是|
|mybankUuid|银行卡唯一标示|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果，空|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|1|获取失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="4-27">4.27 智付入金  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/payment/deposit
说明：【充值提现】-【入金】充值接口

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：DA2C138A8D4A354C0E28CBD2251A590B|String|是|
|amount|入金金额(美金usd)|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|usd_amount|美金金额|String|是|
|rmb_amount|人民币金额|String|是|
|order_no|入库订单id|String|是|
|call_back_url|智付回调地址|String|是|
|order_time|申请入金时间|String|是|
|product_name|商品名称|String|是|
|sign|签名|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|303|安全验证失败|

```json
{
    "error_code":0,
    "error_msg":"成功",
    "is_succ":true,
    "data":{
        "usd_amount":"260",
        "rmb_amount":"1630.62",
        "order_no":"952433",
        "call_back_url":"http://demo.tigerwit.com/action/public/v4/zhifupay",
        "order_time":"2016-09-06 15:20:54",
        "product_name":"馒头充值",
        "sign":"fdsfkei%2Briegkgffdlkmkflsmfs%2Bgjdsgdf%2Bgdfgds"
    }
}
```
---

## <h3 id="4-28">4.28 出金  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/payment/withdraw
说明：【充值提现】-【出金】提现接口（出金前需要先转化汇率）

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|sessionId|认证令牌：DA2C138A8D4A354C0E28CBD2251A590B|String|是|
|mybankUuid|出金银行卡唯一标示|String|是|
|amount|申请出金金额(美金)|String|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|usd_amount|出金金额(美元)|String|是|
|rmb_amount|出金金额(人民币)|String|是|
|order_no|入库定单id|String|是|
|rate|出金汇率|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|101|传递参数错误|
|105|获取不到第三方用户信息或者老虎账户信息|
|303|安全验证失败|
|116|该订单已经提交，不要重复提交|
|112|出金必须大于20美金|
|113|你还有复制的高手或者还有交易定单，请取消复制然后再出金|
|114|出金余额不足|
|115|出金失败,系统错误|
|123|银行卡信息和实名信息不能为空|
|400|系统错误|

```json
{
    "is_succ": true,
    "error_msg": "",
    "error_code": 0,
    "data": {
        "order_no": 951778,
        "usd_amount": 20,
        "rmb_amount": 123.43,
        "rate": 6.1716
    }
}
```
---

## <h3 id="4-29">4.29 出金入金回调接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/accountflush/accountRecords
说明：入金出金结束后回调的接口

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|---|
|order_no|第三方入库订单号|varchar(32)|是|
|order_amount|出金入金金额（美元）|varchar(32)|是|
|trade_status|'SUCCESS' =>出金入金成功, 'FAIL'=>出金入金失败|varchar(16)|是|
|function|'WITHDRAW' =>出金, 'DEPOSIT'=>入金|varchar(16)|是|
|private_key|第三方私有key|varchar(32)|是|
|partner_key|第三方的合作伙伴Key|varchar(32)|是|
|partner_secret|第三方的合作伙伴Secret|varchar(64)|是|
|signature|签名|varchar(64)|是|

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|获取成功|
|300|请求失败|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data": ""
}
```
---

## <h3 id="5-1">5.1 PC端大额入金接口  [（返回目录）](#0-0)</h3>

	POST https://www.mantou360.com:88/public/bun/payment/pay
说明：馒头金融大额入金调用接口

**请求参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|---|
|sessionId|第三方入库订单号|varchar(32)|是|
|amount|出金入金金额（美元）|Double|是

**返回参数：**

|参数名称|说明|类型|是否必须|
|---|---|---|---|
|is_succ|是否成功:true 成功；false 失败|Boolean|是|
|error_code|返回码：0是获取成功|Integer|是|
|error_msg|返回信息|String|否|
|data|返回结果|Object|是|
|url|大额入金支付地址|String|是|
|order_no|订单编号|String|是|

**返回码说明：**

|返回码（error_code）|说明|
|---|---|
|0|请求成功|
|1|传参类型不能为空|

```json
{
   "is_succ": true,
   "error_msg": "",
   "error_code": 0,
   "data":    {
      "url": "/action/public/v4/pay_order/9524033",
      "order_no": 9524033
   }
}
```
---