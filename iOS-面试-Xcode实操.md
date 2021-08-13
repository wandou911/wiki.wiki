## 今天聊聊iOS面试中xcode实操的环节。

最近几年，越来越多的公司，面试iOS engineer的时候，会弄一个xcode的session，一般耗时1到2小时，正常情况onsite的时候，一般公司会提供个装好xcode的笔记本，然后现场动手。最为常见的题目就是按照要求，现场build一个app，根据不同公司的偏好，往往会涉及UI，network request，animation以及少数的UI互动。

常见考察点包括

### Xcode熟练度

比如画个UI，能不能找到UIButton给拖到storyboard上。弄个UITableViewController能不能三下五除二的就搞定了。这里面有一个最常见的考察点就是是否正确理解UITableView/UICollectionView cell reuse的概念，我还真见过有不少候选人其实没搞明白这些东西。另外，不少大厂在实际工程中，并不会使用storyboard。得理解为什么要做这样的选择。不过，面试时还是优先考虑用storyboard吧，毕竟比手写代码快多了。

### 能不能搞定一个简单的restful 的http request/response

不少大厂的话，实际很多工作中并不会使用restful的API，不过面试中，一般到还是用restful API，一方面是大多数候选人都用过，然后debug起来也算是方便。
这里面有些小细节，比如是否注意处理error case，并不是说一定要十全十美的处理error，通常onsite这点时间不足以处理这些error case，但是至少要展现出理解network request是会有各种error可能性大，至少加个TODO也是好的。

还有response回来的时候，最好不要再main thread来做数据decode，以及能明白为什么不要这么做。这里面通常就会涉及到怎么使用GCD的问题了，如果GCD基础没理解对，这里也很容易暴露出问题。

然后restful 的json decode，iOS其实有好几种方法，准备阶段，可以多考虑下那种方式在面试时会比较省时省力。

### 简单的多线程

有的题目可以就会涉及一些多线程了，这个没什么太多好说，得靠知识和积累的积累。

### Animation

onsite现场不一定会考察太复杂的animation，不然时间不够，不过基本的放大缩小，漂来漂去肯定还是需要会的。然后followup question可以聊聊多种不同的animation实现方式优缺点之类的也就挺不错的啦。

### code style

通常面试时间都是很紧张的，几乎没有候选人能写出完美的code，不过即便是时间不多，尽力把code整理的顺眼点也是能体现能力的。面试官最不想看到的就是从头到位就是所有代码都在一个文件里，然后连最基本的MVC都不试图弄一下。


一个xcode session不见得有时间完成所有这些内容，面试官往往也会有选择性的排列组合一下，比如一个restful API回来一个list的数据，然后UITableView把这个list的数据画出来，有个title，有个网络图片啥的。这都是非常常见的xcode面试题目。

总体而言，xcode面试题目套路远没有算法题这么多变，限制1，2小时之内可行的考察点也就这几种，也都是日常工作中基本都会用到的。平时多多积累，准备时有针对性的练习练习，然后面试时，注意时间，优先写完基本框架，app能跑起来，然后在补充细节就挺不错的啦。

#### 参考链接

1 [今天聊聊iOS面试中xcode实操的环节](https://www.1point3acres.com/bbs/thread-701249-5-1.html)