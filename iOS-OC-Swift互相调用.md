## iOS-OC-Swift互相调用

### Objective-C调用Swift

假设已经有了一个老的iOS应用，它是使用Objective-C编写的，而它的一些新功能须要採用Swift来编写，这时就能够从Objective-C调用Swift。

Objective-C调用Swift时不须要桥接头文件，而是须要Xcode生成的头文件。这种文件由Xcode生成，不须要我们维护，对于开发者也是不可见的。例如以下图所看到的，它能够将Swift中的类暴露给Objective-C，它的命名是：<project名>-Swift.h。我们须要将该头文件引入到Objective-C文件里，并且Swift中的类须要声明为@objc。

![](http://img.blog.csdn.net/2014081716551542)

创建Swift类 SwiftLan.swift

```
import UIKit

class SwiftLan: NSObject {
    @objc(initWithData:)
    init(data: String){
        print(data);
    }
}
```

调用swift方法

```
#import "OCTest-Swift.h"

@interface ViewController ()

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    SwiftLan *tempString = [[SwiftLan alloc] initWithData:@"Test Swift"];
    NSLog(@"%@",tempString);
}
```

### Swift 调用 Objective-C

#### 创建桥接文件 <project名>-Bridging-Header.h

#### 创建 OC类 TestOC

头文件 TestOC.h

```
@interface TestOC : NSObject
-(void)sayHello;
@end
```

实现文件 TestOC.m

```
#import "TestOC.h"

@implementation TestOC
-(void)sayHello{
    NSLog(@"sayHello-from Objective-C");
}
@end
```

#### 桥接文件 <project名>-Bridging-Header.h 加入OC头文件

```
#import "TestOC.h"
```

#### swift代码调用OC类

```
class ViewController: UIViewController {

    
    private var loginView:LoginView!
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        
        let test = TestOC()
        test.sayHello()
             
    }
}
```

#### 参考链接

1 [Swift和Objective-C相互调用](https://blog.csdn.net/Nathan1987_/article/details/103910635?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.control&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-1.control)

2 [Objective-C中调用Swift代码](https://www.cnblogs.com/bhlsheji/p/4009056.html)