## 初次安装

### 通用
项目基于酷Q以及[CQ-HTTP-API](https://github.com/richardchien/coolq-http-api)，使用前请确保酷Q已安装并且CQ-HTTP插件已启用  
通信方式为websocket，使用了[Node-CQ-websocket](https://github.com/momocow/node-cq-websocket)，在CQ-HTTP中必须设置`use-ws : true`

### Linux和Docker
~~Linux主机建议使用[Docker版CQ](https://cqp.cc/t/34558)或由[CQ-HTTP提供的Docker镜像](https://cqhttp.cc/docs/4.15/#/Docker)  
启动参数设置 `-p 6700:6700 -e CQHTTP_USE_WS=true` (端口6700映射，使用websocket)~~   
**R.I.P.** CQ

### go-cqhttp
设置中确认ws_config栏，ws已打开，端口和bot设置一致  

### NodeJS
Bot的NodeJS浓度为100%，部署前把把[Node](https://nodejs.org/)装好  

### MongoDB
Bot的数据存储方式为[MongoDB](https://www.mongodb.com/try/download/community)，所以这个也要装上，通信端口为**默认的27017不要改**  

### Bot部署流程
```bash
git clone https://github.com/Ninzore/Wecab.git
cd Wecab
cp config.default.json config.json
npm i
```
1. 使用git或者下载整个项目的zip并解压放到个好位置
2. 进入Wecab目录
3. 复制一份config.default.json并且改名为config.json，建议把admin的值改了
4. npm i
5. npm run pm2start
6. pm2stop暂停，pm2restart重启，pm2log查看日志