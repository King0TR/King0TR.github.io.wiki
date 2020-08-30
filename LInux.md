备注：基于RHEL7
# Apache部署网站

一：下载安装
yum install httpd

二：启动并设置开机自启
systemctl start httpd
systemctl enable httpd

## ### 注：
### 配置文件：/etc/httpd/conf/httpd.conf
### ### 日志：/var/log/httpd/
