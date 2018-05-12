iOS APP 在脱离Xcode后，难以进行现场调试。已有一些 Native 的解决方案，如 [FLEX](https://github.com/Flipboard/FLEX)，受限于移动设备本身，影响调试效率。

通过一些第三方工具，如 [CocoaHTTPServer](https://github.com/robbiehanson/CocoaHTTPServer)、[GCDWebServer](https://github.com/swisspol/GCDWebServer)，iOS APP 可以运行服务器。受此启发，HSD（HttpServerDebug）基于 Http Server，思考高效的现场调试解决方案，提供了丰富的调试工具，如文件浏览、数据库、视图调试、发送信息、显示控制台输出等。​​​

HSD 非常轻量级，响应快速，不需要安装额外的软件，对原本的 APP 运行几乎没有影响。利用 HSD 你可以打破 iOS APP 黑盒调试的困境，通过 PC 或其它终端远程调试 APP，提升开发效率。

可参考 Wiki [集成方法](https://github.com/rob2468/HttpServerDebug/wiki/%E9%9B%86%E6%88%90%E6%96%B9%E6%B3%95)，了解集成方式。

