# ztb文档
caiyuZTB分支上为最新代码
## 结构
Networks是网络层 Models是数据层 Tools主要放第三方SDK Others里是配置的一些宏定义
![](https://github.com/hydraCy/ztbDocument/blob/master/1560481686699.jpg)
### 模块
TabBar的四个模块，首页，互助，健康，我的 分别在Home，Certificate，Health，Profile下。其中Health为WebView。
#### 首页
首页的产品逻辑为 网络层获取不同类型的产品，部分产品直接跳入原生页面进行支付，部分产品跳入网页，由网页端完成支付。根据不同的产品ID来控制，具体需求根据产品要求调整。
#### 互助
互助页面包含用户所有保障卡，会通过下面的接口获取，卡的种类包括基础卡和附加服务，其中附加服务会绑定在基础卡上一并显示出来
``` objectC
[WebApiClient getCardListWithBlock:^(NSArray *array, HttpsRequestErrorCode errorCode, NSString *message) 
```
通过这个函数组合基础卡和附加服务
``` objectC
 [self filterProdcutData:array]
```
#### 支付流程
产品支付包含两部分，卡支付以及附加服务支付。AidProductPayViewController为卡支付（标准版），AttachProductPayViewController为附加服务支付（全民药神，住院应急金）




