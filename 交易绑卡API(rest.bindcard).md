<br/>[<<返回文档首页](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-core-client/wiki/home)<br/>

### 功能描述
method: rest.bind-card<br/>
商户请求首付游生成支付信息。<br/>
app接入请尽量将webview上面native bar的底背景置成白色

### 请求参数说明
参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
trade_number|首付游订单号|String|是|用户在商家的订单侧重旅游业务，称之为业务订单|201803091545072690
name|用户名称|String|是|绑定的用户名称|张三
bank_card|用户卡号|String|是|绑定的卡号|6228480211231755811
mobile|用户手机号码|String|是|绑定的手机号码|18629488128
trade_number|用户订单号|String|否|报出需要绑卡的trade_number|卡号

### 当rest.create返回结果code=4005，且有trade_number时候，请求参数需要trade_number

### 响应参数示例
```json
{
    "code":"10000",
    "message":"请求成功",
    "trade_number":"201803091545072690",
}
```