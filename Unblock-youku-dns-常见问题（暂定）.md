## DNS服务器地址
**主力DNS**<br>
158.69.209.100<br>
**备用DNS**<br>
45.32.72.192<br>
45.63.69.42<br>

**已停用的DNS**<br>
<del>192.241.222.103</del><br>
<del>104.236.189.178</del><br>

## 面向人群
1. 不想使用PAC的人
2. 不想使用Root权限来Unblock的人
3. 想仅通过修改DNS来达到Unblock效果的人

## 使用方式
1. **手动**在系统设置中将DNS为Unblock youku的DNS服务器地址。
2. 使用能修改DNS的第三方应用程序来修改DNS。（如Andriod系统可下载「[DNS Changer](https://play.google.com/store/apps/details?id=com.burakgon.dnschanger)」）  
  
## 常见问题
### DNS设置校验
在遇到使用上的问题时，可先用浏览器打开<br>
http://ipservice.163.com/isFromMainland<br><br>
在DNS设置正常的情况下，会返回为true，如果显示false那多半是你的设置问题。

### DNS择优
**在DNS服务器均在线的时候**<br>
可以通过`ping <ip>`命令选出延迟最低的DNS<br>
如；`ping 158.69.209.100`<br>

### 在设置DNS后所有的网站都打不开
你可以按照以下步骤来检查<br>
1. 将DNS设置还原为自动获取<br>
2. 用浏览器查看[Unblock Youku 服务器状态](https://status.uku.im/>)<br>
3. 检查DNS服务器是否在线（向上的绿色箭头）<br>

## 问题反馈
### Github Issues
在遇到如「改dns后部分网站打不开」的情况可以到下面反馈<br>
<br>
[新的DNS服务器(DNS的问题请集中在这反馈)](https://github.com/uku/Unblock-Youku/issues/618)
<br>
### Unblock Youku 论坛
[https://bbs.uku.im](https://bbs.uku.im)

## 捐助
https://www.uku.im/