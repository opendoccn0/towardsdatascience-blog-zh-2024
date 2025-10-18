# 你的选票是否会决定下一任总统？

> 原文：[`towardsdatascience.com/will-your-vote-decide-the-next-president-0875a4927c75`](https://towardsdatascience.com/will-your-vote-decide-the-next-president-0875a4927c75)

![图片由 Element5 Digital 从 Pexels.com 提供](img/2644afd344f3e413b983b165a2676957.png)

图片由 Element5 Digital 从 Pexels.com 提供

好吧，选举季节已经全面展开——我告诉你，以防你没有注意到那些令人讨厌的电视广告和所有的院外标志。拥有投票权是一个美好的机会，许多世界公民都没有这个机会。然而，我经常在想，我个人的选票会有多大的影响力。在这篇文章中，我将尝试使用我最喜欢的工具——**模拟**！来解决这个问题。

我喜欢使用模拟来解决问题——今年早些时候我写了一系列关于模拟的文章——如果你对此感兴趣，可以查看。

> [**数据模拟**](https://medium.com/@jarom.hulet/list/911e0d7f9188)

在本文中，我们将涵盖以下主题：

1.  设置模拟

1.  模拟你的选票影响你所在州的选举

1.  模拟你所在州影响整体选举

1.  估算你的选票决定总统选举的整体概率

1.  为什么（我认为）你应该仍然去投票

### 设置模拟方法

在我们进行模拟之前，我们需要设置好一切。我们需要考虑多个元素，所以我们将在这里逐一介绍。

*你的选票要影响选举需要发生什么？*

要让你的选票决定总统选举，需要发生两件事——（1）你的选票需要成为你所在州候选人的决定性选票，并且（2）你的州需要为你候选人提供足够的选举人票以赢得总统职位。我们将分别模拟这两点，然后在最后将它们结合起来。

*模拟需要哪些输入？*

我们需要对模拟的多个输入及其估计进行多次输入：

![模拟输入 - 图片由作者提供](img/104c4ae673f8766415346c1c42bd8d71.png)

模拟输入 - 图片由作者提供

*代码设置*

代码设置将包含两个相互交互的类。第一个类将为每个州提供一个实例。它将存储与单个州选举相关的方法和属性——这个类将被称为‘state’。第二个类将接受多个州实例作为属性，并将具有模拟州和全国选举所需的其他属性和方法——这个类将被称为‘simulate_elections’。

*模拟输出*

模拟将多次运行州和/或全国选举。主要输出将是你的选票影响选举（州或全国，取决于我们当时正在模拟的哪一个）的次数与总模拟次数之比。我们可以将此解释为你的选票影响全国选举的概率估计。

好的，随着模拟计划的制定，让我们开始编写代码，然后运行一些模拟！

### 模拟你的投票使州选情发生变化

对于总统选举，大多数州对总统的普选票实行“赢家通吃”。这仅仅意味着在州内获得多数选票的人将赢得整个州。缅因州和内布拉斯加州是例外，但在这篇文章中，我们将假设它们的行为与其他州一样。它们拥有相对较少的选举人票——只要我们不模拟缅因州或内布拉斯加州居民改变选举结果的可能性，我们的估计就不会太离谱（抱歉，缅因州和内布拉斯加州的读者们！）。

***你的投票使州选情发生变化的条件***

那么，在“赢家通吃”的假设下，你的投票要使一个州选情发生变化需要发生什么？实际上很简单：你的州在没有你的投票的情况下需要处于一个完美的平局。然后，你的投票进来，为你支持的候选人打破了这个平局。好的，现在我们明白了需要发生什么，让我们来了解一下如何估计一个完美平局的概率。

***通过模拟估计普选票平局的概率***

我们将在模拟中大量使用二项概率分布。这是一个非常酷的分布，如果你不熟悉它，我鼓励你去了解一下。这超出了本文的范围，所以这里不会详细介绍。

在模拟时，你通常至少需要做出一些简化的假设。在本节中，我将假设只有两个候选人（特朗普和哈里斯），那些没有投给他们的选票将投给另一方。在现实中，还有其他候选人会获得一些选票。但出于我们的目的，我们不会考虑他们。

对，让我们开始模拟吧！在模拟你的投票决定你州候选人的概率时，我们需要考虑多个组成部分。

我们在上一个部分中介绍了一个综合的输入列表。用于州模拟的输入是这个列表的一个子集，如下所示：

+   注册选民的数量

+   投票率

+   投票者投票给特定候选人的概率（哈里斯或特朗普）

+   你支持哪个候选人

*模拟选民数量*

我们首先需要模拟实际投票的注册选民数量。为此，我们可以使用二项分布。在模拟选民数量时，我们将注册选民的数量作为 n，将历史投票率作为成功的概率。这将根据二项分布提供的概率给我们一个随机的选民数量。

![模拟选民投票率 - 图片由作者提供](img/b487674c6fd229863199693ab9a1d78b.png)

模拟选民投票率 – 图片由作者提供

让我们快速做一个例子——我住在伟大的德克萨斯州，我们这里有 1720 万注册选民，历史投票率为 58%。以下是 10 次模拟选民数量的样子：

![模拟德克萨斯州总投票数 - 图片由作者提供](img/37b1f88bb9b6e676dcbfe13d5088360a.png)

模拟德克萨斯州总投票数 - 图片由作者提供

使用二项分布听起来有点复杂；为什么我们不能简单地用注册选民数乘以历史投票率（对于德克萨斯州，这将等于 1720 万*0.58）呢？这种方法的主要问题是，对于我们的每个模拟选举，我们都会有完全相同的选民数量。这是一个问题，因为我们是如何定义赢得一个州的。必须有平局，并且我们的票必须打破平局。如果选民数量总是相同的，选民数量总是奇数或偶数。如果数量是奇数，我们永远不会左右选举（因为不可能有平局）！这将搞砸我们的模拟——随机模拟注册选民数量可以避免这个陷阱，并且也更符合现实。

让我们快速通过一个例子来解释为什么如果投票人数为奇数，你就无法左右选举结果。让我们以 99 这个奇数作为例子。在一个几乎完美的分裂中，49 人投了你候选人的票，而 50 人没有。如果你然后为你候选人投票，你将导致平局，而不是摇摆（我们不会在这里讨论如何解决平局的问题）！如果情况相反，50 票给你候选人，49 票不。你的候选人已经获胜，你的票仍然不能左右该州。无论如何，在你到达投票站之前，奇数投票人数将剥夺你左右选举的力量！

*模拟州级选举*

好的，我们现在有了一种模拟投出票数的方法。我们的下一个任务是确定你所在州的普选结果导致平局的概率。我们需要做的第一件事是将我们的民调数字重新缩放，以适应我们的“两党”假设。

让我们回到德克萨斯州，举一个模拟特朗普（共和党）得票数的例子。在撰写本文时，特朗普的得票率为 50%，哈里斯的得票率为 46%。由于我们的两党假设，我们必须将这些数字缩放，使它们相加等于 100%，否则我们的模拟将不准确。进行这种计算的步骤很简单——下面是一个说明。

![缩放计算示例 - 图片由作者提供](img/a27c7861a3d701ffdf72e7fc275ac1ec.png)

缩放计算示例 - 图片由作者提供

好的，随着我们的民调数字重新调整，我们现在有了估计平局概率所需的一切。有多种方法可以做到这一点，最简单且计算效率最高的方法是使用二项概率质量函数。它本质上与二项概率分布相反。对于二项概率质量函数，我们输入**成功次数**（在这种情况下，达到平局的所需票数）、**总试验次数**（投票数）和**成功概率**（调整后的民调数字），然后它返回特定结果的概率。我们得到的概率是我们州精确平局的概率！

![使用二项概率质量函数模拟平局的概率 - 图片由作者提供](img/4926835dc694e87a43385f2f5084de8e.png)

使用二项概率质量函数模拟平局的概率 - 图片由作者提供

好的，我们已经走过了模拟一个州选举的所有逻辑。这已经有很多设计讨论了，让我们写一些 Python 代码，并最终模拟我们州选举摇摆的概率！

本文摘录了本仓库中的代码库：[Simulation GitHub 链接](https://github.com/jaromhulet/swinging_election_simulation/tree/main) – 欢迎修改并运行你自己的模拟 😁！

下面是‘state’类的代码：

```py
import numpy as np
from scipy.stats import binom

class state():

    def __init__(self,
                 state_abbrv,
                 elect_votes,
                 reg_voters,
                 voter_turn_out,
                 vote_prob_dem,
                 vote_prob_repub,
                 party,
                 exclude_odd_vote_results = False):

        '''
            state_abbrv (str)      : state abbreviation
            elect_votes (int)      : number of electoral votes that state has
            reg_voters (int)       : number of registered voters in state
            voter_turn_out (float) : percent of registered voters that vote
            vote_prob_dem (float)  : probability that a single voter
                                     votes for the democrate candidate
            vote_prob_rep (float)  : probability that a single voter
                                     votes for the republican candidate
            party (str)            : the party of the potential swing voter
                                     'rep' or 'dem'                                
        '''

        self.state_abbrv = state_abbrv
        self.elect_votes = elect_votes
        self.reg_voters = reg_voters
        self.voter_turn_out = voter_turn_out
        self.vote_prob_dem = vote_prob_dem
        self.vote_prob_repub = vote_prob_repub
        self.party = party
        self.exclude_odd_vote_results = exclude_odd_vote_results

        # scale poll numbers for two-party assumption
        sum_dem_rep = self.vote_prob_dem + self.vote_prob_repub

        if self.party == 'dem':
            self.vote_prob = self.vote_prob_dem / sum_dem_rep
        else:
            self.vote_prob = self.vote_prob_repub / sum_dem_rep

        # simulate the number of voters that turn out
        self.actual_voters = np.random.binomial(n = self.reg_voters,
                                                p = self.vote_prob)            

        return

    def simulate_election(self):

        '''
            Simulates an election by simulating the vote of each 
            voting registered voter in the state.  Assumes popular 
            vote winner takes all electoral points

            output
                elect_points_won (int) : if the candidate wins the state, this is 
                                         the self.elect_votes else, it is 0        
        '''

        votes_for_candidate = np.random.binomial(1, self.vote_prob, self.actual_voters)

        # see if votes for candidate is greater than 50% of actual voters
        if np.sum(votes_for_candidate) > 0.5*self.actual_voters:
            return self.elect_votes
        else:
            return 0

    def simulate_votes(self):

        '''
            Simulates the votes from a state election. If state would
            be lost without resident's vote and won with it, then
            the resident will swing the state's vote.

            input:
                no explicit inputs - uses multiple class attributes

            output:
                swing_vote (bool) : True if resident's vote would swing the
                                    election, False otherwise

        '''
        # if actual_voters is odd, there is no chance of swinging the election
        if (self.actual_voters % 2 != 0) and (self.exclude_odd_vote_results):
            swing_vote = False
            return swing_vote

        # calculate probability of a tie using binomial distribution
        prob_of_tie = binom.pmf(int(self.actual_voters*0.5), self.actual_voters, self.vote_prob)
        rand_num = np.random.rand()

        if rand_num <= prob_of_tie:
            swing_vote = True
        else:
            swing_vote = False

        return swing_vote
```

如我之前提到的，‘election_simulation’类的主要属性是一个包含‘state’类实例的字典。以下是如何设置该字典的示例（完整的字典，包含所有州，可以在 GitHub 仓库中找到）。

```py
state_dict = {
    'AL': state(state_abbrv='AL', elect_votes=9, reg_voters=2499000, voter_turn_out=0.454, vote_prob_dem=0.35, vote_prob_repub=0.63, party = 'dem'),
    'AK': state(state_abbrv='AK', elect_votes=3, reg_voters=597000, voter_turn_out=0.429, vote_prob_dem=0.40, vote_prob_repub=0.56, party = 'dem'),
    'AZ': state(state_abbrv='AZ', elect_votes=11, reg_voters=4543000, voter_turn_out=0.619, vote_prob_dem=0.49, vote_prob_repub=0.50, party = 'dem'),
    'AR': state(state_abbrv='AR', elect_votes=6, reg_voters=1631000, voter_turn_out=0.434, vote_prob_dem=0.32, vote_prob_repub=0.64, party = 'dem')
    }
```

下面是‘simulate_election’类的代码。这个类的工作核心是‘simulate_multiple_times’方法，它多次模拟全国或州（或两者）的选举。我将使用这个方法来创建本文中的所有选举模拟。

```py
class simulate_election():

    def __init__(self,
                 state_dict,
                 resid_state,
                 elect_votes_to_win = 270):

        '''
            state_dict (dictionary) : list of instances of state class
            resid_state (str)       : state abbreviation for the single 
                                       potential swing vote
            elect_votes_to_win (int) : number of electoral votes to win
                                       default to 270

        '''

        self.state_dict = state_dict
        self.resid_state = resid_state
        self.elect_votes_to_win = elect_votes_to_win

        return

    def simulate_national_election(self):

        '''
            Simulates a popular election for each state and adds up
            electoral votes for candidate. Determines if the candidate
            loses without resident's state and wins with it. This is 
            a pre-requisite to the resident swinging the overall
            election

            input:
                no explicit input, but uses state_dict, resid_state
                elect_votes_to_win attributes

            output:
                swing_election (bool) : True if resident's state would
                                        swing election

        '''

        won_elect_votes = 0

        # simulate election for each state
        for state in self.state_dict.values():

            # skip simulation for resident's state
            if state != self.resid_state:
                state_elect_votes = state.simulate_election()
                won_elect_votes += state_elect_votes

        # determine of candidate loses with resident's state's electoral votes and winds with it
        loss_without_resid_state = won_elect_votes <= self.elect_votes_to_win
        win_with_resid_state = won_elect_votes + self.state_dict[self.resid_state].elect_votes >= self.elect_votes_to_win

        if  loss_without_resid_state and win_with_resid_state:
            swing_election = True
        else:
            swing_election = False

        return swing_election

    def simulate_state_election(self):

        '''
            Simulates the resident's state election and 
            determines if the resident's vote could swing
            the election.

            inputs
                no direct inputs, uses multiple class attributes

            output:
                swing_state (bool) : True if resident's vote
                                     could swing election False
                                     if not

        '''
        resident_state = self.state_dict[self.resid_state]

        swing_state = resident_state.simulate_votes()

        return swing_state

    def simulate_overall_election(self):

        '''
            Runs the state election and then the national election
            identifies if a single vote swung the entire election

            inputs
                no direct inputs, uses multiple attributes

            output
                swing_overall_election (bool) : True means a single vote 
                                                swung the election, false
                                                means that it did not
        '''
        state_swing_election = self.simulate_national_election()

        vote_swing_state = self.simulate_state_election()

        if state_swing_election and vote_swing_state:
            swing_overall_election = True
        else:
            swing_overall_election = False

        return swing_overall_election

    def simulate_multiple_times(self,
                                iters,
                                sim_type):

        '''
            Runs individual simulations multiple times.

            inputs
                iters (int) : number of simulations to run
                sim_type (str) : indicates what kind of simulation
                                 should be run - acceptable values are
                                 'state', 'national' and 'both'

        '''

        if sim_type == 'state':
            sim_func = self.simulate_state_election

        elif sim_type == 'national':
            sim_func = self.simulate_national_election

        elif sim_type == 'both':
            sim_func = self.simulate_overall_election

        election_results = []
        for _ in range(iters + 1):
            iter_result = sim_func()
            election_results.append(iter_result)

        swing_pct = (sum(election_results) / len(election_results))*100

        return election_results
```

最后，下面是实际运行状态模拟所使用的代码。这个代码为每个州居民运行模拟。结果是预测你的一票可能会影响某个州选举的概率。

```py
from state_info_dem_reps import states_dict
import election_simulations as sim

state_abbreviations = ['AL', 'AK', 
    'AZ', 'AR', 'CA', 'CO', 'CT', 'DE', 'FL', 'GA',
    'HI', 'ID', 'IL', 'IN', 'IA', 'KS', 'KY', 'LA', 'ME', 'MD',
    'MA', 'MI', 'MN', 'MS', 'MO', 'MT', 'NE', 'NV', 'NH', 'NJ',
    'NM', 'NY', 'NC', 'ND', 'OH', 'OK', 'OR', 'PA', 'RI', 'SC',
    'SD', 'TN', 'TX', 'UT', 'VT', 'VA', 'WA', 'WV', 'WI', 'WY'
]

swinging_states_df = pd.DataFrame()

for abbrv in state_abbreviations:

    print(f'running {abbrv}')
    test_sim = sim.simulate_elections(states_dict,
                                        abbrv)

    swing = test_sim.simulate_multiple_times(50000000, 'state')

    temp_swing_prob = (sum(swing) / len(swing))

    print(f'prob of swing = {temp_swing_prob}') 
```

直觉上，似乎（1）投票率相等并且（2）投票数达到完美的平局是非常不可能的。而且……我们的直觉是正确的！我为每个州民主党选民和共和党选民运行了 5 亿次模拟（在我的小型 PC 上花费了相当长的时间 😐），在超过 50 亿次的模拟中，没有一个州选举出现了摇摆。

因此，从这一点我们知道，要影响一个州（概率小于 1/50mm）的可能性极低，但我们仍然不知道具体的概率，而且我没有足够的计算能力来运行足够的模拟以观察一些波动。我决定进行直接的概率计算而不是基于模拟的计算。为此，我通过乘以投票率和注册选民总数来估算总选民数——在这个步骤中，我放宽了均匀投票率的假设。然后，我使用了二项概率质量函数来计算投票完全平局的概率。下面是进行这一计算的代码：

```py
from scipy.stats import binom

# code to calculate probability of swinging state without simulation
def calc_swing_prob(state, _50_prob = False):

    voters = int(state.reg_voters*state.voter_turn_out)
    votes_needed_to_win = int(0.5*voters)

    # scale poll numbers for two-party assumption
    sum_dem_rep = state.vote_prob_dem + state.vote_prob_repub

    if state.party == 'dem':
        vote_prob = state.vote_prob_dem / sum_dem_rep
    else:
        vote_prob = state.vote_prob_repub / sum_dem_rep     

    if _50_prob:
        vote_prob = 0.5

    prob_of_tie = binom.pmf(votes_needed_to_win, voters, vote_prob)

    return prob_of_tie
```

Python 浮点数在 1e-324 之后四舍五入为零（这非常小），所以任何小于这个值的都会返回 0。正如您可以从下表看到的那样，除了少数几个州外，所有州的概率都被四舍五入为零。鉴于仍然有很多零，我决定计算如果选民投票给你候选人的概率正好是 50%时，影响一个州的概率。这是影响一个州的最佳情况/最高概率情况。这给出了更高的影响一个州的概率。但一个精确的 50/50 民调是非常不可能的，而且，更糟糕的是，对这个分割的微小变化也会有巨大的影响。例如，在爱荷华州（IA），选民投民主党票的缩放概率是 50.5%，这将从精确 50%的 0.0007（概率）提高到 1.77E-322 😲！
