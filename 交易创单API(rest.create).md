<br/>[<<返回文档首页](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-core-client/wiki/home)<br/>

###功能描述
method: rest.create<br/>
商户请求首付游生成首付游交易单。<br/>
###app接入请尽量将webview上面native bar的底背景置成白色


###请求参数说明

参数|参数名称|类型|必填|描述|范例 
----|------|----|----|----|----
merchant_order_id |商户订单号 |String |是 |用户在商家的订单侧重旅游业务，称之为业务订单 |10010101
product_type |产品类型 |String |是 |产品类型：free_tour：自由行group_tour：跟团游local_tour：当地游
flight：机票 |flight
product_name |产品名称 |String |是 |产品名称 |上海到东京五天三晚自由行
product_url |产品url |String |否 |产品url |http://xx.com/products/10847841
product_id |产品id |String |否 |产品id号 |10847841
order_amount |订单总价 |Int |是 |订单总价（单位为分），最小为1200 |200000（2000元）
periods |分期数 |Int |否 |订单分期数，目前支持1,3,6,12，不传或0则用户可选（1为新增，用户会进入授信流程） |12
time_limit |订单有效时长 |Int |是 |订单有效时长（分钟），超过有效时间首付游将关闭该交易 |30
tourist_adult_number |成年出行人数 |Int |是 |大于12周岁的是成年 |1
tourist_kid_number |儿童出行人数 |Int |是 |2周岁（含）到12周岁（含）间的是儿童 |0
tourist_baby_number |婴儿出行人数 |Int |是 |小于2周岁的是婴儿 |0
flight_number |航班号 |String |否 |航班号（联程机票只需传输第一个航段的航班号） |Ca9583
departure |出发城市 |String |是 |出发城市（联程机票只需传输第一个出发城市） |上海
arrival |目的地城市 |String |是 |目的地城市（联程机票只需传输最后一个目的地城市） |东京
departure_date |出发日期 |String |是 |出发日期（格式yyyy-MM-dd） |2016-03-04
return_date |返程日期 |String |否 |单程机票该项可为空 |2016-03-26
departure_time |出发时间 |String |否 |出发时间（格式yyyy-MM-dd HH:mm:ss） |2016-03-04 09:52:00
arrival_time |到达时间 |String |否 |到达时间（格式yyyy-MM-dd HH:mm:ss） |2016-03-04 12:35:00
hotel_class |酒店星级 |Int |否 |酒店星级：1, 2, 3, 4, 5 |4
source_type |订单来源类型 |String |是 |订单来源类型：ios, android, pc, wap, sdk可以根据此字段自动路由到pc或mobile. |android
extra_param |额外参数 |String |否 |若使用该字段，则用户传非空值，收单接口原样返回 |android
return_url |回调地址 |String |是 |页面回调地址 |https://xxx.com/return
notify_url |通知地址 |String |是 |异步通知地址 |https://xxx.com/after-pay-notify
tourists |出行人列表(只传大人信息) |Array <Tourist> |是 |出行人列表，根据出行人数填写，Tourist定义详见下方。 |出行人列表，根据出行人数填写，Tourist定义详见下方。

###响应参数示例
```json

{
    "trade":{
        "created_ip":"47.93.76.136",
        "version":"2.0",
        "merchant_id":"3300000001",
        "external_order_id":1520935932,
        "return_url":"http://sdk.sfydev.com/after_pay_return.php",
        "biz_content":"{"merchant_order_id":1520935932,"product_type":"flight","product_name":"leon测试订单【牡丹差旅服务年卡_金卡】","product_url":"https:\/\/m.shootout.com\/products\/1001363","product_id":"1001215","order_amount":120000,"periods":0,"time_limit":60,"tourist_adult_number":2,"tourist_kid_number":0,"tourist_baby_number":0,"flight_number":"ca9573","departure":"XMN","arrival":"PEK","departure_date":"2017-09-11","return_date":"2019-12-25","departure_time":"2018-03-04 09:52:00","arrival_time":"2019-03-04 12:35:00","hotel_class":0,"source_type":"wap","return_url":"http:\/\/sdk.sfydev.com\/after_pay_return.php","notify_url":"http:\/\/sdk.sfydev.com\/after_pay_notify.php","tourists":[{"name":"孙宇豪","name_spelling":"sunyuhao","id_card_number":"310230199312224154","mobile":"13701710735","email":"173180213@qq.com"}]}",
        "created_time":"2018-03-13 18:12:12",
        "trade_number":"201803131812053563",
        "sms_channel":"clan",
        "id":1428601,
        "product_id":"1001215",
        "product_name":"leon测试订单【牡丹差旅服务年卡_金卡】",
        "product_type":"flight",
        "product_url":"https://m.shootout.com/products/1001363",
        "price":120000,
        "time_limit":60,
        "tourist_number":2,
        "tourist_kid_number":0,
        "tourist_baby_number":0,
        "flight_number":"ca9573",
        "departure":"XMN",
        "arrival":"PEK",
        "departure_date":"2017-09-11",
        "return_date":"2019-12-25",
        "departure_time":"2018-03-04 09:52:00",
        "arrival_time":"2019-03-04 12:35:00",
        "source_type":"wap",
        "emergency_name":null,
        "emergency_mobile":null,
        "emergency_relationship":null,
        "notify_url":"http://sdk.sfydev.com/after_pay_notify.php",
        "pay_option":"undecided",
        "order_count":0,
        "is_owner_confirmed":0,
        "check_status":"unchecked",
        "periods":2,
        "status_modified_time":"2018-03-13 18:12:12",
        "extra_param":null,
        "channel_fee_discount":0,
        "channel_fee":0,
        "merchant_channel":"",
        "sdk_branch":"sdk3",
        "merchant_name":"测试商户号",
        "merchant_discount_name":"服务费爱免不免",
        "merchant_discount":0
    },
    "tourist":{
        "id":1052301,
        "trade_id":1428601,
        "name":"孙宇豪",
        "id_card_number":"310230199312224154",
        "mobile":"13701710735",
        "is_main":1,
        "email":"173180213@qq.com",
        "name_pinyin":"SUNYUHAO",
        "passport_number":""
    },
    "fake_trade_count":"500,942",
    "is_need_guide":false,
    "sdk_branch":"sdk3",
    "merchant_activity":{
        "2":{
            "type":"立减",
            "memo":"随机立减30~2018元"
        },
        "4":{
            "type":"立减",
            "memo":"随机立减30~2018元"
        },
        "7":{
            "type":"立减",
            "memo":"随机立减30~2018元"
        },
        "13":{
            "type":"立减",
            "memo":"随机立减30~2018元"
        }
    },
    "pay_info":{
        "order_amount":120720,
        "down_payment":0,
        "monthly_payment":120720,
        "original_down_payment":0,
        "original_monthly_payment":120720,
        "sfy_fee":720,
        "original_sfy_fee":720,
        "sfy_fee_discount":"1",
        "discount_amount":0,
        "periods":2,
        "sfy_total_fee":720,
        "original_sfy_total_fee":720,
        "sfy_period_fee":"[0,720]",
        "credit_amount":120720,
        "discount_type":"",
        "discount_flag":false,
        "price":120000
    },
    "is_new_credit":true,
    "credit":{
        "total":800000,
        "used":0,
        "left":800000,
        "credit_amt":0
    },
    "coupons":{
        "selected":[

        ],
        "items":[

        ]
    },
    "code":"10000",
    "message":"请求成功"
}
```