[如有關於路由伺服器的問題可至 [Issue #106](https://github.com/uku/Unblock-Youku/issues/106) 發表]

記得很久前有人就問過在路由器如何設置 Unblock Youku，後來更有一篇教程，通過 Squid 來達成 Unblock Youku 功能。

對於一般家居用的路由器來說，都是基於 MIPS LE（Boardcom）或 MIPS BE（Atheros）。Unblock Youku 伺服器使用之 Node.js 對 MIPS 支援性很差，很難用來運行轉發代理，而 Squid 倒是可以在家用路由器運行，不過一來 Squid 設定複雜我不會設，二來我正好在 [Issue #80](https://github.com/uku/Unblock-Youku/issues/80) 中為了 Android 也能解鎖, 用 Privoxy 運行轉發代理可以直接把設定搬過來用, 所以這個教程使用的軟件為 Privoxy。

要求：已安裝 OpenWrt 系統的路由器。

1. SSH 進去路由, 然後輸入指令安裝 Privoxy

   ```
   opkg update
   opkg install privoxy
   ```

2. 把 `basicsetting` 里的設定文件解壓，放到 `/etc/privoxy`

   https://www.dropbox.com/s/7ae1o14e0357id2/basicsetting.7z

   密码：`karlcheong`

3. 輸入指令啟動 Privoxy 

   ```
   /etc/init.d/privoxy start
   ```

   （可選）輸入指令，使路由啟動時自動運行 Privoxy 代理

   ```
   /etc/init.d/privoxy enable
   ```

4. 把要解鎖的裝置設定代理為路由區域網 IP:8123