# 为日食观察者提供的数据科学项目

> [原文：https://towardsdatascience.com/a-data-science-project-for-eclipse-watchers-2cd247d19c8f](https://towardsdatascience.com/a-data-science-project-for-eclipse-watchers-2cd247d19c8f)

### 快速成功数据科学

![2017 年日全食即将结束时钻石环效应的图片（作者拍摄）](img/01b9d722b9606775a8defe2382971a0d.png)

2017 年日全食即将结束时钻石环效应的图片（作者拍摄）

我离今年日食的全食路径开车只需几个小时，当人们说他们要待在家里，因为“95%的太阳会被遮住，这已经足够好了”时，我感到非常疯狂。

我可以向你保证这**绝对**不够。远远不够。我在 2017 年看到了全食，虽然我不会称之为“改变生活”，但它确实是我一生中伟大的事件之一。

事情是这样的：太阳的亮度是满月的 480,000 倍。当 95%的太阳被遮挡——即使考虑到[边缘变暗](https://en.wikipedia.org/wiki/Limb_darkening)——它仍然比月亮亮 7,000 多倍！这和阴天的亮度一样。

!["边缘变暗"指的是太阳的边缘比中心暗（来自国家太阳观测台（CC BY 4.0）)](img/9889dc45f5548b8d65012c8ac17db67e.png)

"边缘变暗"指的是太阳的边缘比中心暗（来自国家太阳观测台([CC BY 4.0](https://nso.edu/about/image-use-policy/))))

由于全食到来需要大约 75 分钟，你的瞳孔会轻易地扩张以适应减弱的光线。在日食的大部分时间里，你甚至无法察觉到它的发生。

当太阳完全被遮盖时，全食状态下的亮度比阴天暗 200 多倍。气温骤降。人们惊叹不已。鸟儿停止了歌唱。你的脖颈毛发竖起。一个被银色光辉环绕的黑色太阳主宰着天空，而你的大脑努力去理解这一切。

![在全食期间，太阳变成了黑洞，地平线边缘环绕着红色光芒（汉娜·沃恩拍摄的照片）](img/a89edda3a79772f80dbf7811e09e731a.png)

在全食期间，太阳变成了黑洞，地平线边缘环绕着红色光芒（汉娜·沃恩拍摄的照片）

在这个*快速成功数据科学*项目中，你将收集数据以记录日食期间光曲线的变化。这将是一个适合大孩子的很好的 STEM 项目，并能够捕捉到全食前几分钟内光照的戏剧性变化。

数据科学家每天都在使用数据，但很少有机会通过获取新数据来“回馈”。为此，本文包含了一些其他日食项目的链接，允许你在“公民科学家”的角色中为更大的数据收集工作做出贡献。

* * *

## 光曲线项目

本项目的目标是绘制随着日食的进行而变化的照度变化图。几乎美国的每个人都能看到至少一次*部分*日食并可以参与。然而，要重现*完整*的光曲线，你需要位于*全食带*（参见[此地图](https://eclipse2024.org/eclipse_cities/statemap.html)以获取位置）。

### 你需要的东西

你需要以下设备：

1.  数字光亮度计

1.  纸和笔（如果光亮度计可以记录时间和测量，则不是必需品）

1.  一个时钟（如果光亮度计可以记录时间和测量，则不是必需品）

理想情况下，你希望有晴朗的天空。

### 记录照度值

为了捕捉照度值，你需要一个光亮度计。你可以在像 Amazon 这样的网站上通过搜索“数字光亮度计”找到价格低廉的版本。

![数字光亮度计（照片由 Billy Freeman 在 Unsplash 上拍摄）](img/021ac17eb1e095e4b3bfec431b3d693f.png)

数字光亮度计（照片由[Billy Freeman](https://unsplash.com/@billyfreeman?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/black-and-gray-canon-point-and-shoot-camera-CXs3PE7jC4Y?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上拍摄）

或者，你可以在手机上下载一个光亮度计应用程序。然而，如果你想在手机上执行多项任务，如拍照和记录样本时间，这可能会变得不方便。

光亮度计手册应包括有关相对于光源指向光传感器的方向说明。在许多情况下，这是垂直于光源的。

你可以在[2024 年 4 月 8 日总太阳日食：路径图和时间（timeanddate.com）](https://www.timeanddate.com/eclipse/map/2024-april-8)找到你所在位置的日食开始时间。你希望在日食开始前至少进行一次读数，作为基线。

然后，你需要每隔 3-5 分钟进行一次读数，直到全食前大约 10 分钟，那时你需要将样本间隔减少到大约一分钟。（由于软件可以在点之间进行插值，因此没有必要做得太过分）。在全食期间，我只进行一次读数，这样你就可以专注于欣赏这场壮观。

### 绘制数据

最终输出将是一个像下面这样的图表。你可以在实时记录数据的同时在坐标纸上绘制图表，或者记录数据并在稍后生成图表。使用 Excel 或 Python 等软件可以帮助你“拟合曲线”到数据点。

![部分日食至全食开始的光曲线示意图（作者提供）](img/9be9a4089616244f595203d16f858274.png)

部分日食至全食开始的光曲线示意图（作者提供）

光度计单位将是*勒克斯*，即*每平方米流明*。根据[Wikipedia](https://en.wikipedia.org/wiki/Lumen_(unit))，*流明*是*光通量*的单位，是衡量光源发出的可见光感知功率的度量，在*国际单位制（SI）*中。

*光通量*表示光源发出的或被表面接收的可见光量。它与功率（辐射通量）不同，因为辐射通量包括*所有*发出的电磁波，而光通量是根据人眼对不同波长的敏感度模型进行加权。

下面的图表记录了多种条件下的勒克斯读数。总性发生在黄昏和深黄昏之间，例如太阳落山后的体验。你可以使用这个表格来帮助你标注你的图表。

![各种环境下的照明表（作者来自维基百科（CC BY_SA 4））](img/2d28e42b221e45b0b93c1c62394a3edd.png)

各种环境下的照明表（作者来自[维基百科](https://en.wikipedia.org/wiki/Daylight#:~:text=Typical%20overcast%20day%2C,midday%20400%20lux)（CC BY_SA 4））

对于大多数日食，亮度（或如果你正在记录*后总性*事件，则是变亮）变化非常缓慢。在总性之前几分钟，事情开始迅速变化，如光曲线的急剧下降所示。这种快速变暗将导致兴奋情绪的激增，你可能会完全忘记记录数值！

当你完成你的图表后，务必在社交媒体上发布，向你的朋友和亲戚展示你的聪明才智。

* * *

## 其他日食 STEM 项目

如果你不喜欢光曲线，这里有一些适合“公民科学家”的其他日食项目。

### SunSketcher 项目

此项目使用免费的*SunSketcher*应用程序和您的手机摄像头来记录事件并帮助天文学家研究太阳的扁率。*扁率*指的是由于旋转产生的向心力在两极扁平而在赤道膨胀的球体。

SunSketcher 项目的目标是收集 4 月 8 日接近日食中心线的数百万次测量。最终目标是提高我们对太阳形状的理解。

你可以在[这个网站](https://sunsketcher.org/research.php)上了解更多关于 SunSketcher 的信息，并在此[处](https://sunsketcher.org/register.php)下载免费应用程序。你可以在[这个地图](https://www.timeanddate.com/eclipse/map/2024-april-8)上找到日食的中心线。

![由 Luis Graterol 在 Unsplash 上的照片](img/ea84505899580a6c93ee7a29e3519316.png)

由[Luis Graterol](https://unsplash.com/@iguanaphoto?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/sunset-uAROvYw9WDs?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)上的照片

### 记录环境效应

美国国家航空航天局（NASA）正在呼吁全食带上的志愿者为其正在进行的[日食声音景观项目](https://eclipsesoundscapes.org/)做出贡献。通过使用视觉、音频和文字记录，研究人员将增加他们对日食对区域生态系统影响的了解。

![作者拍摄的爱达荷州日全食即将到来时一只鹿和一只小鹿躺下](img/3157fa180a1a62b53ad75044a89c413c.png)

一只鹿和一只小鹿在爱达荷州日全食即将到来时躺下（作者拍摄）

### 边缘科学

国际掩星时间协会（The *[International Occultation Timing Association](https://occultations.org/) (IOTA)*）几十年来一直在监测太阳直径的变化。这需要观测环形和全食日食的边缘区域。如果您拥有望远镜、太阳滤镜、摄像机和一些其他物品，您也可以做出贡献。有关详细信息，请参阅第十一章（第 238 页）的[IOTA 手册](https://www.poyntsource.com/IOTAmanual/IOTA_Observers_Manual_all_pages.pdf)。

![Abed Ismail 在 Unsplash 上的照片](img/0d97ff376b894d36be8d35b44584fce2.png)

照片由[Abed Ismail](https://unsplash.com/@abedismail?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)在[Unsplash](https://unsplash.com/photos/i-love-you-to-the-moon-_jhUrn9o8yM?utm_content=creditCopyText&utm_medium=referral&utm_source=unsplash)提供

您可以在[science.nasa.gov](https://www.bing.com/news/search?q=Citizen+Scientist+Projects+For+2024+Solar+Eclipse&qpvt=citizen+scientist+projects+for+2024+solar+eclipe&FORM=EWRE)找到更多项目，或者通过在线搜索“Citizen Scientist Projects For the 2024 Solar Eclipse”来获取。

* * *

## 观看安全

正如您从本文中了解到的，即使 99%的太阳被遮挡，没有眼睛保护仍然太亮，无法安全观看。您需要佩戴符合[ISO 12312–2](https://eclipse.aas.org/eye-safety/iso-certification)标准的日食观看眼镜。更多指南，请参阅 NASA 官方的[日食安全](https://science.nasa.gov/eclipses/safety/)网站。

* * *

## 摘要

数据科学的生命线是*数据*，2024 年日食为数据科学家提供了“回馈”社区的机会，通过获取和共享有用的天文数据。这里描述的光曲线项目是一种有趣且简单的方法，可以让孩子接触科学。还有更多公民科学家项目可供选择，让您能够为 NASA 和其他地方进行的天文研究做出贡献。

* * *

## 感谢

感谢阅读，并请关注我，未来将有更多关于*快速成功数据科学*项目的分享。
