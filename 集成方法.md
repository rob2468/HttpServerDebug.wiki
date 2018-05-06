启动 HSD 最简单的方法是使用默认控制面板 `HSDHttpServerControlPannelController`，你只要将控制面板视图显示出来便能控制 HSD 的行为（注意：控制面板视图控制器你自己负责它的生命周期管理，使用前不要被释放）。

下面是几种将 HSD 集成到你自己项目中的方式。

## 一、集成方式

### 1. 静态库方式

#### 打包

项目根目录下有 `archive.sh` 脚本，在根目录下执行 `bash archive.sh` 便能打包。

产出在根目录的 `output/` 目录下，包含4中类型的文件，将这些产出物拖入到你自己的项目中即可。注意，HSD 中使用了 Category，在 Build Settings -> Other Link Flags 增加 -ObjC，以保证所有的 Category 都被加载。

Documents/：接口文档（非必需）；

Headers/：头文件；

HttpServerDebug.bundle：资源文件（前端代码）；

libHttpServerDebug.a：静态库。

#### 定制

HSD 目前依赖了这些三方库，CocoaHttpServer、CocoaLumberjack、CocoaAsyncSocket、FMDB、ZipArchive，可能你自己的项目中已经存在，你可以在打包 HSD 的时候选择不再引入。在 `archive.sh` 中将不需要的依赖排除，再进行打包即可，如下所示。

```
# Dependencies configuration
FMDB_INCLUDE=0        # FMDB 不要打包
CocoaLumberjack_INCLUDE=1
CocoaAsyncSocket_INCLUDE=1
CocoaHttpServer_INCLUDE=1
ZipArchive_INCLUDE=1
```

### 2. 源代码方式

可以将代码、资源文件和第三方代码拖入你自己的项目中，以源代码方式集成 HSD。

项目根目录有3个文件夹：

Classes/：HSD 核心代码（必需）；

Resources/：资源文件（前端代码，必需）；

ThirdParties/：第三方代码（视你项目实际情况添加）。

当前，HSD 基于的 CocoaHTTPServer 对一些动态库有依赖，可能需要增加头文件搜索路径和链接选项。

Build Settings -> Header Search Paths 增加：${SDK_DIR}/usr/include/libxml2

Build Phases -> Link Binary With Libraries 增加： libxml2.tbd

### 3. CocoaPods方式（TODO）

## 二、特定配置下集成

你可能希望只在 Debug 配置下集成 HSD，下面以静态库集成方式为例。

HSD 不要拖入 Xcode 工程中，先放在你项目磁盘目录的合适位置，通过设置编译参数实现 Debug 配置下的集成。需要处理的文件包括头文件、静态库、资源文件。

#### 仅在 Debug 配置下查找 HSD 头文件

Build Settings -> Header Search Paths，展开下拉箭头，在 Debug 配置中添加 HSD 头文件。（Xcode 支持拖拽设置，你只需要从 Finder 中将 HSD 头文件目录拖入搜索列表，Xcode 会自动完成输入。）

#### 仅在 Debug 配置下查找和链接 HSD 静态库

Build Settings -> Library Search Paths，展开下拉箭头，在 Debug 配置中添加 libHttpServerDebug.a。（同样的，你可以通过拖拽完成设置。）

Build Settings -> Other Link Flags，展开下拉箭头，在 Debug 配置中添加语句 -lHttpServerDebug。（告诉编译器，需要链接 libHttpServerDebug.a 静态库。）

#### 仅在 Debug 配置下拷贝 HSD 资源文件

Build Phases -> Run Script（如果没有 Run Script，有加号按钮，点击选择 New Run Script Phase），在其中增加如下一段 shell 脚本。脚本的含义应该很容易理解，需要注意的是将要被拷贝的 HttpServerDebug.bundle 的路径，需要按实际情况填写。（如果实在不知道如何填写，可直接使用下面的原始脚本，文件找不到你的项目是跑不起来的，注意观察 Xcode 的报错日志，再相应修改。）

```
if [ "${CONFIGURATION}" == "Debug" ]; then
    cp -r "${PROJECT_DIR}/HttpServerDebug.bundle" "${BUILT_PRODUCTS_DIR}/${PRODUCT_NAME}.app"
fi
```
