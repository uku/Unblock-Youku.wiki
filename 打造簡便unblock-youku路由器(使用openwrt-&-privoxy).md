(如有關於路由伺服器的問題可至Issue #106 發表)

記得很久前有人就問過 在路由器如何設置Unblock Youku
後來更有一篇教程, 通過squid來達成Unblock Youku功能

對於一般家居用的路由器來說,都是基於MIPS LE(Boardcom)或MIPS BE(Atheros)
unblock youku伺服器使用之Node.js對MIPS支援性很差, 很難用來運行轉發代理
而 squid 倒是可以在家用路由器運行, 不過一來squid設定複雜我不會設, 二來
我正好在 #80 中為了給Android也能解鎖, 用privoxy 運行轉發代理
可以直接把設定搬過來用, 所以這個教程使用的軟件為privoxy

要求:
已安裝OpenWRT系統的路由器

1 SSH進去路由, 然後輸入指令安裝 privoxy
>     opkg update
>     opkg install privoxy

2 把basicsetting里的設定文件解壓, 放到 /etc/privoxy

https://www.dropbox.com/s/7ae1o14e0357id2/basicsetting.7z

password: karlcheong

3 輸入指令啟動 privoxy 
>     /etc/init.d/privoxy start

(可選:)輸入指令, 使路由啟動時自動運行 privoxy 代理
>     /etc/init.d/privoxy enable

4 把要解鎖的裝置設定代理為  路由區域網IP:8123