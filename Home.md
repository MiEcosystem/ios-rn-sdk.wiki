#常见问题

## 设备连接和插件调试
### 开发插件是否支持使用iOS模拟器？
> 不支持，由于要使用AppStore版的米家App进行调试，无法在模拟器上运行。

### 为什么我使用Android客户端已经绑定了的设备，在iOS的设备列表里却看不到？
> 请联系小米智能家庭开发人员将你的产品model状态设置为白名单可见。同一个产品，Android和iOS的设置是分开的。

## SDK和React Native
### 本地调试插件时，为什么有时文件明明做了改动（包括添加、修改、删除图片等），但刷新插件却没有发生变化？
> npm有缓存，遇到这种情况，请按照如下各种操作试试：
>
> 1. 刷新插件
> 2. 使用 npm start --reset-cache 清空重启服务器并清空缓存
> 3. 彻底关闭 terminal 并重新打开
> 4. 重启电脑

### 插件中应该怎样加载本地图片资源？
> 插件在本地调试时是从服务器实时获取图片资源，地址是"http"开头的网络地址；而在上线后（或白名单测试时），则会被下载到手机上，此时图片地址为本地路径。插件SDK通过MHPluginSDK.basePath自动做两者的适配。插件代码通过 this.props.app.sourceOfImage 或 this.props.app.pathForResource 方法来获得适配好的 source 或路径，用于 Image 控件的加载。如果想要使用 require 的方式用相对路径来加载图片资源，由于 require 只支持常量字符串，需要使用 MHPluginSDK.devMode 来判断当前是否处于调试模式下，然后做区分。调试模式下，图片资源存储在插件根目录的Resources目录下，相对路径一般为"../Resources/xxx.png"；而线上模式下，图片资源与jsbundle在同一目录下，相对路径一般为"./xxx.png"