<br/>[<<返回文档首页](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-core-client/wiki/home)<br/>

### 功能描述
* method: get.consumer.credit
* 指定商户通过信用飞渠道支付后，用户贷款数据明细。

### 请求参数说明
参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
merchant_ids|商户号|String|否|商户在首付侧开通的分配的商户号|'10302100008, 10302100011, 10302100019'
start_time|记录开始时间|String|否|用户贷款记录生成开始时间|2018-12-01 00:00:00, 默认此刻向前一月
end_time|记录开始时间|String|否|用户贷款记录生成结束时间|2019-01-01 00:00:00, 默认此刻

### 请求参数示例
```json
{
    "merchant_ids":"10302100008, 10302100011, 10302100019",
    "start_time":"2018-12-01 00:00:00",
    "end_time":"2019-01-01 00:00:00"
}
```

### 相应参数说明
参数|参数名称|类型|描述 
----|------|----|----
id |表自增id|String|
bill_number|账单号|String|
user_id|用户id|String|
external_bill_number|京东分期单号|String|
period_number|第几期|String|
payment_deadline|还款期限|String|
paid_time|还款时间|String|
payment_type|支付渠道|String|
payment_number|支付单号|String|
amount|付款金额|String|
overdue_fee|逾期天数|String|
should_pay_amount|应付金额|String|
order_number|订单号|String|
created_time|创建时间|String|
last_modified_time|最后更新时间|String|
loan_number|请款号|String|
id_card_number|身份证号|String|
days_overdue|逾期天数|String|
refund_amount|退款金额|String|
refund_overdue_fee|退逾期费|String|
bill_type|账单类型|String|free、installment
pay_status|支付状态|String|paid、sub_paid、unpaid、transferred、unpaid
channel|贷款类型|String|credit、cash

### 响应参数示例
```json
{
    "data":[
        {
            "id":1824633,
            "bill_number":"201804061827230525101",
            "user_id":1152591,
            "external_bill_number":"201804064712236001",
            "period_number":1,
            "payment_deadline":"2018-05-06 18:27:23",
            "paid_time":null,
            "payment_type":"",
            "payment_number":"",
            "amount":133120,
            "overdue_fee":0,
            "should_pay_amount":133120,
            "order_number":"20180406182205598",
            "created_time":"2018-04-06 18:27:23",
            "last_modified_time":"2018-05-04 08:29:09",
            "loan_number":"201804061827049617",
            "id_card_number":"320222198003243682",
            "days_overdue":0,
            "refund_amount":0,
            "refund_overdue_fee":0,
            "bill_type":"installment",
            "channel":"credit"
        },
        {
            "id":1824634,
            "bill_number":"201804061827230525102",
            "user_id":1152591,
            "external_bill_number":"201804064712236002",
            "period_number":2,
            "payment_deadline":"2018-06-06 18:27:23",
            "paid_time":null,
            "payment_type":"",
            "payment_number":"",
            "amount":133120,
            "overdue_fee":0,
            "should_pay_amount":133120,
            "order_number":"20180406182205598",
            "created_time":"2018-04-06 18:27:23",
            "last_modified_time":"2018-05-04 08:29:09",
            "loan_number":"201804061827049617",
            "id_card_number":"320222198003243682",
            "days_overdue":0,
            "refund_amount":0,
            "refund_overdue_fee":0,
            "bill_type":"installment",
            "channel":"cash"
        }
    ],
    "code":"10000",
    "message":"请求成功"
}
```