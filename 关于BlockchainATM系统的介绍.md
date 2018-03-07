## 由来：
-------------------
首先，本人来自于银行的ATM系统前端开发团队，2017年11月中旬公司发起了以物联网、大数据、人工只能、区块链等为主题的首届科技创新大赛，团队成员Charles (github id: charlesgao12)，提出了自己的原型设计，当前ATM的跨行跨地交易，实际上要通过银联、visa、mater等中间机构做交易中转并收取客人手续费，实际上手续费是很高的.
![传统ATM的中间中转机构](https://github.com/yifon/BlockchainATM/blob/master/design/%E4%BC%A0%E7%BB%9FATM%E7%B3%BB%E7%BB%9F.png)   
所以他提出想要搭建基于区块链的ATM交易平台，用这个平台取代银联等第三方机构的作用，实现交易从ATM到客人所属银行的交易直连。  
接着他开始组建团队。团队的开发成员主要有3人，分工切成：前端设计／开发，区块链核心层设计／开发，后台系统设计／开发。本人主要负责前端部分。这里主要用3家银行为代表，分别为A,B,C银行，每家银行各有两台ATM在区块链上运行，分别为A001,A002;B001,B002;C001,C002
![原型设计2](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%8E%9F%E5%9E%8B2.png)  
以跨行取款为例子，设计区块链对交易的交互。
![原型设计1](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%8E%9F%E5%9E%8B1.png)  
总决赛时间是12月15号，决赛时间是12月13号，再之前还有一轮原型设计的筛选。
总决赛主要进行demo演示，架构设计分析，以及回答集团高层们和外部嘉宾（腾讯AI相关部分的副总裁Bob）从不同商业价值等观点提出的问题。最后获得亚军。  
项目源码：https://github.com/yifon/SST_BlockChain  
demo：比较可惜，由于阿里云服务器的回收，暂时已经下线

## 接着：
-------------------
比赛后时间比较多，我开始思考将整个系统进行重构，全栈开发，以更好地理解前后端的交互以及区块链系统的应用。

## 需求：
-------------------
仍然是用ATM作为区块链应用的切入点。比赛的项目解决的是银联、visa、master等中间机构中心化的问题，让ATM的交易跟其所属的后台银行直连。我觉得后台银行这部分其实还是有中心化的思想的，所以想着干脆把区块链当成一个交易所一样，客人的交易直接通过ATM在区块链系统上记录即可，不再与后台银行进行交互。当然这是出于IT角度比较理想化的设计，实际应用中还有很多金管局等限制。
![区块链ATM交易所原型](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%8C%BA%E5%9D%97%E9%93%BE%E4%BA%A4%E6%98%93%E6%89%80%E5%8E%9F%E5%9E%8B.png)
## 系统前提：
-------------------
0.姑且命名为“区块链ATM交易所”  
1.基于以太坊，每个ATM运行在区块链网络上，拥有一个独立的节点，所有的ATM构成一个私有链网络。  
2.每个ATM和在区块链ATM交易所做交易的客人都必须在区块链系统上注册账户。  
3.支持查询、取款、转账、存款等4种交易。  
## 系统设计：
-------------------
1.设计一个区块链的维护后台，支持ATM的注册、查询；客人的注册、查询；银行的注册、查询；银行卡BIN的注册、查询；交易信息的查看、区块链余额实时分布的查看；  
2.设计MongoDB数据库，用于存储银行、BIN、银行卡、ATM等信息，它们的关联关系还是要遵循传统的设计，此系统只是做交易记账的去中心化，其它部分的功能扔保留不变；  
3.设计智能合约实现查询、转账、存款、取款等的交易逻辑设计；  
4.前端页面设计  
5.前端与后台，后台与数据库以及区块链的交互设计。  
## 系统实现：
-------------------
# 后台维护系统功能： 
------------------- 
### 1.ATM注册（blur区块链账户时要ajax查询其是否在区块链中存在）：  
![ATM信息录入页](https://github.com/yifon/BlockchainATM/blob/master/design/ATM%E4%BF%A1%E6%81%AF%E5%BD%95%E5%85%A5%E9%A1%B5.png)  
### 2.ATM信息修改页(此部分要根据已有信息进行预填充，还有一些比较细节的数据库交互设计请参考代码)： 
![ATM信息修改页](https://github.com/yifon/BlockchainATM/blob/master/design/ATM%E4%BF%A1%E6%81%AF%E4%BF%AE%E6%94%B9%E9%A1%B5.png)    
### 3.ATM信息列表页（账户状态是查询账户是否存在）：  
![ATM信息列表页](https://github.com/yifon/BlockchainATM/blob/master/design/ATM%E5%88%97%E8%A1%A8%E9%A1%B5.png)    
### 4.ATM详情页(此部分其实就是把未在列表页展示的部分展示了，此处的余额是实际的区块链账户余额，)：  
![ATM详情页](https://github.com/yifon/BlockchainATM/blob/master/design/ATM%E8%AF%A6%E6%83%85%E9%A1%B5.png)    
### 5.银行卡信息录入页，就是客人信息录入页（blur区块链账户时要ajax查询其是否在区块链中存在）：  
![银行卡信息录入页](https://github.com/yifon/BlockchainATM/blob/master/design/%E9%93%B6%E8%A1%8C%E5%8D%A1%E4%BF%A1%E6%81%AF%E5%BD%95%E5%85%A5%E9%A1%B5.png)    
### 6.银行卡信息修改页(此部分要根据已有信息进行预填充，还有一些比较细节的数据库交互设计请参考代码)：  
![银行卡信息修改页](https://github.com/yifon/BlockchainATM/blob/master/design/%E9%93%B6%E8%A1%8C%E5%8D%A1%E4%BF%A1%E6%81%AF%E4%BF%AE%E6%94%B9%E9%A1%B5.png)  
### 7.银行卡信息列表页（此处的余额是实际的区块链账户余额，账户状态是查询账户是否存在）：  
![银行卡信息列表页](https://github.com/yifon/BlockchainATM/blob/master/design/%E9%93%B6%E8%A1%8C%E5%8D%A1%E5%88%97%E8%A1%A8%E9%A1%B5.png)    
### 8. 银行注册页：  
![银行注册页](https://github.com/yifon/BlockchainATM/blob/master/design/%E9%93%B6%E8%A1%8C%E4%BF%A1%E6%81%AF%E5%BD%95%E5%85%A5%E9%A1%B5.png)  
### 9.银行信息列表页：  
![银行信息列表页](https://github.com/yifon/BlockchainATM/blob/master/design/%E9%93%B6%E8%A1%8C%E5%88%97%E8%A1%A8%E9%A1%B5.png)    
### 10.BIN注册页：  
![BIN注册页](https://github.com/yifon/BlockchainATM/blob/master/design/BIN%E4%BF%A1%E6%81%AF%E5%BD%95%E5%85%A5%E9%A1%B5.png)  
### 11.BIN信息页：  
![BIN信息页](https://github.com/yifon/BlockchainATM/blob/master/design/BIN%E4%BF%A1%E6%81%AF%E9%A1%B5.png)    
### 12.交易信息页（交易信息是记录在区块链中的，而不是存在银行的数据库里，MongoDB不记录交易信息）：
![交易信息页](https://github.com/yifon/BlockchainATM/blob/master/design/%E4%BA%A4%E6%98%93%E4%BF%A1%E6%81%AF%E9%A1%B5.png)  
### 13.实时余额分布（根据交易而去加加减减不同账户的余额，同样也是区块链记录的，不是MongoDB记录的）：
![实时余额分布](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%AE%9E%E6%97%B6%E4%BD%99%E9%A2%9D.png)

# 前端交易流程 
-------------------
共用的页面：   
### 1.首页：开始交易   
 ![开始交易页](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E5%BC%80%E5%A7%8B%E4%BA%A4%E6%98%93.png)
### 2.客人输入卡号和密码 (此时先需要从MongoDB查询卡号是否存在，获取注册的区块链账户，都存在才可以向下交易)：    
![输入卡号和密码](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E8%BE%93%E5%85%A5%E5%8D%A1%E5%8F%B7%E5%92%8C%E5%AF%86%E7%A0%81.png)  
### 3.选择操作的ATM (这些ATM是前面注册的ATM)
![选择操作的ATM](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E9%80%89%E6%8B%A9ATM.png)    
### 4.选择交易类型  (交易类型是ATM注册时标明该机器支持的交易，不同ATM支持的交易会不同)  
![选择交易类型](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E9%80%89%E6%8B%A9%E4%BA%A4%E6%98%93%E7%B1%BB%E5%9E%8B.png)    
![交易类型不同](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E4%BA%A4%E6%98%93.png)   

## 不同的页面： 
### 1.取款：  
输入取款数额：  
![输入取款数额](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E8%BE%93%E5%85%A5%E5%8F%96%E6%AC%BE%E6%95%B0%E9%A2%9D.png)  
结果：  
![取款结果](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E5%8F%96%E6%AC%BE%E7%BB%93%E6%9E%9C.png)  
### 2.转账：  
输入收款卡号和转账数额：  
![收款卡号和转账数额](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E8%BE%93%E5%85%A5%E8%BD%AC%E5%85%A5%E5%8D%A1%E5%8F%B7%E5%92%8C%E6%95%B0%E9%A2%9D.png)  
结果：  
![转账结果](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E8%BD%AC%E8%B4%A6%E7%BB%93%E6%9E%9C.png)  
### 3.查询余额：  
结果：
![查询余额结果](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E6%9F%A5%E8%AF%A2%E4%BD%99%E9%A2%9D%E7%BB%93%E6%9E%9C.png)  
### 4.存款：  
输入存款数额：  
![输入存款数额](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E8%BE%93%E5%85%A5%E5%AD%98%E6%AC%BE%E6%95%B0%E9%A2%9D.png)  
存款结果：  
![存款结果](https://github.com/yifon/BlockchainATM/blob/master/design/%E5%89%8D%E7%AB%AF%EF%BC%8D%E5%AD%98%E6%AC%BE%E7%BB%93%E6%9E%9C.png)  

# 说明
---------------
实际上考虑把应用部署上ECS,可惜我买的ECS太低配了，1核，2G内存，不够挖矿，所以等后期公网服务器搞定了再做优化和部署。





