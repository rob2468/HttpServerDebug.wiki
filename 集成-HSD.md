启动 HSD 最简单的方法是使用默认控制面板 `HSDHttpServerControlPannelController`，你只要将控制面板视图显示出来便能控制 HSD 的行为（注意：控制面板视图控制器你自己负责它的生命周期管理，使用前不要被释放）。

下面是几种将 HSD 集成到你自己项目中的方式。

## 一、集成方式

### 1. 静态库方式

#### 打包

项目根目录下有 `archive.sh` 脚本，在根目录下执行 `bash archive.sh` 便能打包。

产出在根目录的 `output/` 目录下，包含4中类型的文件，将这些产出物拖入到你自己的项目中即可：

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

### 3. CocoaPods方式（TODO）

## 二、特定配置下集成

你可能希望只在 Debug 配置下集成 HSD，下面已静态库集成方式为例。