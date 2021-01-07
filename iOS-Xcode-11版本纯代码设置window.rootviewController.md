
Xcode 11发布之后，新建iOS项目工程时，会有很多变化，最大的变化是多了文件SceneDelegate，此时如果希望通过纯代码设置界面，流程与以往会有一些不一样，本文简单介绍一下。

项目文件变化

* AppDelegate.swift文件负责App的启动与终止，并负责与SceneDelegate交接。
* SceneDelegate.swift文件负责管理应用程序的生命周期。

纯代码的条件

方法一：保留SceneDelegate

AppDelegate中通过application(_:configurationForConnecting:options)返回一个UISceneConfiguration实例
完成启动后，控制权被交接给 SceneDelegate，它的 scene(_:willConnectTo:options:)将会被调用，

* 删除info.plist中的如下两项

```
Main storyboard file base name

UIApplicationSceneManifest 下的
<key>UISceneStoryboardFile</key>
<string>Main</string>

```

![](https://upload-images.jianshu.io/upload_images/1396765-fe0ffa96a00aba09.jpg?imageMogr2/auto-orient/strip|imageView2/2/w/1200)

* SceneDelegate.swift设置window的根视图控制器


```
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    guard let windowScene = (scene as? UIWindowScene) else { return }
    //创建window
    self.window = UIWindow(windowScene: windowScene)
    //设置window的rootViewController
    self.window?.rootViewController = ViewController()
    self.window?.makeKeyAndVisible()
}
```


方法二：不保留SceneDelegate

* 删除SceneDelegate.swift

* 删除info.plist中的如下内容

![](https://cocoachina.oss-cn-beijing.aliyuncs.com/article/201912191627432425)

* AppDelegate.swift中代码写成和Xcode11之前的样子

```
var window: UIWindow?

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    //创建window
    self.window = UIWindow(frame: UIScreen.main.bounds)
    //设置window的rootViewController
    self.window?.rootViewController = ViewController()
    self.window?.makeKeyAndVisible()
    return true
}
```
* 删除AppDelegate.swift中的如下代码

```
func application(_ application: UIApplication, configurationForConnecting connectingSceneSession: UISceneSession, options: UIScene.ConnectionOptions) -> UISceneConfiguration {}

func application(_ application: UIApplication, didDiscardSceneSessions sceneSessions: Set<UISceneSession>) {}
```

#### 参考链接：

1 [Xcode11后纯代码项目工程设置](http://www.cocoachina.com/articles/859165)

2 [Xcode 11版本纯代码设置window.rootviewController](https://www.jianshu.com/p/2e00213fcb1d)