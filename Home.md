#ztb 文档
caiyuZTB分支上为最新代码
## 结构
Networks是网络层 Models是数据层 Tools主要放第三方SDK Others里是配置的一些宏定义
![](https://github.com/hydraCy/ztbDocument/blob/master/1560481686699.jpg)
### 模块
TabBar的四个模块，首页，互助，健康，我的 分别在Home，Certificate，Health，Profile下。其中Health为WebView。
#### 首页
首页的产品逻辑为 网络层获取不同类型的产品，部分产品直接跳入原生页面进行支付，部分产品跳入网页，由网页端完成支付。


