# 包大小
1\. AppStore 对包大小提供的优化支持
------------------------

当 App 构建完安装包之后上传到 AppStore Connect 后, AppStore Connect 会根据设备、系统来创建其变体（variant）以适配不同的设备，用户从 App Store 中下载到的安装包时候，只下载自己设备用到变体。

变体之间的差异取决于设备的处理器架构（arm64, armv7）、屏幕分辨率（2x, 3x）、iOS 系统版本。

当然这也导致很难用线下构建的安装包来量化最终对下载大小的影响。

2\. 如何查看不同设置的安装包大小
------------------

在开发者网站上，选择 **TestFlight -> 构建版本 ->构建版本元数据 ->压缩文件大小 -> App Store文件大小**

![如何查看 ipa包 在各个机型上的大小.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0e16be03f0f64235b7d909169f4442ff~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

3\. App Store OTA 下载大小限制
------------------------

苹果公司为了避免用户超出运营商套餐流量，限制了用户通过流量从 AppStore 下载 App 的最大大小， 简称 OTA 下载大小限制。

*   iOS 13 发布之后 iOS13 及以上用户可以使用流量下载超出 200MB 的 App， 询问用户「设置」选择下载策略，是否使用流量下载。


# IPA拆解
1\. ipa包
--------

将 ipa包，更改后缀为zip，可以解压出来，可以看到包的内容。

**注意：** 该大小包含所有支持设备的信息，并不是appstore上的包大小。【参考： AppStore 对包大小提供的优化支持 章节说明】

![ipa包内容.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/157a7f34262640e0bbad6136c9c4aa7d~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

2\. ipa包拆解分析
------------

![ipa（xx MB）.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/aa8b82329e5d4c5785abdda8d735e13c~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

3\. 结构
------
##

| .app结构                   | 作用                                           | 大小    |
| ------------------------ | -------------------------------------------- | ----- |
| Frameworks               | App 自身引入的动态库（三方库，Swift，Flutter）              | xx MB |
| Assets.car               | Asset Catalog编译产物（图片文件）                      | xx MB |
| 可执行文件                    | 主二进制（MachO 文件），代码文件                          | xx MB |
| PlugIns                  | 【无优化方法】App的扩展（本质是动态的可执行文件），比如：Widget、Push，分享 | 599KB |
| _CodeSignature           | 【无优化方法】ipa包签名文件                              | 308KB |
| embedded.mobileprovision | 【无优化方法】证书配置文件                                | 19KB  |
| Base.lproj               | 【无优化方法】本地化                                   | 36KB  |
| en.lproj                 | 【无优化方法】语言文件                                  | 2KB   |
| zh-Hans.lproj            | 【无优化方法】语言文件                                  | 2KB   |
| pluto.momd               | 【无优化方法】托管对象模型文件                              | 22KB  |
| 其他内置资源                   | 业务需要内置的资源，有一定的优化空间，但是需要改动业务。                 |       |

其他主要内置资源

| 资源类别         | 资源项                | 作用 | 大小     |
| ------------ | ------------------ | -- | ------ |
| zip          | xx                 | xx | 11.7MB |
| Bundle       | xx                 | xx | 599KB  |
|              | xx                 |    | 2KB    |
| json文件（47项）  | xx                 |    | 556KB  |
|              | xx                 |    | 343KB  |
|              | 低于20KB的不列举了        |    |        |
| XIB文件（60个）   |                    |    |        |
| plist文件（24个） | 单个都在3KB以内          |    |        |
| 字体包          | DIN Alternate Bold |    |        |
|              | xx                 |    |        |
| PNG图片        | Icon               |    |        |
|              | LaunchScreen       |    |        |

4\. Framework分析

整个Frameworks文件夹 共计 **xx MB**，其中

| 分类           | 大小        | 占比     |
| ------------ | --------- | ------ |
| Flutter相关    | xx MB     | 31.04% |
| 三方库          | xx MB     | 29%    |
| Swift系统支持文件  | xx MB     | 22.3%  |
| Swift组件库（代码） | xx MB     | 15.7%  |
| 其他           | xx MB     | 1.96%  |
| 共计           | **xx MB** |        |

![Frameworks（xx MB）.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2fb6bb93584448129169b20fdcde6eb7~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

5\. ipa包分析总结
------------

经过本轮分析，我们已经对自己的ipa包了如指掌：

*   整个ipa包有多少文件
*   每个文件的用途是什么
*   每个文件的大小是多少
*   每个文件占比是多少

经过分析发现，我的ipa包中， Frameworks，Assets，可执行文件偏大。

### Frameworks

*   混编Swift： 因为混编Swift导致导入的系统Swift支持库比较多，但是因为最低适配版本问题，该部分大小需要等到最低支持版本升到iOS12.2才可以释放。【iOS12.2之后，不再需要内置Swift的支持库】
*   混编Flutter：混编Flutter导致包体积增大是必须的。没有办法减少。【可以优化Flutter的打包配置，可以优化一点点】
*   三方库： 使用的三方库分析下来还是比较多的。可以针对三方库的重复性，三方库功能冗余进行优化。

### Assets

*   废弃图片删除
*   大图片治理
*   重复图片合并
*   合适图片云端管理。

### 可执行文件

*   废弃文件治理
*   废弃代码治理
*   编译优化

# 代码管理优化

关于代码管理，把握好以下几点就够了：
*   废弃类的检测和删除
*   废弃代码的检测和删除
*   废弃功能的确认和删除，需要和自己的产品经理确认。

对于废弃类和方法的删除，一定不要怕麻烦，最好采用双确认方法（删除需要两个人分别确认）。 由于代码之间存在引用的情况，所以整个代码优化流程，需要重复执行几次。

WHC\_Scan
------------
地址： [github.com/netyouli/WHC_Scan](https://link.juejin.cn?target=https%3A%2F%2Fgithub.com%2Fnetyouli%2FWHC_Scan "https://github.com/netyouli/WHC_Scan")

#### 1\. 简介

支持 Swift + OC

**应用**: Mac工具(扫描项目里没有使用的类)

**高效**: 支持自定义设置扫描线程数量(提高扫描分析效率)

**好处**: 删除项目没有使用的类增加项目结构清晰度利于后期升级维护并减小打包体积

**强大**: 支持iOS 和 Android项目(扫描准确率95%以上实测iOS项目)

![WHC_Scan.gif](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f6f5c2c97a854caaa1e095be8f183ed3~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

#### 3\. 使用

下载软件，运行项目，选择要扫描的项目目录，执行 开始扫描。

**扫描选项**
*   **快速扫描**: 主要针对高编码质量项目(命名规范,无垃圾注释....),扫描速度最快  
*   **常规扫描**: 主要针对一般编码质量项目(命名规范一般,少量垃圾注释....),扫描速度一般
*   **深度扫描**: 主要针对编码质量比较差的项目(命名不规范,大量垃圾注释....),扫描速度比较慢
*   **扫描速度**：快速扫描 > 常规扫描 > 深度扫描
*   **扫描准确性**：快速扫描 < 常规扫描 < 深度扫描    

**其他**：设置扫描线程的数量不宜过大一般5个线程左右足以(设置太大内存承受压力大)

#### 4\. 注意

*   需要比较久的时间。
*   这个工具不是100%靠谱，可根据这个列表，人工确认。
*   由于代码之间有耦合，删除完代码之后，再次执行。 多循环几次。
*   会找出来一些Xcode中搜索不到的类， 就有可能是存在文件目录中，但是没有被引用。
*   如果项目中有路由等，一定要谨慎删除。

### 其他工具如： AppCode、Fui、swift-scripts


# 资源管理优化

根据分析ipa包结果，可知道资源文件类型：

*   图片资源文件
*   json资源文件
*   zip资源文件
*   plist资源文件

对于资源文件的处理方式：

*   能删除的就删除
*   能压缩的就压缩
*   能替换的就替换
*   能复用的就复用

大部分app资源主要是图片，图片一般以三种形式存在于 安装包中：

*   在主项目中使用Images.xcassets管理的图片，会平铺压缩到 Assets.car 文件中。
*   在主项目中直接放工程路径中的图片，会存在于ipa的一级目录中。
*   还有一些存在于bundle中图片。

一. 清理废弃图片
---------

### 1\. LSUnusedResources

#### 1.1 简介

用于查找 Xcode 项目中未使用的图像和资源的 Mac App。

这个app的原理是，对某一文件目录下所有的源代码文件进行扫描，用正则表达式匹配出所有的@"xxx"字符串（会根据不同类型的源代码文件使用不同的匹配规则），形成“使用到的图片的集合”，然后扫描所有的图片文件名，查看哪些图片文件名不在“使用到的图片的集合”中，然后将这些图片文件呈现在结果中。

![LSUnusedResourcesExample.gif](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/228ba16d047c4971ae0799586c94a1ea~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

*   **Project Path**: 项目路径
*   **Exclude Folder**: 排除的文件夹， 如果有多个用 “｜” 隔开。例如： EmptyView|MainImage
*   **Resource Suffix**： 要查找的资源后缀，用“｜” 隔开。
*   **Ignore similar name**： 过滤掉类似命名的资源。例如：“tag\_1.png”，“tag\_2.png”
*   **Name （click to Copy）** ： 点击可以复制名称。
*   **Size（KB）** ：文件大小，点击可以排序。

#### 1.2 地址

地址： [github.com/tinymind/LS…](https://link.juejin.cn?target=https%3A%2F%2Fgithub.com%2Ftinymind%2FLSUnusedResources "https://github.com/tinymind/LSUnusedResources")

#### 1.3 使用

0.  点击 `Browse..` 选择工程文件目录。
1.  点按 `Search` 以开始搜索。
2.  等待几秒钟，结果将显示在表视图中。

#### 1.4 注意

*   查找完一定要人工确认无误之后再删除。
*   建议按批次处理，确认一部分，删一部分，提交一次。

### 2\. WHC\_ScanUnreferenceImageTool

#### 2.1 简介

用于查找 Xcode 项目中未使用的图像和资源的 Mac App

*   **高效** : Mac扫描项目图片工具(扫描项目里没有使用的资源图片)
*   **好处** : 删除没有使用的资源图片以减小打包体积
*   **强大** : 支持iOS 和 Android项目

![WHC_ScanUnreferenceImageTool.gif](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/cd7379aa37744caaa90c69a4920eb403~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

#### 2.2 地址

地址： [github.com/netyouli/WH…](https://link.juejin.cn?target=https%3A%2F%2Fgithub.com%2Fnetyouli%2FWHC_ScanUnreferenceImageTool "https://github.com/netyouli/WHC_ScanUnreferenceImageTool")

#### 2.3 使用

*   运行项目
*   通过 `打开目录` 按钮，打开项目目录（根目录即可）。
*   点击 `开始扫描` 按钮，等待一段时间即可出结果。

#### 2.4 注意

*   查找完一定要人工确认无误之后再删除。
*   注意拼接图片名的情况，防止误删。
*   最好采用 double check 的方式，双人验证。

二. 大图片的查找
---------

大图的处理，主要难在查找比较麻烦，通过以下4种途径，相信可以找到要处理的大图片范围了。

> 如何定义大图片？ 一般认为单张图片大于200KB，就算大图片了。 需要根据具体情况进行分析，例如： 如果这个图片是一个背景图（可以接受拉伸，适当模糊）这个临界点就可以小一点。

### 1\. 直接通过Images.xcassets查找大图片

直接 `show in finder`打开 **Images.scassets** 文件，将文件夹展开到最后一层（后缀为 .imageset）。将大的图片集文件名记录下来。

![查找大图片.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/b537a07bd58a485f89c0dd40a90d63bd~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

### 2\. 通过分析car文件查找大图片

我们将ipa包解压之后获得的 **Assets.car** 文件，是没办法针对图片大小排序的。 可以通过工具 **AssetCatalogTinkerer** 达到根据文件大小排序的目的。

1.  下载并安装 AssetCatalogTinkerer

地址： [github.com/insidegui/A…](https://link.juejin.cn?target=https%3A%2F%2Fgithub.com%2Finsidegui%2FAssetCatalogTinkerer "https://github.com/insidegui/AssetCatalogTinkerer")

2.  打开项目，此时不会有程序框出来， **菜单栏中 -> File -> Open -> 选择 .car文件**

![Asset Catalog Tinkerer open.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/900817fec55b49ae99a788d7a6526992~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

3.  选择导出文件， **菜单栏 -> File -> Export All Images -> 导出到指定的文件夹内**

![Asset Catalog Tinkerer export.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/db595fcbddad471f95c2e9970882ad4f~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

对导出的图片排序分析（使用Finder提供的根据大小排序功能）（导出来的图片会自动包含\_Normal, 搜索的时候自行去掉）

![Asset Catalog Tinkerer sort.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/71d04e723a66431fa2cfdbcc6a6b1568~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

*   如何将导出的图片对应到 项目中的**Assets.car** 文件 中？

拿到图片的名称，在工程目录下，搜索图片，可以看到图片的路径，就可以知道 图片对应的 **.imageset** 的名称。

### 3\. 查看ipa的一级目录中的图片

在ipa的一级目录中，筛选出大图片。

### 4\. 查看存在bundle中的图片。

查看bundle的包内容，通过查看car文件，筛选出大图片。

三. 对大图片进行的处理
------------

### 压缩处理

我们的图片类型一般是 **png** 和 **jpg** 格式的。一般jpg图片是以文件的形式存在于工程目录中的，png图片一般是存在在imageset中的。

作者对找出来的大图片进行**无损压缩**，可以使用的压缩工具： [tinypng](https://link.juejin.cn?target=https%3A%2F%2Ftinypng.com%2F "https://tinypng.com/")

图片压缩之后的图片变小了很多，开心的打包验证之后发现 **.car文件** 没有明显的变化。仔细对比里面的图片大小之后，发现图片大小又回到压缩之前了。

通过实验发现，不同的情况，压缩效果不一样：

| 情况                 | 效果                      |
| ------------------ | ----------------------- |
| 存在于imageset中的png图片 | 压缩无效，甚至有可能是负优化          |
| 存在于工程目录中的png图片     | 没有验证（不应该有存在于工程目录的png图片） |
| 存在于工程目录中的jpg图片     | 压缩有效                    |

### PNG图片压缩无效的原因

查了一些资料发现一些端倪：

> Xcode 的 Build Setting 设置里面有一个 Compress PNG Files 的选项, 如果选择了 YES, 那么 Xcode 在编译阶段将会对所有 png 图片进行压缩。
> 
> 如果对放入 Images.xcassets 中的png进行无损压缩。实践后发现，虽然放入 Asset Catalog 的图片大小有了明显减小，但是构建的产物的大小却几乎没有变化。原因是Xcode 中，构建 Asset Catalog 的工具 actool 会首先对 Asset Catalog 中的 png 图片进行解码，得到 Bitmap 数据，然后再运用 actool 的编码压缩算法进行编码压缩处理。无损压缩通过变换图片的编码压缩算法减少大小，但是不会改变 Bitmap 数据。对于 actool 来说，它接收的输入没有改变，所以无损压缩无法优化 Assets.car 的大小。甚至会有反向增大的情况。

苹果自带了对PNG图片的压缩方式，所以如果图片格式是PNG的话，将图片Images.xcassets 中管理，可以享受到苹果的压缩优化。

使用 70% 的有损压缩是一个不错的方式，既能保证图片清晰度的同时获得更小的大小。如果对于有半透明效果的图片，采用 70% 的有损压缩会导致半透明的地方出现噪点，所以压缩过后的图片最好找设计师同学再确认一次。

推荐使用 [ImageOptim](https://link.juejin.cn?target=https%3A%2F%2Fgithub.com%2FImageOptim%2FImageOptim "https://github.com/ImageOptim/ImageOptim") 进行 有损压缩。

![image.png](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/2856974bd7c04c32a56c96c4496293bb~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

### 大图片的其他处理方式

#### 1\. 转换格式

对于较大的PNG图片（**Compress PNG Files** 导致压缩无效），可以转为JPG格式图片，存放在工程路径中（不存放在 Images.scassets中），JPG图片本身比PNG图片小很多，差不多要小90%。

#### 2\. 考虑使用WebP格式图片

建议实践中比如页面背景图，或者其他 png 格式超过 100KB 大小的图片都使用 WebP 的方式引入。相较于 PNG 格式，WebP 具有更加优秀的图像数据压缩算法，能带来更小的图片体积，而且拥有肉眼识别无差异的图像质量。 或像素要求不高的图片

#### 3\. 云端下载策略

在若干时机尝试下载zip图片包，对zip包进行版本判断，若云端有更新版本，则根据屏幕是3x还是2x，下载对应的zip包，解压存入沙盒中；

在读取图片时，首先从bundle中读取，若失败，则从沙盒中读取，若依然失败，则将该图片当作一个网络图片进行请求，确保图片能被展示。

四. 相同类型图片的处理
------------

### 1\. Tink Color

适合多个图标的形状是完全一致的，只是颜色有差异（只有一种颜色）的图片类型。

tint color是苹果在iOS7推出的功能，我们可以读取一个图标，然后给它赋予一个color值，在手机屏幕上它就能显示出相应的效果。tint color适用于对单色图标进行着色，相比于其他精简图标的解决方案，tint color方便、可靠、拥有原生支持。

五. 图片管理方式
---------

### 1\. 主工程中

尽量将PNG图片资源放入 Images.xcassets 中，包括 pod 库的图片。 Images.xcassets 中的图片加载后会有缓存，提升加载速度，并且在最终打包时会自动进行压缩（Compress PNG Files），再根据最终运行设备进行 2x 和 3x 分发。可以直接享受苹果对PNG的压缩服务。

建议使用频率高且小的图片放到 Asset.car 中，Asset.car 能保证其加载和渲染的速度最优。而大的图片比如背景图之类的，长宽尺寸就有上千个像素，而这种放到 Asset.car 中会大大的增加安装包的大小。

### 2\. 组件库中

由于项目采用组件化开发，较多组件的资源图片是放到目录里面，通过bundle的形式导入工程中的，没有使用**Images.xcassets** 管理，针对这一块图片的压缩还是有价值的。

对于内部 Pod 库中的资源文件，我们可以在 Pod 库里面的 Resources 目录下新建 Asset Catalog 文件，命名为 Images.xcassets，移入所有图片文件，接着手动修改该 组件库 的 `podspec` 文件指定使用该 Images.xcassets。
```
s.ios.resource_bundle = { 'BTUIBundle' => '路径' }
```

Pod 资源文件的引用方式分为 `resource_bundles` 和 `resources`，这里我们使用的是 `resource_bundles`，会为为指定的资源打一个 `.bundle`，`.bundle`包含一个 `Assets.car`，获取图片的时候要严格指定 `bundle` 的位置，能很好的隔离各个库资源包。


# 编译优化

一. 指令集优化
--------

### 1\. ARM处理器指令集

### 1. ARM处理器指令集

ARM架构过去称作进阶精简指令集机器（Advanced RISC Machine，更早称作：Acorn RISC Machine），是一个32位精简指令集（RISC）处理器架构，ARM处理器非常适用于移动通讯领域，符合其主要设计目标：体积小、低功耗、低成本、高性能。ARM指令集是指计算机ARM操作指令系统。

| 指令集    | 对应机型                                                                                                                                                                                                |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| i386   | 模拟器32位处理器                                                                                                                                                                                           |
| x86_64 | 模拟器64位处理器                                                                                                                                                                                           |
| armv6  | iPhone, iPhone 3G, iPod 1G/2G                                                                                                                                                                       |
| armv7  | iPhone 3GS, iPhone 4, iPhone 4S, iPod 3G/4G/5G, iPad, iPad 2, iPad 3, iPad Mini                                                                                                                     |
| armv7s | iPhone 5, iPhone 5c, iPad 4                                                                                                                                                                         |
| arm64  | iPhone X，iPhone 8(Plus)，iPhone 7(Plus)，iPhone 6(Plus)，iPhone 6s(Plus), iPhone 5s, iPad Air(2), Retina iPad Mini(2,3)                                                                                |
| arm64e | XS/XS Max/XR/ iPhone 11, iPhone 11 pro,iPhone 11 Pro Max,iPhone SE (2nd generation),iPhone 12 mini,iPhone 12,iPhone 12 Pro,iPhone 12 Pro Max,Phone 13 mini,Phone 13,iPhone 13 Pro,iPhone 13 Pro Max |

##### 关于Architectures
指定工程支持的指令集的集合，如果设置多个architecture，则生成的二进制数据包会包含多个指令集代码，体积会变大。

> Xcode 14的 Release Notes中提到： Building iOS projects with deployment targets for the armv7, armv7s, and i386 architectures is no longer supported. (92831716)。
> 
> 不再支持构建 armv7、armv7s 以及 i386 架构的 iOS 项目。
> 
> [Xcode 14 更新说明文档](https://link.juejin.cn?target=https%3A%2F%2Fdeveloper.apple.com%2Fdocumentation%2Fxcode-release-notes%2Fxcode-14-release-notes "https://developer.apple.com/documentation/xcode-release-notes/xcode-14-release-notes")

### 2\. Excluded Architectures

**Build Settings -> Architectures -> Excluded Architectures**

结合自身项目支持情况，项目中不需要支持armv7s和armv7。

![Excluded Architectures.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/8e46d5157c5544adae0c9f87b5057002~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译项在 **Release** 下面增加配置项目

*   `Any iOS SDK` 设置为`armv7` / &`armv7s`
*   `` `Any iOS Simulator SDK``，设置为`arm64`；

这个选项的意思是`Release`模式下针对真机`armv7` 和 `armv7s`指令集排除，针对模拟器把`arm64`排除（模拟器不支持arm架构）。

二. Build Active Architecture Only配置
-----------------------------------

**Build Settings -> Architectures -> Build Active Architecture Only**

该编译项用于设置是否只编译当前使用的设备（连线设备）对应的arm指令集

![App Clang  Optimization Level.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/35e45af3fa9e4311a893dc4e267379e3~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为 `Yes`；
*   Release 模式设置为 `No`；

三. Optimization Level
---------------------

优主要用来在 **二进制大小** 和 **运行时性能** 做取舍。

### 1\. OC 编译最佳优化

**Xcode -> Build Setting -> Apple Clang - Code Generation -> Optimization Level**

Xcode 是使用 Clang 来编译 Objective-C 语言，我们的 IDE-Xcode 提供给我们 6 个等级的编译选项（[官方说明](https://link.juejin.cn?target=https%3A%2F%2Fhelp.apple.com%2Fxcode%2Fmac%2F11.4%2F%23%2Fitcaec37c2a6 "https://help.apple.com/xcode/mac/11.4/#/itcaec37c2a6")），用来设置生成的代码在速度和二进制大小方面的优化程度。

![Optimization Level OC.png]()

| 优化选项                                       | 说明                                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| None[-O0]                                  | 【默认在 Debug 模式下开启】使用此设置，编译器的目标是减少编译的成本，并使调试产生预期的结果，不会优化代码，提供更快的编译速度和更多的调试信息，                                              |
| Fast[-O,O1]                                | 【会优化代码性能并且最小限度影响编译时间，会占用更多的内存】对于大型函数，优化编译需要更多的时间和更多的内存。-O， -O1通过此设置，编译器试图减少代码大小和执行时间，而不执行任何需要大量编译时间的优化。                  |
| Faster[-O2]                                | 【开启不依赖空间/时间折衷所有优化选项，会增加编译时间并且提高代码执行效率】编译器执行几乎所有不涉及空间速度权衡的支持优化。在此设置下，编译器不执行循环展开、函数内联或寄存器重命名。与Fast设置相比，该设置增加了编译时间和生成代码的性能。 |
| Fastest[-O3]                               | 【不推荐使用此模式】编译器会开启所有的优化选项来提升代码执行效率。此模式编译器会执行函数内联使得生成的可执行文件会变得更大。                                                           |
| Fastest Smallest[-Os]                      | 【性能和大小平衡较好，默认在 Release 模式下开启】编译器会开启除了会明显增加包大小以外的所有优化选项。默认-Os是性能和大小平衡比较好的                                                 |
| Smallest，Aggressive Size Optimization[-Oz] | 【最小的、激进的大小优化】Oz是Xcode 11之后才出现的编译优化选项，核心原理是对重复的连续机器指令外联成函数进行复用，因此开启Oz，能减少二进制的大小，但同时会带来执行效率但额外消耗。                          |
| Fastest, Aggressive Optimization[-Ofast]   | 【不推荐使用此模式】启动 -O3 中的所有优化，可能会开启一些违反语言标准的一些优化选项。                                                                            |

> [空间/时间折衷](https://link.juejin.cn?target=https%3A%2F%2Flink.zhihu.com%2F%3Ftarget%3Dhttps%253A%2F%2Fsimple.wikipedia.org%2Fwiki%2FSpace-time_tradeoff "https://link.zhihu.com/?target=https%3A//simple.wikipedia.org/wiki/Space-time_tradeoff")
> 
> 在计算机科学中，**时空**或**时内存权衡**是通过使用更多的存储空间（或内存）或通过花费很长时间在极小的空间中解决问题或计算的一种方式。大多数计算机有大量的空间，但不是无限的空间。此外，大多数人愿意等待一段时间进行大计算，但不是永远。因此，如果您的问题需要很长时间，但内存不多，时空权衡将允许您使用更多内存并更快地解决问题。或者，如果它可以很快解决，但需要比你更多的内存，你可以试着花更多的时间在有限的内存中解决问题。

在不同的选项对应的编译速度和二进制文件大小变化趋势

![Optimization Level不同选项对比.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3a3fc789d1c544c2b82da30c074c1371~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

`Optimization Level`默认是`-Os`，`-Oz`是`Xcode 11`新增的编译优化选项，该设置通过将重复的代码模式隔离到编译器生成的函数中来实现额外的尺寸节省。

##### 该编译选项设置为

*   Debug 模式设置为`[-O0]`；
*   Release 模式设置为 `[-Oz]` 或者`[-Os]`； （根据实际情况 选择更偏性能还是包大小）

### 2\. Swift 编译最佳优化

**Xcode -> Build Setting -> Swift Compiler - Code Generation -> Optimization Level**

Swift 语言的编译器是 swiftlang，同时也是基于 LLVM 后端的。Xcode 9.3 版本之后 Swift 编译器会提供新的选项来帮助减少 Swift 可执行文件的大小. 我们的 IDE-Xcode 提供给我们 3 个等级的编译选项

![Optimization Level Swift.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ab3f7c50aeb6480487ae8a180b63cdef~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

优化选项                      | 说明                                                                                        |
| ------------------------- | ----------------------------------------------------------------------------------------- |
| No optimization[-Onone]   | 不进行优化，能保证较快的编译速度                                                                          |
| Optimize for Speed[-O]    | 编译器将会对代码的执行效率进行优化，一定程度上会增加包大小                                                             |
| Optimize for Size[-Osize] | 编译器会尽可能减少包的大小并且最小限度影响代码的执行效率。根据项目不同，大致可以优化掉 5% - 30% 的代码空间占用。 相比 `-0` 来说，会损失大概 5% 的运行时性能。 |

`-Osize` 根据项目不同，大致可以优化掉 5% - 30% 的代码空间占用。 相比 `-0` 来说，会损失大概 5% 的运行时性能。 如果你的项目对运行速度不是特别敏感，并且可以接受轻微的性能损失，那么 `-Osize` 就值得一用。

##### 该编译选项设置为

*   Debug 模式设置为`[-Onone]`；
*   Release 模式设置为 `[-Osize]`；

四. 编译模式 Compilation Mode
------------------------

**Xcode -> Build Setting -> Swift Compiler - Code Generation -> Compilation Mode**

编译模式设置，9.3版本之后可以独立设置了。

![Single File 和 Whole Module.png](https://p1-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/c44ddf07ef094f40b6c00e727c82143a~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### Incremental（增量）仅编译已修改的文件.

优点：

*   在进行增量编译时，编译器不必重新编译整个项目，而只能重新编译已更改的文件或依赖已更改的文件
*   编译器每个文件运行一个实例，因此在具有多个内核的计算机上，它可以编译得更快

缺点：

*   如果正在优化的内容跨越多个文件，则不会执行一些优化
*   编译器确实必须从其他文件中获取一些信息，因此它可能会重复此工作超过必要的次数（如果6个文件引用另一个文件，则在只需要1个文件时，该文件可能会对它执行6次一些工作）

##### Whole Module（全量） 不考虑修改而构建项目中所有文件。

优点：

*   这将执行快速编译器可以执行的最大优化
*   与单文件优化相比，执行更少的冗余工作

缺点：

*   这只会使用一个CPU内核来运行代码上所有快速的优化。这意味着多核计算机将无法充分利用编译您的代码
*   在增量编译中，您的整个模块仍然需要每次都重新编译

##### 该编译选项设置为

*   Debug 模式设置为`Incremental`；
*   Release 模式设置为`Whole Module`；

Xcode 10+的默认设置。

五. Link-Time Optimization
-------------------------

**Xcode -> Build Settings -> Apple Clang - Code Generation - Link-Time Optimization**

LTO(Link-Time Optimization) 就是对整个程序代码进行的一种优化，是 LLVM 里在链接时进行跨模块间的优化。

![Link-Time Optimization.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/52b8bc26f96e438293ba19356e8fd3f9~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

支持的链接选项

*   monolithic（adj. 整体的；）
    
    大型 LTO：这种模式对二进制进行大型的链接时优化，合并所有的可执行代码到一个单元，并且执行更加激进的编译器优化。大型 LTO 的实现是把所有的输入合并到一个模块，并没有考虑时间和内存的问题，而且还阻碍了增量编译的执行。
    
*   incremental（adj. 增加的，递增的；）
    
    这个模式可以对二进制执行部分的链接时优化，在编译单元之间进行内联，并行地在每个单元里执行更激进的编译器优化。这个可以允许更快的增量编译，以及使用更少的内存。
    
*   No 不做优化
    

> 苹果在WWDC2016对LTO的介绍如下：
> 
> What is Link-Time Optimization (LTO)?
> 
> Maximize runtime performance by optimizing at link-time Inline functions across source files Remove dead code Enable powerful whole program optimizations
> 
> **将一些函数內联化**
> 
> **去除了一些无用代码**
> 
> **对程序有全局的优化作用**
> 
> 苹果官方称他们已经在他们的应用软件中大量使用LTO，并且相比常规release模式在运行速度上提升了10%，此外它还会使用PGO(按配置优化来优化代码，并且还能减小代码体积
> 
> Apple uses LTO extensively internally Typically 10% faster than executables from regular Release builds Multiplies with Profile Guided Optimization (PGO) Reduces code size when optimizing for size
> 
> 这里也带来了很明显的缺点，特别是在有debug info的时候，代码编译耗时和更大的内存占用且二次编译的时候得全部重新编译。
> 
> LTO trades compile time for runtime performance Large memory requirements Optimizations are not done in parallel Incremental builds repeat all the work
> 
> LTO用编译时间来换取运行时性能 优化不是并行进行的 增量构建重复所有的工作

总结来说： 开启LTO主要是对链接过程的一个优化，并且有link cache，使二次编译的速度更快，另一方面它还很有可能减小code size。

##### 该编译选项设置为

*   Debug 模式设置为`No`；
*   Release 模式设置为`incremental`；

六. Asset Catalog Compiler 之 Optimization
----------------------------------------

**Build Settings -> Asset Catalog Compiler - Options -> Optimization**

这个选项可以改变actool在构建Assets.car时选取的编码压缩算法，减少包大小。

改变actool（使用内置在Xcode中的compile asset catalog工具）在构建Assets.car时会按照一定策略选取编码算法，对其中的 png 图片重新编码， 从而减少包大小。Assets.xcassets 压缩格式对最终ipa包下assets.car文件大小的影响较大。

![Asset Catalog Compiler 之 Optimization.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/11f63f9d67ae4f78ba12efe83aa400c0~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

可以把对应的信息生成json文件，对比差异
```
1、打一个ipa包，改为zip格式解压，进入Payload文件夹。打开终端执行
 cd /Users/Desktop/pluto/Payload/pluto.app
 ​
 2、用find命令定位到Assets.car文件
 find . -name 'Assets.car'
 ​
 3、使用 assetutil 命令导出图片的信息存储到Assets.json文件中
 sudo xcrun --sdk iphoneos assetutil --info ./Assets.car > /tmp/Assets.json
 ​
 4、打开生成的Assets.json文件
 open /tmp/Assets.json
```

以项目中这个头像为例

![AccountPhotoIcon.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0630de821d20490e948ad765b2266411~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

可以看到压缩算法为： **"Compression" : "lzfse"** （苹果开源的一种压缩算法，还有其他的算法）。压缩的算法不同，占用空间的大小也不同。

```
{
    "AssetType" : "Image",
    "BitsPerComponent" : 8,
    "ColorModel" : "RGB",
    "Colorspace" : "srgb",
    "Compression" : "lzfse",
    "Encoding" : "ARGB",
    "Idiom" : "universal",
    "Name" : "AccountPhotoIcon",
    "NameIdentifier" : 46082,
    "Opaque" : false,
    "PixelHeight" : 96,
    "PixelWidth" : 96,
    "RenditionName" : "AccountPhotoIcon@2x.png",
    "Scale" : 2,
    "SHA1Digest" : "436897BD6B134BBAE8C0ADE4D57C13AC8266307AC9767672E7B50B35274A86F0",
    "SizeOnDisk" : 334,
    "State" : "Normal",
    "Template Mode" : "automatic",
    "Value" : "Off"
  }
```

##### 该编译选项设置为

*   Debug 模式设置为`space`；
*   Release 模式设置为`space`；

七. Make Strings Read-Only
-------------------------

**Xcode -> Build Settings -> Apple Clang - Code Generation - Make Strings Read-Only**

复用字符串字面量，顾名思义就是减少生成不必要的量。

![ Make Strings Read-Only.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/942faf00d6604ea4810abead26fa9eb9~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为`Yes`；
*   Release 模式设置为`Yes`；

八. Dead Code Stripping
----------------------

**Xcode -> Build Settings -> Linking -> Make Strings Read-Only**

C/C++/Swift 等静态语言编译器会在 link 的时候移除未使用的代码，但是对于 Objective-C 等动态语言是无效的。因为 Objective-C 是建立在运行时上面的，底层暴露给编译器的都是 Runtime 源码编译结果，所有的部分都会被判别为有效代码。

![Dead Code Stripping.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/9d3f7e84cab64a07a18ca35e539932dd~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为`Yes`；
*   Release 模式设置为`Yes`；
*   Xcode 默认会开启此选项

九. 优化调试符号
---------

可执行文件中的符号是指程序中的所有的变量、类、函数、枚举、变量和地址映射关系，以及一些在调试的时候使用到的用于定位代码在源码中的位置的调试符号，符号和断点定位以及堆栈符号化有很重要的关系。

### 1\. iOS 的调试符号

iOS 的调试符号是 DWARF 格式的，相关概念如下：

*   [Mach-O](https://link.juejin.cn?target=https%3A%2F%2Flink.zhihu.com%2F%3Ftarget%3Dhttps%253A%2F%2Fen.wikipedia.org%2Fwiki%2FMach-O "https://link.zhihu.com/?target=https%3A//en.wikipedia.org/wiki/Mach-O"): 可执行文件，源文件编译链接的结果。包含映射调试信息(对象文件)具体存储位置的 Debug Map。
*   [DWARF](https://link.juejin.cn?target=https%3A%2F%2Flink.zhihu.com%2F%3Ftarget%3Dhttps%253A%2F%2Fen.wikipedia.org%2Fwiki%2FDWARF "https://link.zhihu.com/?target=https%3A//en.wikipedia.org/wiki/DWARF")：一种通用的调试文件格式，支持源码级别的调试，调试信息存在于对象文件中，一般都比较大。Xcode 调试模式下一般都是使用 DWARF 来进行符号化的。
*   dSYM：独立的符号表文件，主要用来做发布产品的崩溃符号化。dSYM 是一个压缩包，里面包含了 DWARF 文件。

![Math-O 和 DWARF 和 dsUM.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/91cd329eba8e406e9c4128c1e6e3541e~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

使用 Xcode 编译打包的时候会先通过可执行文件的 Debug Map 获取到所有对象文件的位置，然后使用 dsymutil将对象文件中的 DWARF 提取出来生成 dSYM 文件。

### 2\. Strip Style

**Xcode -> Build Settings -> Deployment -> Strip Style**

表示的是我们需要去除的符号的类型选项

![Strip Style.png](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/0411e5a28b8e43c9b8cf0e3fc6804524~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

*   All Symbols: 去除所有符号，一般是在主工程中开启。
*   Non-Global Symbols: 去除一些非全局的 Symbol（保留全局符号，Debug Symbols 同样会被去除），链接时会被重定向的那些符号不会被去除，此选项是静态库/动态库的建议选项。
*   Debug Symbols: 去除调试符号，去除之后将无法断点调试。

选择不同的`Strip Style`时，app构建末尾的Strip操作会被带上对应的参数。如果选择`debugging symbols`的话，函数调用栈中，类名和方法名还是可以看到的。

##### 该编译选项设置为

*   Debug 模式设置为`All Symbols`；
*   Release 模式设置为`All Symbols`；

### 3\. Deployment Postprocessing （这个设置为Yes 有会报错： error build: Command PhaseScriptExecution failed with a nonzero exit code）

**Xcode -> Build Settings -> Deployment -> Deployment Postprocessing**

Deployment Postprocessing是Strip配置的总开关，只有这个设置为YES之后，下面的Strip Linked Product、Strip Debug Symbols During Copy的设置才会生效。

> PS：Deployment Postprocessing这个配置项如果使用xcode打包，xcode会默认把这个变量置为YES， 如果使用脚本打包，记得设置。

##### 该编译选项设置为

*   Debug 模式设置为`No`；
*   Release 模式设置为`Yes`；

### 4\. Strip Linked Product

**Xcode -> Build Settings -> Deployment -> Strip Linked Product**

并不是所有的符号都是必须的，比如 Debug Map，所以 Xcode 提供给我们 Strip Linked Product 来去除不需要的符号信息(Strip Style 中选择的选项相应的符号)，去除了符号信息之后我们就只能使用 dSYM 来进行符号化了，所以需要将 **Debug Information Format** 修改为 **DWARF with dSYM file**。

![Debug Information Format.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/4f0b735eaeb84794902610facb6a87f7~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 4.1 疑惑没有 DWARF 调试信息之后 Xcode 是靠什么来生成 dSYM 的？

答案其实还是 DWARF，因为 Xcode 编译实际的操作步骤是：

**生成带有 DWARF 调试信息的可执行文件** -> **提取可执行文件中的调试信息打包成 dSYM** -> **去除符号化信息**。

去除符号是单独的步骤，使用的是 strip 命令。

##### 4.2 去除符号化信息之后我们只能使用 dSYM 来进行符号化，那我们使用 Xcode 来进行调试的时候会不会太麻烦了？

其实我们完全不用担心这个问题：**Strip Linked Product** 选项在 **Deployment Postprocessing** 设置为 Yes 的时候才生效，而在 Archive 的时候 Xcode 总是会把 **Deployment Postprocessing** 设置为 YES 。

所以我们可以打开 **Strip Linked Product** 并且把 **Deployment Postprocessing** 设置为 NO，而不用担心调试的时候会影响断点和符号化，同时打包的时候又会自动去除符号信息。

![Strip Linked Product.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/cd0cd1740ace4f3f8e9e81b663766aa8~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为`No`；
*   Release 模式设置为`Yes`；
*   这个选项是默认打开的;

### 5\. Strip Debug Symbols During Copy

**Xcode -> Build Settings -> Deployment -> Strip Debug Symbols During Copy**

与 **Strip Linked Product** 类似，同样也是使用的 strip 命令，将那些拷贝进项目包的三方库、资源或者 Extension 的 Debug Symbol 去除掉。只需要在 Release 模式下开启，否则会影响三方库进行断点调试和符号化。

![Strip Debug Symbols During Copy.png](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3208c305391249f1b9f114aa4ebf4f0d~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为`No`；
*   Release 模式设置为`Yes`；

### 6\. Strip Swift Symbols

**Xcode -> Build Settings -> Deployment -> Strip Swift Symbols**

能帮助我们移除相应 Target 中的所有的 Swift 符号.

![Strip Swift Symbols.png](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3074980bac50491c9abe8a57ced7a573~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为`Yes`；
*   Release 模式设置为`Yes`；
*   该项是默认打开的;

十. Symbols Hidden by Default
----------------------------

**Xcode -> Build Setting -> Apple Clang - Code Generation -> Symbols Hidden by Default**

用于设置符号默认可见性，XCode会把所有符号都定义为**private extern**，移除符号信息，包大小会略有减少。动态库设置为NO，否则会有链接错误。

![Symbols Hidden by Default.png](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/a0adf1f1df01404a849e03f7eb031262~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为`No`；
*   Release 模式设置为`Yes`；
*   Framework工程 静态库/动态库，设置为NO，否则会有链接错误。

十一. Debug Information Level
---------------------------

**Xcode -> Build Setting -> Apple Clang - Code Generation -> Debug Information Level**

切换启用调试符号时发出的调试信息的数量。这可能会影响生成的调试信息的大小，这在大型项目的某些情况下可能很重要(例如使用LTO时)。

*   Compiler default
    
*   Line tables only
    
    这种类型的调试信息允许获得带有函数名、文件名和行号的函数调用栈，但是不包含其他数据（比如局部变量和函数参数）。所以当`Debug Information Level`设置为`Line tables only`的时候，断点依然会中断，但是无法在调试器中查看局部变量的值.
    

![Debug Information Level.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/53803c46ec354f358b2c5481274bfb40~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

##### 该编译选项设置为

*   Debug 模式设置为`Compiler default`；
*   Release 模式设置为`Compiler default`；
*   这个选项默认就是 `Compiler default`;

十二. Generate Debug Symbols （不建议）
--------------------------------

**Xcode -> Build Setting -> Apple Clang - Code Generation -> Generate Debug Symbols**

![Generate Debug Symbols.png](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/618285b43e2344c6bfa61984c43306fc~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

生成调试符号选项，当这个选项

*   设置为YES时
    
    每个源文件在编译成.o文件时，编译参数多了-g和-gmodule，意思是generate complete debug info，所以产生的.o文件会大，从而最终生成的可执行文件也就会变大。
    
*   设置为NO时
    
    在Xcode中不能断点调试。且最后不能生成DSYM文件，即使设置 **Debug Information Format**设置了，也不能生成。
    
    因为首先要有调试信息然后才能生成DSYM文件，而设置为NO，意味着不产生调试信息，所以也就没办法生成DSYM文件。
    

##### 该编译选项设置为

*   不建议改动，保持设置为 `yes`

十三. Compress PNG Files
----------------------

**Xcode -> Build Setting -> Compress PNG Files - Packaging -> Compress PNG Files**

![Compress PNG Files & Remove Text Metadata From PNG Fils.png](https://p9-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f8bffa7b81ab4115bc7a0fde5b0709a3~tplv-k3u1fbpfcp-jj-mark:3024:0:0:0:q75.awebp)

当我们在构建过程中，Xcode 会通过自己的压缩算法重新对图片进行处理。通过调研知道 Apple 为了在优化 iPhone 设备读取 png 图片速度，将 png 转换成 [CgBI](https://link.juejin.cn?target=http%3A%2F%2Fiphonedevwiki.net%2Findex.php%2FCgBI_file_format "http://iphonedevwiki.net/index.php/CgBI_file_format") 非标准的 png 格式：

*   extra critical chunk (CgBI)
    
    额外的关键数据块 CgBI
    
*   byteswapped (RGBA -> BGRA) pixel data, presumably for high-speed direct blitting to the framebuffer
    
    字节转换 加快数据交换
    
*   zlib header, footer, and CRC removed from the IDAT chunk
    
    移除一些辅助性数据块
    
*   premultiplied alpha (color' = color \* alpha / 255)
    
    预乘透明度
    

在苹果此项的优化下，一般的压缩（有损，无损）处理并不能达到很好的瘦身效果，对于大多数应用来说都是包大小的 **负优化**。

##### 该编译选项设置为

*   不建议改动，保持设置为 `Yes`

十四. Remove Text Metadata From PNG Fils
--------------------------------------

**Xcode -> Build Setting -> Compress PNG Files - Packaging -> Remove Text Metadata From PNG Fils**

能帮助我们移除 PNG 资源的文本字符，比如图像名称、作者、版权、创作时间、注释等信息。

##### 该编译选项设置为

*   保持设置为 `Yes`

十五. 去掉异常支持 （不建议）
----------------

**Xcode -> Build Setting -> Apple Clang - Language - C++ -> Enable C++ Exceptions**

**Xcode -> Build Setting -> Apple Clang - Language - C++ -> Enable Objective-C Exceptions**

**Xcode -> Build Setting -> Apple Clang - Code Generation -> Other C Flags**

#### 1\. Enable C++ Excptions 和 **Enable Objective-C Exceptions** 设置为 No

是指项目支持对错误的异常处理。比如try catch、throw之类的；所以如果项目中使用的有类似的异常处理的，这个关闭了之后会报错（Cannot use '@try' with Objective-C exceptions disabled）。

包括宏定义中使用的有try{}、@finally{}之类的，比如@strongify等，如果关闭了最后打包的时候也会报错。

#### 2\. Other C Flags添加 -fno-exceptions

\-fno-exceptions的意思是禁用异常机制，当项目中有try thorw的时候，就不要设置这个。