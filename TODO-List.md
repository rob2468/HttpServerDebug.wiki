欢迎大家提交 PR，改善 HSD。

可能的改善点：

* 增加单元测试
* view debug, show clipped content，两种显示方式切换
* view debug 使用基类接口访问view的属性
* view debug 选中视图后自动scroll navigation items
* view debug 拖拽旋转支持吸附效果
* 视图调试，选中视图时，显示其父视图链
* 学习 Xcode "view hierarchy debug"，丰富视图调试能力
* view debug, preventevent 控制台有warning
* post请求支持多数据块(验证大的text/plain是否会切块)
* Content-Type类型判断（根据文件后缀有缺陷）
* 支持打印断点处的堆栈
* 减少对第三方库的依赖（如 FMDB）

完成

* 废弃对 SSZipArchive 的依赖
* view debug，支持导航侧边栏和属性侧边栏显示和隐藏
* file explorer，支持右击打开、下载