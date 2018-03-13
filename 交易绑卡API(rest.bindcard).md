<br/>[<<返回文档首页](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-core-client/wiki/home)<br/>

###功能描述
method: rest.bind-card<br/>
商户请求首付游生成支付信息。<br/>
###app接入请尽量将webview上面native bar的底背景置成白色


###请求参数说明

参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
trade_number|首付游订单号|String|是|用户在商家的订单侧重旅游业务，称之为业务订单|201803091545072690
tourist|用户数据|String|是|绑定的用户信息|[{"id":123,"name":"张三","idCardNumber":"61048119927013453","mobile":"13216939764","isMain":1}]

###响应参数示例
```json
{
    "code":"10000",
    "message":"10000",
    "trade_number":"201604281451098465",
    "trade_status":"PAY_SUCCESS",
    "merchant_order_id":"201604181725081345",
    "order_amount":"180000"
}
```