After v2.5.2, the Chrome extension supports customizing the backend server used for the redirection mode.

## Run your own backend server

You can deploy [urlproxy](https://github.com/zhuzhuor/urlproxy/tree/php) or other software to a host located in mainland China, such as [Sina App Engine](http://sae.sina.com.cn/), to set up your server.

[urlproxy](https://github.com/zhuzhuor/urlproxy/tree/php) has several versions for different languages/frameworks, such as [PHP](https://github.com/zhuzhuor/urlproxy/tree/php), [Tornado](https://github.com/zhuzhuor/urlproxy) and [Node.js](https://github.com/zhuzhuor/urlproxy/tree/node.js).

_Please make sure you also upload the `crossdomain.xml` file if you are to use the PHP version._ The Tornado and Node.js versions will handle it automatically.


## Change the configuration of your extension

Click the `Options` link in the [chrome://extensions](chrome://extensions) page.

> ![](http://i.imgur.com/ACEjE.png)


In the option page, you can change the URL of the backend server for the redirection mode.

> ![](http://i.imgur.com/wCe22.png)

You can also test your server before saving the new configuration, or reset the backend server to the default one.