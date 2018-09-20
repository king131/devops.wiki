### 系统配置

[公司mac地址和ip地址绑定](mac-ip)

[SysVinit 和 Systemd 备忘录](sysv-systemd)

[ssl 证书申请，及配置](ssl)

[Mongodb 配置](mongodb)

[Docker Mongodb 配置](docker-mongodb)

[Solr 配置](solr)

[Maven deploy](maven)

[s3 上 docker run](docker-run-s3)

[s12 上 docker run](docker-run-s12)

[s13 上 docker run](docker-run-s13)

[s14 上 docker run](docker-run-s14)

[docker mongo 集群](docker-mongodb)

[ubuntu docker 服务器安装](ubuntu)


* 统计系统连接状态和数量

    ```bash
    netstat -n | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}'
    ```
    输出
    ```
    root@server9:~# netstat -n | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}'
    CLOSE_WAIT 198
    ESTABLISHED 532
    FIN_WAIT1 2
    FIN_WAIT2 9
    SYN_SENT 1
    TIME_WAIT 4105
    ```

* 使用tcpdump抓包

    ```bash
    tcpdump -i vmbr0 host 43.227.193.33 -c 10000 -w 43.227.193.33-2214.cap
    ```

* proxmox 4.x 更新时报错，修改软件源 `/etc/apt/sources.list.d/pve-enterprise.list`

    ```
    #deb https://enterprise.proxmox.com/debian jessie pve-enterprise

    # PVE pve-no-subscription repository provided by proxmox.com, NOT recommended for production use
    deb http://download.proxmox.com/debian jessie pve-no-subscription
    ```

* 删除旧的linux kernel，如果 `/boot` 已经单独分出来了，空间又 `100%` 了。这个时候没办法卸载了。也没办法更新。需要到 `/boot` 目录下先删除几个老的kernel 的老文件，然后再执行删除就可以了。

    ```
    aptitude purge linux-image-4.4.0-38-generic  linux-image-extra-4.4.0-38-generic linux-headers-4.4.0-38 linux-headers-4.4.0-38-generic
    ```

* 配置端口转发, 转发 `192.168.10.1:5122` 端口到 `192.168.10.51:22`

    ```
    iptables -t nat -A PREROUTING -p tcp --dport 5122 -j DNAT --to-destination 192.168.10.51:22
    iptables -t nat -A POSTROUTING -d 192.168.10.51 -p tcp --dport 22 -j SNAT --to-source 192.168.10.1
    ```
