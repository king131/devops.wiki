安装时应该注意分区。可以把 `/` 和 `/data` 单独分出来，分出来之后记得在fstab里添加 `/data`分区的配置。安装时应该使用 `docker` 用户

1. 修改时区为 `Asia/Shanghai`。

    ```bash
    dpkg-reconfigure tzdata
    ```
2. 修改 `/etc/locale.gen` 文件添加中文locale的配置,去掉zh开头的注释就可以了。

    ```bash
    zh_CN GB2312
    zh_CN.GB18030 GB18030
    zh_CN.GBK GBK
    zh_CN.UTF-8 UTF-8
    zh_HK BIG5-HKSCS
    zh_HK.UTF-8 UTF-8
    zh_SG GB2312
    zh_SG.GBK GBK
    zh_SG.UTF-8 UTF-8
    zh_TW BIG5
    zh_TW.EUC-TW EUC-TW
    ```
    修改完成之后执行
    ```bash
    locale-gen
    ```
3. 修改limit限制,在 `/etc/security/limits.conf` 文件中添加配置。

    ```bash
    * hard nofile 60000
    * soft nofile 60000
    root hard nofile 60000
    root soft nofile 60000
    ```
4. 修改软件镜像

    ```bash
    deb http://mirrors.aliyun.com/ubuntu/ xenial main restricted
    deb http://mirrors.aliyun.com/ubuntu/ xenial-updates main restricted
    deb http://mirrors.aliyun.com/ubuntu/ xenial universe
    deb http://mirrors.aliyun.com/ubuntu/ xenial-updates universe
    deb http://mirrors.aliyun.com/ubuntu/ xenial multiverse
    deb http://mirrors.aliyun.com/ubuntu/ xenial-updates multiverse
    deb http://mirrors.aliyun.com/ubuntu/ xenial-backports main restricted universe multiverse
    deb http://security.ubuntu.com/ubuntu xenial-security main restricted
    deb http://security.ubuntu.com/ubuntu xenial-security universe
    deb http://security.ubuntu.com/ubuntu xenial-security multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ xenial main restricted
    deb-src http://mirrors.aliyun.com/ubuntu/ xenial-updates main restricted
    deb-src http://mirrors.aliyun.com/ubuntu/ xenial universe
    deb-src http://mirrors.aliyun.com/ubuntu/ xenial-updates universe
    deb-src http://mirrors.aliyun.com/ubuntu/ xenial multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ xenial-updates multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ xenial-backports main restricted universe multiverse
    deb-src http://security.ubuntu.com/ubuntu xenial-security main restricted
    deb-src http://security.ubuntu.com/ubuntu xenial-security universe
    # deb-src http://security.ubuntu.com/ubuntu xenial-security multiverse
    ## Uncomment the following two lines to add software from Canonical's
    ## 'partner' repository.
    ## This software is not part of Ubuntu, but is offered by Canonical and the
    ## respective vendors as a service to Ubuntu users.
    # deb http://archive.canonical.com/ubuntu xenial partner
    # deb-src http://archive.canonical.com/ubuntu xenial partner
    ```
    然后更新源，并安装`aptitude`
    ```
    apt-get update && apt-get install -y aptitude
    ```
5. 更新系统并重启服务器

    ```
    aptitude full-upgrade
    ```
    ```
    reboot
    ```
6. 安装必要的软件

    ```bash
    aptitude install htop iftop lftp iotop sysstat vim unzip unrar
    ```
7. 安装nginx http://nginx.org/en/linux_packages.html#distributions
    将 `devops-scripts/nginx/` 下的 `custom-error-pages.conf` 文件拷贝到  `/etc/nginx` 目录下
    ``` bash
    cp ./custom-error-pages.conf /etc/nginx
    ```
    将 `devops-scripts/nginx/_errors` 目录拷贝到  `/usr/share/nginx/html` 目录下
    ``` bash
    cp -R ./_errors /usr/share/nginx/html/
    ```
    这样当后端 tomcat 服务都停止后就会显示自定义的502错误页面。
8. 在 `/etc/profile.d/bash_history.sh` 文件中添加上下键搜索历史的功能

    ```bash
    if [ -t 1 ]
    then
        # standard output is a tty
        # do interactive initialization
        bind '"\x1b\x5b\x41":history-search-backward'
        bind '"\x1b\x5b\x42":history-search-forward'
    fi
    ```
9. 通过aliyun的镜像安装docker https://cr.console.aliyun.com/#/accelerator

    ```
    curl -sSL http://acs-public-mirror.oss-cn-hangzhou.aliyuncs.com/docker-engine/internet | sh -
    ```
10. 使用Docker加速器

    ```
    sudo mkdir -p /etc/docker
    sudo tee /etc/docker/daemon.json <<-'EOF'
    {
      "registry-mirrors": ["https://y78uwp7p.mirror.aliyuncs.com"]
    }
    EOF
    sudo systemctl daemon-reload
    sudo systemctl restart docker
    ```
11. 配置vim `/etc/vim/vimrc.local`

    ```
    set fencs=utf-8,usc-bom,euc-jp,gb18030,gbk,gb2312,cp936
    syntax on
    set paste
    set nu
    set tabstop=4
    set list
    set listchars=eol:¶,tab:»\ ,trail:~,nbsp:·
    ```
12. 启用docker的内存限制 https://docs.docker.com/engine/installation/linux/linux-postinstall/#your-kernel-does-not-support-cgroup-swap-limit-capabilities

    修改 `/etc/default/grub` 文件，添加或者修改配置 `GRUB_CMDLINE_LINUX`
    ```
    GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"
    ```
    然后执行 `update-grub` 命令。最后重启系统就可以了。

13. 修改默认的编辑器，设置为 `/usr/bin/vim.basic` 就可以了

    ```
    update-alternatives --config editor
    ```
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

TODO: 添加ftp的内容。
