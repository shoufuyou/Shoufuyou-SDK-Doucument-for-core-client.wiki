首付游系统致力于为旅游、商旅等行业的商户提供信用消费解决方案，商户可以通过接入首付游SDK的方式来使用首付游提供的各种服务，这里主要从技术层面来描述接入首付游SDK的方式和交互细节。<br/>

 __本文档主要描述了：__ <br  /><br  />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;首付游消费交易业务流程和应用示例<br  />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;商户服务器和首付游服务器交互接口的请求和应答规范<br  />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;首付游接口的公共参数，和每个业务接口的参数细节<br  />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;首付游标识应用规范[（点击下载）](https://github.com/shoufuyou/SDK-Doucument/blob/master/%E7%AC%AC%E4%B8%89%E6%96%B9%E5%BA%94%E7%94%A8%E5%B5%8C%E5%85%A5%E9%A6%96%E4%BB%98%E6%B8%B8%E6%A0%87%E8%AF%86%E4%BD%BF%E7%94%A8%E8%A7%84%E8%8C%83.zip)<br  />


 __本文档包含以下内容：__ <br  />

- [应用案例](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E5%BA%94%E7%94%A8%E6%A1%88%E4%BE%8B)<br/>

- [前端改造方案](https://github.com/shoufuyou/SDK-Doucument/blob/57535fbf8c7e1d097f05ccfb1f24fdcacbdb0547/%E9%A6%96%E4%BB%98%E6%B8%B8%E4%BF%A1%E7%94%A8%E6%94%AF%E4%BB%98%E5%90%88%E4%BD%9C%E6%96%B9%E6%A1%88.pdf)
- [名词解释](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E5%90%8D%E8%AF%8D%E8%A7%A3%E9%87%8A)<br/>
- [技术综述](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-core-client/wiki/首付游SDK技术综述)<br/>
- [业务流程](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E4%B8%9A%E5%8A%A1%E6%B5%81%E7%A8%8B)<br/>
- [请求响应报文格式说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E6%8A%A5%E6%96%87%E6%A0%BC%E5%BC%8F%E8%AF%B4%E6%98%8E)<br/>
 &nbsp;- [请求响应公共参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E8%AF%B7%E6%B1%82%E5%93%8D%E5%BA%94%E6%8A%A5%E6%96%87%E6%A0%BC%E5%BC%8F%E8%AF%B4%E6%98%8E)<br/>
- [首付游收单接口](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%A6%96%E4%BB%98%E6%B8%B8%E6%94%B6%E5%8D%95%E6%8E%A5%E5%8F%A3)<br/>
&nbsp;- [收单请求参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%A6%96%E4%BB%98%E6%B8%B8%E6%94%B6%E5%8D%95%E6%8E%A5%E5%8F%A3)<br/>
&nbsp;- [收单响应参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%A6%96%E4%BB%98%E6%B8%B8%E6%94%B6%E5%8D%95%E6%8E%A5%E5%8F%A3)<br/>
- [首付游交易查询接口](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%A6%96%E4%BB%98%E6%B8%B8%E4%BA%A4%E6%98%93%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)<br/>
&nbsp;- [查询请求参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%A6%96%E4%BB%98%E6%B8%B8%E4%BA%A4%E6%98%93%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)<br/>
&nbsp;- [查询响应参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%A6%96%E4%BB%98%E6%B8%B8%E4%BA%A4%E6%98%93%E6%9F%A5%E8%AF%A2%E6%8E%A5%E5%8F%A3)<br/>
- [退款接口](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%80%80%E6%AC%BE%E8%AF%B7%E6%B1%82%E6%8E%A5%E5%8F%A3)<br/>
&nbsp;- [退款请求参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%80%80%E6%AC%BE%E8%AF%B7%E6%B1%82%E6%8E%A5%E5%8F%A3)<br/>
&nbsp;- [退款响应参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%80%80%E6%AC%BE%E8%AF%B7%E6%B1%82%E6%8E%A5%E5%8F%A3)<br/>
- [首付游业务结果码对照表](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E9%80%9A%E7%94%A8%E7%BB%93%E6%9E%9C%E7%A0%81%E5%AF%B9%E7%85%A7%E8%A1%A8)<br/>
- [服务器异步通知说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%BC%82%E6%AD%A5%E9%80%9A%E7%9F%A5%E8%AF%B4%E6%98%8E)<br/>
&nbsp;- [异步通知参数说明](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%BC%82%E6%AD%A5%E9%80%9A%E7%9F%A5%E8%AF%B4%E6%98%8E)<br/>
&nbsp;- [异步通知特性](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%BC%82%E6%AD%A5%E9%80%9A%E7%9F%A5%E8%AF%B4%E6%98%8E)<br/>
&nbsp;- [异步通知触发条件](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%BC%82%E6%AD%A5%E9%80%9A%E7%9F%A5%E8%AF%B4%E6%98%8E)<br/>
- [环境配置](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)<br/>
- [常见问题](https://github.com/shoufuyou/Shoufuyou-SDK-Doucument-for-key-client/wiki/%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)<br/>

此外，首付游会提供相关开发语言的SDK和Demo，里面提供相关安全机制和编解码的Library，这里不再赘述。<br/>

[Java版下载](https://github.com/shoufuyou/SDK-Doucument/raw/master/shoufuyou-sdk-java-2.3.0.zip)  
[PHP版下载](https://github.com/shoufuyou/SDK-Doucument/raw/master/shoufuyou-sdk-php-2.3.0.zip)  
[C#版下载](https://github.com/shoufuyou/SDK-Doucument/raw/master/shoufuyou-sdk-csharp-v2.3.0.zip)