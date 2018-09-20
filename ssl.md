### OLD
1. 生成 带密码的 rsa key
```bash
openssl genrsa -des3 -out www.yourdomain.com.pass. key 2048
```
2. 导出成没有密码的 rsa key
```bash
openssl rsa -in www.yourdomain.com.pass.key -out www.yourdomain.com.key
```
3. 用导出的没有密码的 rsa key 生成 csr
```bash
openssl req -new -key www.yourdomain.com.key -out www.yourdomain.com.csr
```
4. csr去申请ssl证书。生成后会得到  crt 证书 然后在 nginx里进行配置。参考 `devops-scripts` 里的 `nginx/ssl.conf`

### NEW 自签过程
>证书申请及签署步骤
>>1.生成申请请求  
>>2.RA核验  
>>3.CA签署  
>>4.获取证书  

1. 创建所需的文件
	```bash
	touch index.txt  
	echo 01> serial  
	```
	确保目录存在  
2. CA自签证书
	a. 生成私钥
	```bash
	(umask 077; openssl genras -out private/cakey.pem 2048)
	```
	b. 自签
	```bash
	openssl req -new -x509 -key private/cakey.pem -days 3650 -out cacert.pem
	```
	-new: 
