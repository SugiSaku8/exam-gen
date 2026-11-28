# 類題生成システム
### Made By Carnation Studio 
基盤データシステム確立:[syari3/proof](https://github.com/syari3/proof/tree/theorem-catalog-foundation)  
システム設計:@sugisaku8   
UI制作:@sugisaku8  
### How to run 
1. 暗号鍵を生成  
```
openssl req -x509 -newkey rsa:2048 -nodes -sha256 -days 365 -keyout key.pem -out cert.pem -subj "/CN=127.0.0.1"
```
2. http-serverのhttpsモードでサーバー作成  
```
http-server -S -p 8080 
```
(一度1を実行したら再び1を実行しなくて良いです。)  

(C)2026 CarnationStudio  