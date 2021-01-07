## iOS swift创建自定义tabbarController


### 创建 BaseTabbarController

```
import UIKit

class BaseTabbarController: UITabBarController {

    override func viewDidLoad() {
        super.viewDidLoad()

        // Do any additional setup after loading the view.
        self.createSubController()
        
    }
    
    func createSubController() {
        let firstVC = HomeViewController()
        let item1 = UITabBarItem(title: "首页", image: UIImage(named: "album_line"), selectedImage: UIImage(named: "album_selected_fill"))
        firstVC.tabBarItem = item1
        
        let firstNav = UINavigationController(rootViewController: firstVC)
        
        
        let secondVC = SecondViewController()
        let item2 = UITabBarItem(title: "发现", image: UIImage(named: "community_tab_line")?.withRenderingMode(.alwaysOriginal), selectedImage: UIImage(named: "community_tab_fill")?.withRenderingMode(.alwaysOriginal))
        secondVC.tabBarItem = item2
        
        let secondNav = UINavigationController(rootViewController: secondVC)
        
        
        let thirdVC = ThirdViewController()
        let item3 = UITabBarItem(title: "活动", image: UIImage(named: "dealshare_tab_line"), selectedImage: UIImage(named: "dealshare_tab_fill"))
        thirdVC.tabBarItem = item3
        
        let thirdNav = UINavigationController(rootViewController: thirdVC)
        
        let moreVC = HomeViewController()
        let item4 = UITabBarItem(title: "更多", image: UIImage(named: "notifaction_tab_line"), selectedImage: UIImage(named: "notifaction_tab_fill"))
        moreVC.tabBarItem = item4
        
        let moreNav = UINavigationController(rootViewController: moreVC)
        
        self.viewControllers = [firstNav,secondNav,thirdNav,moreNav]
        
    }

}
```

### SceneDelegate.swift中 初始化TabbarController

```
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
        // Use this method to optionally configure and attach the UIWindow `window` to the provided UIWindowScene `scene`.
        // If using a storyboard, the `window` property will automatically be initialized and attached to the scene.
        // This delegate does not imply the connecting scene or session are new (see `application:configurationForConnectingSceneSession` instead).
        guard let windowScene = (scene as? UIWindowScene) else { return }
        
        //创建window
        self.window = UIWindow(windowScene: windowScene)
        //设置window的rootViewController
        self.window?.backgroundColor = UIColor.white
        self.window?.rootViewController = BaseTabbarController()
        self.window?.makeKeyAndVisible()
    }
```
