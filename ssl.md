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
CA: Certofocate Authority 证书授权中心  
签证机构：CA  
注册机构：RA  
证书吊销列表：CRL  
证书存取库：  
------
>证书申请及签署步骤
>>1.生成申请请求  
>>2.RA核验  
>>3.CA签署  
>>4.获取证书  

1. 创建所需的文件
	```bash
	# touch index.txt  
	# echo 01> serial  
	```
	确保目录存在  
2. CA自签证书  
	a. 生成私钥  
	```bash
	# (umask 077; openssl genras -out private/cakey.pem 2048)
	```
	b. 自签
	```bash
	# openssl req -new -x509 -key private/cakey.pem -days 3650 -out cacert.pem  
	```
	-new: 生成新的证书签署请求  
    -x509: 生成新的自签证书，专用与生成CA证书  
    -key: 生成请求是用到的私钥文件  
3. 发证  
    a. 在需要证书的主机上生成私钥文件
    ```bash
    # (umask 077;openssl genrsa -out aaa.key)  
    ```
    b. 利用私钥生成证书请求  
    ```bash
    # openssl req -new -key aaa.key -days 3650 -out aaa.csr  
    ```

    c. 把请求传送个CA证书服务器  
    ```bash
    # scp aaa.csr root@"ca_ip"
    ```
    d. CA签署证书，并返回  
    ```bash
    # openssk ca -in aaa.csr -out aaa.crt -days 3650 
    ```
4. 查看证书中的信息：  
    ```bash
    openssl -x509 -in aaa.crt -noout -text|-subject|-serial  
    ```
5. 吊销证书  
    a. 获取证书的序列号serial(客户端提出)  
    ```bash
    # openssl x509 -in aaa.crt -noout -serial
    ```
    b. CA服务器  
    根据客户端提交的serial和subject信息，对比检验是否与index.txt文件中的信息一致。  
    吊销证书：  
    ```bash
    openssl ca -revoke aaa.crt
    ```

    c. 生成吊销证书编号（第一次吊销证书时）  
    ```bash
    # echo 01>/path/crlnumber
    ```

    d. 更新证书吊销列表  
    ```bash
    # openssl ca -gencrl -out xxx.crl
    ```

    e. 查看crl文件  
    ```bash
    # openssl crl -in /path/xxx.crl -noout -text
    ```
