
```
#import "IGImageViewController.h"

@interface IGImageViewController ()<UIGestureRecognizerDelegate>

@property (nonatomic, strong) UIView *bottomView;
@property (nonatomic, strong) UIImageView *imageView;

@end

@implementation IGImageViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    [self testPaster];
    [self.view setBackgroundColor:[UIColor colorWithRed:107/255.0 green:107/255.0 blue:99/255.0 alpha:0.6]];
}

#pragma mark - 贴图demo

- (void)testPaster {
    UIImageView *imageView = [[UIImageView alloc] init];
    imageView.frame = CGRectMake(400, 64, 360, 140);
    imageView.center = self.view.center;
    imageView.backgroundColor = [UIColor redColor];
    imageView.image = [UIImage imageNamed:@"个人主页bj1"];
    [imageView setUserInteractionEnabled:YES];
    [imageView setMultipleTouchEnabled:YES];
    self.imageView = imageView;
    [self addGestureRecognizerToView:imageView];
    [self.view addSubview:imageView];
    
    [self.view addSubview:self.bottomView];
    
}

// 添加所有的手势
- (void) addGestureRecognizerToView:(UIView *)view
{
    // 旋转手势
    UIRotationGestureRecognizer *rotationGestureRecognizer = [[UIRotationGestureRecognizer alloc] initWithTarget:self action:@selector(rotateView:)];
    rotationGestureRecognizer.delegate = self;
    [view addGestureRecognizer:rotationGestureRecognizer];
    
    // 缩放手势
    UIPinchGestureRecognizer *pinchGestureRecognizer = [[UIPinchGestureRecognizer alloc] initWithTarget:self action:@selector(pinchView:)];
    pinchGestureRecognizer.delegate = self;
    [view addGestureRecognizer:pinchGestureRecognizer];
    
//    // 移动手势
//    UIPanGestureRecognizer *panGestureRecognizer = [[UIPanGestureRecognizer alloc] initWithTarget:self action:@selector(panView:)];
//    panGestureRecognizer.delegate = self;
//    [view addGestureRecognizer:panGestureRecognizer];
    
    //    [pinchGestureRecognizer requireGestureRecognizerToFail:rotationGestureRecognizer];
}

// 处理旋转手势
- (void) rotateView:(UIRotationGestureRecognizer *)rotationGestureRecognizer
{
    UIView *view = rotationGestureRecognizer.view;
    if (rotationGestureRecognizer.state == UIGestureRecognizerStateBegan || rotationGestureRecognizer.state == UIGestureRecognizerStateChanged) {
        view.transform = CGAffineTransformRotate(view.transform, rotationGestureRecognizer.rotation);
        [rotationGestureRecognizer setRotation:0];
    }
}

// 处理缩放手势
- (void) pinchView:(UIPinchGestureRecognizer *)pinchGestureRecognizer
{
    UIView *view = pinchGestureRecognizer.view;
    if (pinchGestureRecognizer.state == UIGestureRecognizerStateBegan || pinchGestureRecognizer.state == UIGestureRecognizerStateChanged) {
        view.transform = CGAffineTransformScale(view.transform, pinchGestureRecognizer.scale, pinchGestureRecognizer.scale);
        pinchGestureRecognizer.scale = 1;
    }
}

// 处理拖拉手势
- (void) panView:(UIPanGestureRecognizer *)panGestureRecognizer
{
    UIView *view = panGestureRecognizer.view;
    if (panGestureRecognizer.state == UIGestureRecognizerStateBegan || panGestureRecognizer.state == UIGestureRecognizerStateChanged) {
        CGPoint translation = [panGestureRecognizer translationInView:view.superview];
        [view setCenter:(CGPoint){view.center.x + translation.x, view.center.y + translation.y}];
        [panGestureRecognizer setTranslation:CGPointZero inView:view.superview];
    }
}


- (BOOL)gestureRecognizer:(UIGestureRecognizer *)gestureRecognizer shouldRecognizeSimultaneouslyWithGestureRecognizer:(UIGestureRecognizer *)otherGestureRecognizer {
    //TODO: 解决手势不灵敏问题
    return  YES;
}

#pragma mark - 按钮点击
//向右旋转90
- (void)rightRotate:(UIButton *)btn
{
    NSLog(@"向右旋转90");
    // 样例
    self.imageView.transform = CGAffineTransformRotate (self.imageView.transform, M_PI*0.5);
}
//向左旋转90
- (void)leftRotate:(UIButton *)btn
{
    NSLog(@"向左旋转90");
    self.imageView.transform = CGAffineTransformRotate (self.imageView.transform, -M_PI*0.5);
}
//放大
- (void)zoomIn:(UIButton *)btn
{
    NSLog(@"放大");
    self.imageView.transform = CGAffineTransformScale(self.imageView.transform, 1.2, 1.2);
}
//缩小
- (void)zoomOut:(UIButton *)btn
{
    NSLog(@"缩小");
    self.imageView.transform = CGAffineTransformScale(self.imageView.transform, 0.8, 0.8);
}

- (UIView *)bottomView
{
    if (!_bottomView) {
        _bottomView = [[UIView alloc] initWithFrame:CGRectMake(0, KSCREENHEIGHT-70, KSCREENWIDTH, 70)];
        _bottomView.backgroundColor = [UIColor lightGrayColor];
        CGFloat gap = (KSCREENWIDTH - 20*2-30*4)/5.0;
        
        UIButton *rightBtn = [self createBtn:@"zoomRight" frame:CGRectMake(20+gap, 10, 30, 30)];
        [rightBtn addTarget:self action:@selector(rightRotate:) forControlEvents:UIControlEventTouchUpInside];
        [_bottomView addSubview:rightBtn];
        
        UIButton *zoomInBtn = [self createBtn:@"zoomIn" frame:CGRectMake(20+gap*2+30, 10, 30, 30)];
        [zoomInBtn addTarget:self action:@selector(zoomIn:) forControlEvents:UIControlEventTouchUpInside];
        [_bottomView addSubview:zoomInBtn];
        
        UIButton *zoomOutBtn = [self createBtn:@"zoomOut" frame:CGRectMake(20+gap*3+30*2, 10, 30, 30)];
        [zoomOutBtn addTarget:self action:@selector(zoomOut:) forControlEvents:UIControlEventTouchUpInside];
        [_bottomView addSubview:zoomOutBtn];
        
        UIButton *leftBtn = [self createBtn:@"zoomLeft" frame:CGRectMake(20+gap*4+30*3, 10, 30, 30)];
        [leftBtn addTarget:self action:@selector(leftRotate:) forControlEvents:UIControlEventTouchUpInside];
        [_bottomView addSubview:leftBtn];
    }
    
    return _bottomView;
}

- (UIButton *)createBtn:(NSString *)imageName frame:(CGRect)frame
{
    UIButton *btn = [UIButton buttonWithType:UIButtonTypeCustom];
    btn.frame = frame;
    //btn.backgroundColor = [UIColor redColor];
    [btn setImage:[UIImage imageNamed:imageName] forState:UIControlStateNormal];
    
    return btn;
}
@end
```

#### 参考链接

1 [iOS中UIView 的旋转与缩放以及同时应用两种效果](https://www.jianshu.com/p/2ad2d850abed)

2 [解决iOS imageView 缩放和旋转不灵敏问题](https://juejin.im/post/6844903555959111694)