
友盟更新pod库

## 背景

原来的友盟版本是6.4.2

新的版本更新到6.9.10

## 更新pod 分享 SDK

```
pod 'UMCCommon'
# 集成微信(完整版14.4M)
pod 'UMCShare/Social/WeChat'
# 集成QQ/QZone/TIM(完整版7.6M)
pod 'UMCShare/Social/QQ'
# 集成新浪微博(完整版25.3M)
pod 'UMCShare/Social/Sina'
```

命令：pod install

修改头文件和接口

#import <UMShare/UMShare.h>

#import <UMCommon/UMCommon.h>

[WXApi registerApp:appKey universalLink:[IGHostConfig univeralLink]];

[UMConfigure initWithAppkey:UMENG_APPKEY channel:@"App Store"]; // required


## 微信支付报错

要同时实现微信支付和友盟微信分享 需要用友盟微信分享的精简版

pod 'UMCShare/Social/ReducedWeChat’与微信支付SDK pod ‘WechatOpenSDK’。


修改pod

```
    # 集成微信(完整版14.4M)
    pod 'WechatOpenSDK'

    pod 'UMCCommon'
    # 集成微信(精简版31k)
    pod 'UMCShare/Social/ReducedWeChat'
    # 集成QQ/QZone/TIM(完整版7.6M)
    pod 'UMCShare/Social/QQ'
    # 集成新浪微博(完整版25.3M)
    pod 'UMCShare/Social/Sina'

```
##  友盟UMCCommon和 UMengAnalytics 文件冲突`duplicate symbols for architecture arm64`

做友盟分享的时候集成了UMCCommon和UMCShare，然后再做友盟统计集成了UMengAnalytics此时友盟 UMCCommon 里面和 UMengAnalytics 里面包含了同样的.o 文件，报错如下错误：

经过大量查找博客，才发现是新老库冲突引发的这个问题。

当我换了 UMCAnalytics这个库的时候，头文件引入一直报错，原因也是版本问题，之前的头文件是 <UMMobClick/MobClick.h>  而现在是<UMAnalytics/MobClick.h>。

导致这个问题是依赖其他人博客做项目，而找的博客内容有过时了。所以说做此类需求还是先看官方文档，虽然友盟官方文档也没有明确头文件引入<UMAnalytics/MobClick.h>只有<UMCommon/Common.h>，但直接从官方文档进，会避开第一个坑，不会引入UMengAnalytics。

解决方案：

pod 注释掉或者删掉

#pod 'UMengAnalytics-NO-IDFA'

运行：pod install

#### 参考链接

* [友盟老版SDK升级组件化SDK说明](https://developer.umeng.com/docs/66632/detail/67206#h1-ushare-sdk6)

* [友盟分享Cocoapods集成](https://developer.umeng.com/docs/66632/detail/67204#h2--sdk5)

* [iOS微信分享 未验证应用](https://www.jianshu.com/p/9ebf3ddf24f6)

* [pod更新提示是-bash: /usr/local/bin/pod](https://blog.csdn.net/qq_15963233/article/details/106073726)

* [iOS 微信支付SDK与微信友盟分享两者同时集成](https://www.bbsmax.com/A/Ae5RM13LJQ/)

* [duplicate symbol的问题的一种情况：友盟新老版本库UMCCommon和UMengAnalytics冲突导致](https://www.jianshu.com/p/ce78d421174c)


