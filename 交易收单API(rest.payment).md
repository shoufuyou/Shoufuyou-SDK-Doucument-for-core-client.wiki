<br/>[<<返回文档首页](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-core-client/wiki/home)<br/>

###功能描述
method: rest.payment<br/>
商户请求首付游生成支付信息。<br/>
###app接入请尽量将webview上面native bar的底背景置成白色


###请求参数说明

参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
merchant_order_id |商户订单号 |String |是 |用户在商家的订单侧重旅游业务，称之为业务订单 |10010101
trade_number|首付游订单号|String|是|用户在商家的订单侧重旅游业务，称之为业务订单|201803091545072690
discount_id|优惠券ID|Int|是|创单后，返回的可用券列表。|256
discount_type|折扣类型|String|是|折扣类型|order
periods|分期数|Int|是|用户下单所选分期数|3、6、12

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