# 使用 SOLID 解决 Python 中的网球重构挑战

> 原文：[`towardsdatascience.com/solving-a-tennis-refactoring-challenge-in-python-using-solid-f1282f85e7e0`](https://towardsdatascience.com/solving-a-tennis-refactoring-challenge-in-python-using-solid-f1282f85e7e0)

![Photo by Lucas Davies on Unsplash](img/b33bd150749055d787beedeb37717570.png)

Photo by [Lucas Davies](https://unsplash.com/@lucas_davies?utm_source=medium&utm_medium=referral) on [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)

### 简介

代码重构挑战在软件工程师中广为人知，但在数据科学家中则不那么常见，尽管数据科学家也可以从练习此类挑战中受益良多。通过练习这些挑战，尤其是在应用 SOLID 原则时，你将学会如何编写更好的代码；模块化、高质量且面向对象的代码。作为数据科学家掌握 SOLID 原则可以显著提高数据科学项目的质量和可管理性。这在大多数数据科学家都是统计学家和数学家出身的团队中尤为重要，他们可能比软件工程师对编程基础的了解要少。

在线上有许多重构挑战。也许最著名的一个是 [Gilded Rose Kata](https://github.com/emilybache/GildedRose-Refactoring-Kata)。另一个有趣的重构 kata 是 [Tennis Refactoring Kata](https://github.com/emilybache/Tennis-Refactoring-Kata)，我们将在本文中解决它。

> 这些挑战通常被称为 kata，在“重构 kata”的背景下，“kata”一词借用了武术的概念，其中它指的是一种结构化的练习程序。在武术中，kata 是一系列重复练习以提高技能和流畅性的动作和技巧。

![`github.com/emilybache/Tennis-Refactoring-Kata (MIT license)`](img/4c31b42a589c4d5e42583ff1712f469b.png)

[`github.com/emilybache/Tennis-Refactoring-Kata`](https://github.com/emilybache/Tennis-Refactoring-Kata) (MIT license)

前往 [`github.com/emilybache/Tennis-Refactoring-Kata`](https://github.com/emilybache/Tennis-Refactoring-Kata) 并在右上角的绿色按钮中选择“使用作为模板”。

复制模板并进入您的终端中的仓库。然后，在 *python* 目录下，*创建一个虚拟环境并安装依赖项。要测试一切是否正常工作，请运行 *pytest*。您可以将以下命令复制粘贴到您的终端中。

```py
cd python
python -m venv .venv
source .venv/bin/activate # on mac or linux
# .venvScriptsactivate # on windows
pip install -r requirements.txt
pytest
```

![[Screenshot by Author]](../Images/40827a284bfc8ad27af51c1a1b97704d.png)

[Screenshot by Author]

您终端的输出应类似于上面提供的截图。

> 对上面显示的终端感兴趣？请查看下面的文章！
> 
> [**如何在 2024 年为数据科学设置您的 Macbook**](https://medium.com/mlearning-ai/how-to-setup-your-macbook-for-data-science-in-2024-43903ac40d4a)

在开始时，有 6 个`*tennis.py*`文件。每个文件代表显示网球比赛分数的不同解决方案。网球有一种相当不寻常的计分表示方式。一场网球比赛由*sets*组成，而*sets*又由 __game*组成，在游戏中你可以得分。这个挑战仅关于在单个 _game_ 内表示分数。

+   没有得分时，你的分数被称为*Love*。

+   得到一分后，你的分数是*Fifteen*。

+   得到两分后，你的分数是*Thirty*。

+   得到三分后，如果你的对手也得了三分，你称之为*deuce*。

+   在得到四分或更多，并且与对手的分数差为两分后，你赢得了比赛。

+   在得到四分或更多，并且与对手的分数差为一分后，你就有*advantage*。

+   在得到四分或更多，并且与对手的分数相等后，你称之为*deuce*。

此外，还有两个文件，`_tennis*test.py*`和`_tennis*unittest.py*`，它们提供了测试来检查`*tennis.py*`文件中的逻辑是否有效。一开始，所有测试都应该通过（如之前运行`pytest`时所见）。

通常，目标是逐个重构每个`*tennis.py*`文件。然而，在一篇文章中处理六个 Python 文件的重构过于广泛，所以我们将介绍一个遵循 SOLID 原则的解决方案，这些原则是良好编码结构的基础。

> 不熟悉 SOLID 原则？请查看 Ugonna Telma 这篇优秀的文章：
> 
> [**图片中的 S.O.L.I.D 原则**](https://medium.com/backticks-tildes/the-s-o-l-i-d-principles-in-pictures-b34ce2f1e898)

### 定义网球比赛

让我们从网球比赛的高抽象开始。网球比赛是一种双队比赛的形式。在这里我们使用双队而不是双打，因为网球也可以双打（例如，padel 默认是双队而不是双打）。

我们可以定义一个双队比赛如下：

```py
from abc import ABC, abstractmethod

class TwoTeamGame(ABC):
    def __init__(
        self,
        team1_name: str,
        team2_name: str,
        team1_points: float = 0,
        team2_points: float = 0,
    ):
        self.team1_name = team1_name
        self.team2_name = team2_name
        self.team1_points = team1_points
        self.team2_points = team2_points
```

接下来，让我们定义一个网球比赛：

```py
class TennisGame1(TwoTeamGame):
    def __init__(self, team1_name: str, team2_name: str):
        super().__init__(team1_name, team2_name)
```

从`_tennis*unittest.py*`中我们可以看到，`TennisGame`应该有两个方法：`won_point(team_name: str)`和`score()`：

```py
class TennisGame1(TwoTeamGame):
    def __init__(self, team1_name: str, team2_name: str):
        super().__init__(team1_name, team2_name)

    def won_point(self, team_name: str):
        ...

    def score(self) -> str:
        ...
```

### 实现计分策略

让我们从`won_points(team_name)`开始。这个方法相当简单。你将一个队伍的名称传递给`team_name`，那么这个玩家的分数应该增加一分。然而，我们得从更高的抽象层次来思考，以应用 SOLID 原则。

我们可以将`won_points`视为使用某种计分策略。

```py
from abc import ABC, abstractmethod

class TwoTeamScoringStrategy(ABC):
    @abstractmethod
    def update_score(
        self, game: TwoTeamGame, team_name: str,
    ):
        pass
```

我们将计分策略从`won_points`方法中提取出来，是为了遵循 SOLID 的*open/closed*原则。通过从`won_points`中提取计分策略，我们可以轻松地交换或更改计分策略，而无需修改`won_points`本身。

让我们创建一个`StandardTennisScoring`：

```py
class StandardTennisScoring(TwoTeamScoringStrategy):
    def update_score(
        self,
        game: TwoTeamGame,
        team_name: str,
    ):
        if game.team1_name == team_name:
            game.team1_points += 1
        elif game.team2_name == team_name:
            game.team2_points += 1
        else:
            raise ValueError("Invalid team name")
```

要将此实现到`won_point`方法中，我们应该将计分策略传递给`TennisGame`类，并在`won_point`中调用`StandardTennisScoring`的`update_score`方法：

```py
# DISCLAIMER:
# you should never initiate a class instance as the default argument
# we only do this is the article to pass the given tests without modyifing them

class TennisGame1(TwoTeamGame):
    def __init__(
        self,
        team1_name: str,
        team2_name: str,
        score_strategy: TwoTeamScoringStrategy = StandardTennisScoring(),
        score_reperesentation: TwoTeamScoreRepresentation = TennisScoreRepresentation(),
    ):
        super().__init__(team1_name, team2_name)
        self.score_strategy = score_strategy
        self.score_representation = score_representation

    def won_point(
        self,
        team_name: str,
    ):
        if team_name == self.team1_name:
            self.score_strategy.update_score(game=self, team_name=team_name)
        elif team_name == self.team2_name:
            self.score_strategy.update_score(game=self, team_name=team_name)
        else:
            raise ValueError("Invalid team name")

     def score(self):
        ...
```

### 实现比分表示

现在我们唯一剩下的事情是实现 `score()` 方法。让我们首先考虑一个抽象类来表示双打比赛的比分。为了表示比分，我们需要能够访问比赛的比分，所以让我们确保 `game` 是 `represent_score` 方法的参数。

```py
class TwoTeamScoreRepresentation(ABC):
    @abstractmethod
    def represent_score(self, game: TwoTeamGame) -> str:
        pass
```

首先，快速回顾一下哪些单词与哪些点数相关：

+   0: *Love*

+   1: *Fifteen*

+   2: *Thirty*

+   3: *Forty* 或 *Deuce*

+   > 4: *Deuce*，*Advantage* 或 *win*（因为我们只表达得分最多的选手的比分）

当我们思考网球比赛时，有三种情况可以表示比分：

+   两位选手的得分相同。

+   两位选手得分相同，或者一位选手得分更多，但至少有一位选手得分超过三个点（然后，有赢得比赛的可能性，以及 *advantages* 和 *disadvantages*）。

+   一位选手的得分比另一位选手多，但没有人超过三个点

```py
class TennisScoreRepresentation(TwoTeamScoreRepresentation):
    def represent_score(self, game: TwoTeamGame) -> str:
        if game.team1_points == game.team2_points:
            return ...
        if max(game.team1_points, game.team2_points) >= 4:
            return ...
        return ...
```

让我们为指定的三种情况创建类。要了解比分应该如何表示，我们必须看看在 _tennis*unittest.py* 中如何指定测试。

```py
#(team1_score, team2_score, score_representation, team1_name, team2_name)
(2, 2, "Thirty-All", 'player1', 'player2'),
(3, 3, "Deuce", 'player1', 'player2'),
(4, 4, "Deuce", 'player1', 'player2'),
(1, 0, "Fifteen-Love", 'player1', 'player2'),
(4, 2, "Win for player1", 'player1', 'player2')
(4, 3, "Advantage player1", 'player1', 'player2'),
(14, 15, "Advantage player2", 'player1', 'player2'),
(14, 16, "Win for player2", 'player1', 'player2'),
```

```py
class TennisTieRepresentation(TwoTeamScoreRepresentation):
    def __init__(self, score_names: set[str] = ("Love", "Fifteen", "Thirty")):
        super().__init__()
        self.score_names = score_names

    def represent_score(self, game: TwoTeamGame) -> str:
        return {
            0: f"{self.score_names[0]}-All",
            1: f"{self.score_names[1]}-All",
            2: f"{self.score_names[2]}-All",
        }.get(game.team1_points, "Deuce")

class TennisEndGameRepresentation(TwoTeamScoreRepresentation):
    def represent_score(self, game: TwoTeamGame) -> str:
        point_difference = game.team1_points - game.team2_points
        leader = game.team1_name if point_difference > 0 else game.team2_name
        if abs(point_difference) == 1:
            return f"Advantage {leader}"
        else:
            return f"Win for {leader}"

class TennisNormalRepresentation(TwoTeamScoreRepresentation):
    def __init__(self, score_names: set[str] = ("Love", "Fifteen", "Thirty", "Forty")):
        super().__init__()
        self.score_names = score_names

    def represent_score(self, game: TwoTeamGame) -> str:
        return f"{self.score_names[game.team1_points]}-{self.score_names[game.team2_points]}"
```

如果我们在 `TennisScoreRepresentation` 中实现这些类，我们将得到以下代码：

```py
class TennisScoreRepresentation(TwoTeamScoreRepresentation):
    def __init__(
        self,
        tie_score: TwoTeamScoreRepresentation = TennisTieRepresentation(),
        end_game_score: TwoTeamScoreRepresentation = TennisEndGameRepresentation(),
        normal_score: TwoTeamScoreRepresentation = TennisNormalRepresentation(),
    ):
        self.tie_score = tie_score
        self.end_game_score = end_game_score
        self.normal_score = normal_score

    def represent_score(self, game: TwoTeamGame) -> str:
        if game.team1_points == game.team2_points:
            return self.tie_score.represent_score(game)
        if max(game.team1_points, game.team2_points) >= 4:
            return self.end_game_score.represent_score(game)
        return self.normal_score.represent_score(game)
```

### 将一切整合起来

现在我们完成了！让我们看看所有代码的组合。如果你在 *tennis1.py* 中有这段代码，并在终端中运行 *pytest*，所有测试都应该仍然通过。

```py
# tennis1.py
# of course, normally you might want to split this code into multiple
# files/modules

from abc import ABC, abstractmethod

class TwoTeamGame(ABC):
    def __init__(
        self,
        team1_name: str,
        team2_name: str,
        team1_points: float = 0,
        team2_points: float = 0,
    ):
        self.team1_name = team1_name
        self.team2_name = team2_name
        self.team1_points = team1_points
        self.team2_points = team2_points

class TwoTeamScoringStrategy(ABC):
    @abstractmethod
    def update_score(self, game: TwoTeamGame, team_name: str):
        pass

class StandardTennisScoring(TwoTeamScoringStrategy):
    def update_score(
        self,
        game: TwoTeamGame,
        team_name: str,
    ):
        if game.team1_name == team_name:
            game.team1_points += 1
        elif game.team2_name == team_name:
            game.team2_points += 1
        else:
            raise ValueError("Invalid team name")

class TwoTeamScoreRepresentation(ABC):
    @abstractmethod
    def represent_score(self, game: TwoTeamGame) -> str:
        pass

class TennisTieRepresentation(TwoTeamScoreRepresentation):
    def __init__(self, score_names: set[str] = ("Love", "Fifteen", "Thirty")):
        super().__init__()
        self.score_names = score_names

    def represent_score(self, game: TwoTeamGame) -> str:
        return {
            0: f"{self.score_names[0]}-All",
            1: f"{self.score_names[1]}-All",
            2: f"{self.score_names[2]}-All",
        }.get(game.team1_points, "Deuce")

class TennisEndGameRepresentation(TwoTeamScoreRepresentation):
    def represent_score(self, game: TwoTeamGame) -> str:
        point_difference = game.team1_points - game.team2_points
        leader = game.team1_name if point_difference > 0 else game.team2_name
        if abs(point_difference) == 1:
            return f"Advantage {leader}"
        else:
            return f"Win for {leader}"

class TennisNormalRepresentation(TwoTeamScoreRepresentation):
    def __init__(self, score_names: set[str] = ("Love", "Fifteen", "Thirty", "Forty")):
        super().__init__()
        self.score_names = score_names

    def represent_score(self, game: TwoTeamGame) -> str:
        return f"{self.score_names[game.team1_points]}-{self.score_names[game.team2_points]}"

class TennisScoreRepresentation(TwoTeamScoreRepresentation):
    def __init__(
        self,
        tie_score: TwoTeamScoreRepresentation = TennisTieRepresentation(),
        end_game_score: TwoTeamScoreRepresentation = TennisEndGameRepresentation(),
        normal_score: TwoTeamScoreRepresentation = TennisNormalRepresentation(),
    ):
        self.tie_score = tie_score
        self.end_game_score = end_game_score
        self.normal_score = normal_score

    def represent_score(self, game: TwoTeamGame) -> str:
        if game.team1_points == game.team2_points:
            return self.tie_score.represent_score(game)
        if max(game.team1_points, game.team2_points) >= 4:
            return self.end_game_score.represent_score(game)
        return self.normal_score.represent_score(game)

class TennisGame1(TwoTeamGame):
    def __init__(
        self,
        team1_name: str,
        team2_name: str,
        score_strategy: TwoTeamScoringStrategy = StandardTennisScoring(),
        score_representation: TwoTeamScoreRepresentation = TennisScoreRepresentation(),
    ):
        super().__init__(team1_name, team2_name)
        self.score_strategy = score_strategy
        self.score_representation = score_representation

    def won_point(
        self,
        team_name: str,
    ):
        if team_name == self.team1_name:
            self.score_strategy.update_score(game=self, team_name=team_name)
        elif team_name == self.team2_name:
            self.score_strategy.update_score(game=self, team_name=team_name)
        else:
            raise ValueError("Invalid team name")

    def score(self):
        return self.score_representation.represent_score(self)
```

也许你会想知道，当你也可以写一个实现所有功能并遵循在 _tennis*unittest.py* 中编写的测试的类时，所有这些类的用途是什么。原因是，通过遵循 SOLID 原则，我们可以轻松地交换整个实现中的任何部分，而无需更改或破坏现有代码。我们只需要为我们要更改的部分编写一些新代码。这几乎适用于代码的每个部分，因为每个类都是可交换的。

```py
# New score representation
class FrenchScoreRepresentation(TwoTeamScoreRepresentation):
    # Implementation for French score representation
    ...

# Injecting new strategies into the game
french_game = TennisGame1(
                    team1_name="T1", 
                    team2_name="T2", 
                    score_representation=FrenchScoreRepresentation()
)
```

### **结论**

通过应用 SOLID 原则，我们已经使用生产级别的代码结构解决了这个重构 kata。希望你现在能更好地理解如何应用 SOLID 原则；从定义一个类的更高抽象开始，并使该类的每个子类可互换，这样就可以通过依赖注入轻松调整和添加新功能。

想了解更多关于高质量 Python 代码的知识？请确保查看这些其他文章！

> [**如何通过学习这些专业人士来提升你的 Python 技能**](https://towardsdatascience.com/how-to-level-up-your-python-skills-by-learning-from-these-professionals-3e906b83f355)
> 
> [**6 Python 最佳实践，区分资深开发者与初级开发者**](https://towardsdatascience.com/6-python-best-practices-that-distinguish-seniors-from-juniors-84199d4cac3c)
