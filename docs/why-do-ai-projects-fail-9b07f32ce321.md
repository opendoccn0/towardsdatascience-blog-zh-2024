# Why Do AI Projects Fail?

> 原文：[`towardsdatascience.com/why-do-ai-projects-fail-9b07f32ce321`](https://towardsdatascience.com/why-do-ai-projects-fail-9b07f32ce321)

**在令人激动的标题和爆炸性技术进步的背后，AI 项目有着糟糕的记录。** [Gartner](https://www.industryweek.com/technology-and-iiot/emerging-technologies/article/21214523/ai-has-a-poor-track-record-unless-you-clearly-understand-what-youre-going-for)，[HBR](https://hbr.org/2023/11/keep-your-ai-projects-on-track#:~:text=Sadly%2C%20beneath%20the%20aspirational%20headlines,increase%20the%20odds%20of%20success) 估计高达 85% 的 AI 项目在部署前后失败，是软件的两倍。

众所周知，AI 的部署比软件更困难。AI 具有不可预测的结果。AI 在用户手中经历**能力不确定性**。部署后的**意外后果**导致负面报道和用户对 AI 系统的信任度下降。**成本和投资回报率**难以事先证明。

这些是包括但不限于生成式 AI 的 AI 系统：推荐系统、自动驾驶汽车、计算机视觉、医疗诊断、自主机器人、金融风险评估等。

以下是从涵盖多年**学术和行业研究**的来源收集的详细原因：

(1) AI 系统没有解决正确的问题 (2) AI 创新差距 (3) AI 系统无法达到足够的性能且无用 (4) 人们错过了低垂的果实 (5) AI 系统没有产生足够的价值 (6) 伦理、偏见、社会危害

* * *

## **1\. AI 系统没有解决正确的问题**

*"数据科学家提出人们不想要的东西。设计师提出无法实现的东西"* [约翰·齐默尔曼](https://scholar.google.com/citations?user=A-4JUL4AAAAJ&hl=en)，卡内基梅隆大学

数据科学家和技术专家通常[被孤立](https://hbr.org/2023/11/keep-your-ai-projects-on-track#:~:text=Sadly%2C%20beneath%20the%20aspirational%20headlines,increase%20the%20odds%20of%20success.)，很少与其他业务部门互动，因此提出的项目不太可能带来变革性改变和价值。

设计师处于最佳位置，可以使技术有用且可用，因为他们从用户的角度来解决问题。但他们（1）通常[不被邀请参与](https://www.researchgate.net/publication/315843595_UX_Design_Innovation_Challenges_for_Working_with_Machine_Learning_as_a_Design_Material)项目，直到功能决策已经做出，此时（2）[缺乏对 AI 能力的抽象](https://dl.acm.org/doi/10.1145/3196709.3196730)；AI 研究主要关注机制（技术上如何工作），而不是能力（它能为人做什么，因此成为产品化）。

数据科学家在改进和发明**机制**的领域中工作。设计师和产品经理在将**能力**转化为理想产品的领域中工作。

宝洁公司临时将数据科学家嵌入业务单元。埃森哲 Song 探索了与数据科学和设计相结合的[AI 创新](https://medium.com/design-voices/designed-intelligence-envisioning-new-strategies-4c609fe1934c)。研究人员已经与数据科学家、设计师、领域专家团队进行了[成功的 AI 构思](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=1KjMCfQAAAAJ&sortby=pubdate&citation_for_view=1KjMCfQAAAAJ:5nxA0vEk-isC)会议。自那时以来，已经进行了更多研究：“在参与数据科学家持续的协作以帮助构想要制造什么以及他们接受以数据为中心的文化时，_des_i*gn_ 参与者表现得最为成功。”

其他建议首先根据影响、其次根据风险、第三根据数据**优先考虑 AI 用例**：*"我们是否有数据来做这个用例？我们是否有使用它的权限？它是否足够干净以有用？如果我们不能通过这一步，我们就不开始。找到另一个用例。"*

* * *

## **2\. AI 创新差距**

技术进步通常伴随着设计创新。一项新的赋能技术引领人们构想出许多新的技术形式，这些形式融入生活的不同方面。

> 工程师创造新技术，允许新的能力。设计师不发明新技术。相反，他们创建已知技术的[新颖组合](https://www.sciencedirect.com/science/article/abs/pii/S0142694X98000441)（Louridas，1999）

然而，过去 60 年的 AI 研究并没有像其他技术那样经历丰富的设计创新。部分原因是因为 AI 传统上是无形的，主动提供结果，**难以检测其使用，以便进行设计**。

生成式 AI 将 AI 置于界面中心：[今天的 AI 革命是关于用户体验的](https://medium.com/@kozyrkov/whats-different-about-today-s-ai-380569e3b0cd)。人们直接与 AI 模型互动，并来回调整结果。然而，[其他形式的 AI](https://medium.com/user-experience-design-1/experience-not-technology-c849b37368ef)很少被讨论，通常被忽视。

研究人员将此称为“AI 创新差距”，通常归因于

### 数据科学的两项症状

(1) **缺乏有效的构思**。大多数数据科学家的时间花在分析、模型构建、从数据中提取有价值的见解上。相对较少的时间花在构思上：发现用数据解决的正确问题。与其立即专注于一个想法，不如考虑一百个可能更好的替代想法，首先提出一个更好的问题？

(2) **缺乏有效的[心理模型](https://dl.acm.org/doi/10.1145/3449205)和传达它们。** 通常责任落在人工智能开发者身上，向他们的合作者解释数据科学概念。[沟通差距](https://dl.acm.org/doi/10.1145/3449205)在实践中发生，尤其是在传达技术知识和其价值时。Barr Moses 指出，“残酷的现实是[甚至人工智能的创造者也不完全清楚它是如何工作的](https://www.scientificamerican.com/article/how-ai-knows-things-no-one-told-it/)”。已经提出了解决方案：[意义构建框架](https://dl.acm.org/doi/10.1145/3542921)、共享心理模型。

### 以及两个[症状](https://www.researchgate.net/profile/Qian-Yang-19/publication/324077664_Machine_Learning_as_a_UX_Design_Material_How_Can_We_Imagine_Beyond_Automation_Recommenders_and_Reminders/links/5b3cfe2ca6fdcc8506f560e1/Machine-Learning-as-a-UX-Design-Material-How-Can-We_Imagine_Beyond_Automation_Recommenders_and_Reminders.pdf)的设计

(1) **设计师没有注意到机器学习可以改善用户体验的明显地方。** 星巴克有一个礼品卡模式。当星巴克应用程序检测到用户在商店时，可以自动将用户带到支付屏幕，但用户仍然被迫反复导航到支付部分。这并不难做，但这是一个未被注意到的 AI 可以提供极大便利的地方。

(2) **设计师对人工智能的了解是陈词滥调，受媒体炒作和批评的影响。** 设计师倾向于提出受科幻小说启发的功能，而不是具有较低风险的可行人工智能产品。终端用户的看法也受到媒体的影响，认为人工智能将取代他们，表现出人类的行为，工作具有确定性。这导致需要为两个相互适应的代理进行设计，即具有不确定人工智能[期望和心理模型](https://medium.com/people-ai-research/generative-ai-is-reshaping-our-mental-models-of-how-products-work-product-teams-must-adjust-953127660dff)的人工智能系统和用户。

* * *

## 3. 人工智能系统无法达到足够的性能，且没有实用性

存在几种场景，人工智能系统难以达到令人满意的性能，导致系统可能没有实用性。

进一步观察，这些确实是人工智能不适合执行任务的场景，将任务转交给人类合作伙伴是一个更有希望的选择：

**罕见疾病的医疗诊断。** 医疗临床决策系统为常见场景提供预测。但医生真正希望在罕见场景中寻求帮助，这正是人工智能表现不佳的地方。

**对语义细微差别的自动内容审核。** 人工智能内容审核系统可能难以准确识别细微的语言：讽刺、讽刺、文化参考。系统可能会移除实际上未违反指南的内容，而应该将其标记为需要人工确认。

**自主车辆对环境变化的响应。** 车辆被训练在停车标志处停车。但当交通警察在马路中间随机举起停车标志时，车辆会停车，却不知道如何继续前进。系统在处理新情况时遇到困难，包括在它们能够反应之前不可预测的天气障碍物变化，或者绘制地面的负空间，如沟渠。

### 相反，将人工智能应用于人工智能独特擅长的领域：

(1) **日常、重复**的数据录入任务，其中人工智能减轻了人为错误。做笔记、搜索信息、按人、时间、地点整理相册。

(3) **快速、实时任务，人类在心理或身体上无法完成。** 自主机器人规划仓库路线，或在世界的偏远地区进行操作以收集数据、检查基础设施，以及为士兵排除在危险境地时的猜测。

(4) **人机协作**。共同飞行员、代理、AI 伙伴，无论你更喜欢哪个术语。这个概念起源于监督机器人。[谢里登-弗普兰克尺度](https://www.researchgate.net/figure/Sheridan-Verplanck-Scale-Of-Human-Machine-Function-Allocation_fig1_277018423)描述了人机交互的级别，从无自主性到完全自主的机器。对于机器人来说，研究表明中间级别不起作用。从监督机器过渡到完全接管任务，对人的认知负荷很高。即使在计算机界面中，设计有效的交接也能让人准备好**预测并参与任务**。

* * *

## 4. 人们错失了低垂的果实

与用户和商业目标相一致的[简单人工智能机会](https://schedule.sxsw.com/2024/events/PP134972)是存在的，但公司并没有去构建它们。

Instagram 希望影响者发布内容以吸引观看，但并未学习到影响者频繁使用的标签，迫使影响者反复输入相同的标签。**构建不难，但这是一个未被注意到的 AI 机会**。

自行泊车只为少数害怕在狭窄空间泊车的用户服务。为汽车开发自动泊车的人工智能非常困难。但这一切始于简单的预测，这种预测可以应用于每一辆车：这个空间够大吗？**有一种思维模式是让人工智能的能力变得困难**。

但即使是简单的 AI 也能成为头条新闻。由前同事开发：[碰撞检测](https://support.apple.com/en-us/104959)，AI 可以拯救生命并呼叫求救。[洗手检测](https://support.apple.com/en-us/102094)，在 COVID 期间保持你的安全和卫生。[预测性维护](https://www.turing.ac.uk/sites/default/files/2021-06/data-science-and-ai-in-the-age-of-covid_full-report_2.pdf)：防止停电并保持世界基础设施的运行。[自动纠错](https://fortune.com/2023/06/06/apple-wwdc-ai-autocorrect-vision-pro/)：不再发送令人尴尬的短信。

* * *

## 5. AI 系统产生的价值不足

建设和维护成本高，回报低。

**Alexa 的推出初衷是让人们从亚马逊购买更多产品。** 然而，人们使用 Alexa 来播放音乐。现在，每当人们要求 Alexa 播放音乐而不是进行购买时，亚马逊就会损失金钱。

**数百个 AI 工具被[用于捕捉 COVID](https://www.technologyreview.com/2021/07/30/1030329/machine-learning-ai-failed-covid-hospital-diagnosis-pandemic/)。** 世界各地的研究团队纷纷站出来提供帮助。开发了软件，允许[医院更快地对患者进行诊断或分诊](https://www.technologyreview.com/2020/04/23/1000410/ai-triage-covid-19-patients-health-care/)。然而，它们都没有奏效，其中一些甚至[有害](https://www.turing.ac.uk/sites/default/files/2021-06/data-science-and-ai-in-the-age-of-covid_full-report_2.pdf)。许多问题都与数据质量差有关。这导致了采用率和投资问题，这是高 AI 投资与低服务价值的一个例子。

类似地，IBM Watson for Oncology 在开发能够处理和推荐癌症治疗的 AI 方面取得了技术上的成功。但由于高昂的开发成本、集成挑战以及超出现有医学知识范围的治疗效果改善有限，它并没有产生足够的投资回报率。对财务回报来说并不理想。

### 设计考虑因素

当 AI 没有完成承诺的任务时，过高的期望往往令人失望。但这些任务可能目前还无法用现有数据实现。**相反，设计 AI 时要考虑其能力所在。** 情况包括：(1) 结果出错的风险低或风险缓解措施，(2) 机器可以最小化人为错误，(3) AI 被期望是实习生而不是专家，以及(4) 有 AI 实习生比没有更好。

更多内容请参阅[设计成功的 AI 产品和服务的指南](https://medium.com/user-experience-design-1/ai-design-takeaways-from-sxsw-27886f8093d6)。

* * *

## 6. 伦理、偏见、社会危害

AI 伦理范围广泛，但包括三个核心主题：偏见、隐私、透明度。

(1) **偏差** **发生在可用的训练数据不能准确代表 AI 打算服务的群体时**。例如，AI 可以帮助招聘人员筛选简历。但系统会学习优先考虑表现出过去成功男性候选人简历中发现的模式或教育背景的简历，从而降低代表性不足的群体的地位。AI 还可以评估诊断影响男性和女性的癌症类型的可行性。但如果公司只有男性的数据，模型将为女性提供有偏差的结果。

(2) **隐私要求 AI 模型是安全的，不会泄露个人数据**。未经授权的访问、滥用或违规可能导致身份盗窃、歧视等。斯坦福 HAI 提出了[三个建议](https://hai.stanford.edu/white-paper-rethinking-privacy-ai-era-policy-provocations-data-centric-world)来减轻数据隐私风险。Ann Cavoukian 的[隐私设计](https://www2.deloitte.com/content/dam/Deloitte/ca/Documents/risk/ca-en-ers-privacy-by-design-brochure.PDF)原则提供了数据隐私的数学度量。

(3) **透明性意味着用户需要了解 AI 模型的工作原理，以评估其优势、局限性和功能**。可解释人工智能（[XAI](https://pub.towardsai.net/explainable-ai-thinking-like-a-machine-e40fc77949ac)）领域从 AI 越来越多地支持具有重大影响的决策中激发出来，从[医疗保健到刑事司法](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=yaSMILkAAAAJ&citation_for_view=yaSMILkAAAAJ:NaGl4SEjCO4C)。现在，“透明性”被广泛用作设计模式，以调整用户期望。更多关于 Joseph George Lewis 在 XAI 方面的内容。透明性还允许人们在机器无法解释在关键时刻的思想和行动时，理解、信任并有效地管理他们的智能伙伴。

### **两个区别**

(1) **透明系统**创建的模型可以以人类可以理解的方式解释其推理过程。

(2) **可解释系统**创建的模型可能不是透明的，但仍然是可理解和可预测的，认识到深度学习技术可能特别复杂且难以解释。

人机交互（HCI）和人工智能（AI）研究已经产生了许多以用户为中心的算法可视化、界面和工具包，以帮助提高 AI 素养：[TensorFlow playground](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.08545&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false)，[Wekinator](http://www.wekinator.org/)，[AI Explainability 360 Toolkit](https://aix360.res.ibm.com/)，谷歌的[Facets](https://pair-code.github.io/facets/).

### **两种用户类型**

(1) **以用户为中心的人工智能**主张设计易于个人使用，即使他们没有人工智能技术知识或专长。体现这一观点的产品：Google [Teachable Machine](https://teachablemachine.withgoogle.com/)、Apple 的[CreateML](https://developer.apple.com/machine-learning/create-ml/)、Microsoft 的[Lobe.ai](https://www.lobe.ai/)、生成式人工智能工具。从研究来看：[非专家如何构建模型](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=yaSMILkAAAAJ&citation_for_view=yaSMILkAAAAJ:M3NEmzRMIkIC)、[家庭中的协作机器学习](https://dl.acm.org/doi/abs/10.1145/3585088.3589356)。

(2) **以专家为中心的人工智能**为具有深厚知识的领域专家开发人工智能系统。这些系统通常复杂且可定制，例如 GitHub Co-pilot、Salesforce Einstein。它们是为熟悉特定工作流程和分类法的专家设计的。新手和非专家在弄清楚这些系统如何工作时会感到困惑。

* * *

**数据科学和设计**从不同的学科中成长起来。但在人工智能产品中，随着人工智能体验越来越接近调节用户体验，它们正变得越来越紧密地联系在一起。

**行业（盈利性）不擅长批判性思维**，制作出具有意外后果的有用事物。**学术界（非盈利性）擅长批判性思维**，作为信息丰富的批评者，本文中引用了许多来源。

所有这些都对人工智能至关重要。

* * *

感谢阅读，我很乐意了解您的想法

Elaine 撰写有关设计、人工智能和新兴技术的文章。[关注](https://medium.com/@eelainelu)以获取更多信息，在[LinkedIn](https://www.linkedin.com/in/eelainelu/)上建立联系。
