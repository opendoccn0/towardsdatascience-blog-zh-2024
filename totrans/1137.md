# 你不知道的 Python Secrets

> 原文：[`towardsdatascience.com/the-secrets-of-python-secrets-05e00ad426a2`](https://towardsdatascience.com/the-secrets-of-python-secrets-05e00ad426a2)

![由 Tayeb MEZAHDIA 在 Pixabay 提供的图片](img/d6af884496ed2563a527255181b1b8b5.png)

图片由 [Tayeb MEZAHDIA](https://pixabay.com/users/tayebmezahdia-4194100/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3037639) 在 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=3037639) 提供

如果你从事数据科学和分析领域的工作，我猜你一定像我一样大量使用 Python 的 `random` 模块。确实，当我们需要做一些模拟、数据采样和各种各样的统计算法时，它非常有用。

然而，Python 中还有一个名为 `secrets` 的内置模块，我相信它远不如 `random` 模块为人所知。它几乎与 `random` 做的事情相同。甚至有一些函数名称完全相同。

为什么会有这样一个模块？我们应该在什么情况下使用 `secrets` 但不使用 `random`？请跟随这篇文章，以获得答案。

在所有这些之前，与我的其他大多数文章不同，没有名为 "安装" 的部分。`secrets` 模块是 Python 内置的。因此，我们可以直接使用它，无需担心安装问题。

## 1. 安全生成随机数

![由 AndreasAux 在 Pixabay 提供的图片](img/4e1bb7a78b6f3e8934fa190e7c92d775.png)

图片由 [AndreasAux](https://pixabay.com/users/andreasaux-148268/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=442544) 在 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=442544) 提供

让我们来看看 Secrets 模块中的一些基本随机函数。然后，我会解释为什么在某些情况下我们不应该使用 `random`。

### 1.1 随机选择

Secrets 模块中的 `choice()` 函数帮助我们从一个序列中选择一个项目，例如一个列表。

```py
characters = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h']
secrets.choice(characters)
```

![图片](img/7e8f01b4d4815d57d19f75d62762b37c.png)

当然，如果我们再次运行该函数，结果很可能是不同的，或者有 1/8 的机会得到相同的结果，哈哈。

![图片](img/cb8719a30fbb59c2e84aaf2a6e1dd3ad.png)

事实上，Python 中的字符串也是一个序列。因此，以下在结果和概率方面是等效的。

![图片](img/9a50c68c661b0f3a378bd395f69d176c.png)

你可能会注意到，这与 "random" 模块中的 `choice()` 函数非常相似。

![图片](img/a9de04ccece2ef84b7ba85b2fd47e19f.png)

### 1.2 范围内的随机整数

我们可以使用 `randbelow()` 函数从一个范围内生成一个整数。在下面的示例中，将在范围 0, 100) 内生成一个随机整数。换句话说，一个从 0（包含）到 100（不包含）的整数。

```py
secrets.randbelow(100)
```

![图片这个函数与 "random" 模块中的 `randrange()` 和 `randint()` 函数非常相似。```pyrandom.randrange(100)# ORrandom.randint(0,99)```![](img/c320e7b7eb70e3ce6e32872a1f64cd4a.png)

请注意，在函数`randint(a,b)`中，b 是包含的。

### 1.3 具有特定位的随机数

函数`randbits()`帮助我们生成具有特定位的随机数。例如，如果我们想要一个 16 位的数字，这意味着它是 2¹⁶=65,535。所以，这个数字不会超过 65,535。

```py
# 2¹⁶ in decimal it means 0 - 65535
secrets.randbits(16)
```

![](img/4ee2481d062e74418df24def056dfb7a.png)

当然，"random"模块也有一个等效的功能。

![](img/5e27c6157b8516445ea568c8fd096ea8.png)

现在，是时候回答这个问题了：

## 2. 为什么以及何时应该使用"secrets"？

![Image by Werner Moser from Pixabay](img/dd11a697b6430295304e4b7571598ba1.png)

图片由 [Werner Moser](https://pixabay.com/users/pixelcreatures-127599/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=265130) 在 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=265130) 提供

先说缺点，"secrets"模块生成的随机数可能比"random"模块表现得更差。那么，为什么我们需要使用"secrets"？

### 2.1 "random"模块是假随机

在"random"模块中，你可能知道在我们开始生成任何随机数之前可以使用"seed"。请看下面的例子。

```py
random.seed(10)
print(random.random()) 
```

现在，如果我们运行这个函数两次，我们将得到两个不同的浮点数。这两个数字看起来相当随机。然而，如果我们将种子重置为之前使用的相同值，我们就可以得到两个相同的数字！

![](img/4c50805e1453864a9084fd7083cecc5d.png)

基本上，种子是生成一个"内部状态"的标准。这个内部状态将被用来初始化一系列伪随机数生成器。

想象一下有一个数字列表已经被确定，程序只是逐个输出这些数字。这些数字看起来相当随机。至少对我们人类来说，我们称之为随机。然而，我们也可以说它是假随机，或者说模拟随机。

### 2.2 "secrets"模块提供真正的随机性

与"random"模块不同，"secrets"模块提供了真正的随机性。后者利用操作系统资源来获取真正的随机性。通常，这来自硬件级别的噪声，可能来自以下系统之一。

1.  热噪声 – 由于温度，导体中电子的随机运动。

1.  时钟抖动 – 硬件时钟信号时间的不规则变化。

1.  内存访问时间 – 读取或写入数据到内存所需的时间，这在微观层面上总是波动。

因此，这种硬件级别的噪声是完全不可预测和不可复制的。

### 2.3 何时使用"random"或"secrets"？

> **目的**

`secrets`被设计用来生成加密安全的随机数。

`random`被设计用来生成用于模拟和其他非安全场景的随机数。

> **安全性**

`secrets` 从硬件级别的噪声中生成随机数，这些随机数是安全和不可预测的。

`random` 从伪随机数生成，如果有人知道种子，它就可以被预测，这是不安全的。

> **用例**

`secrets` 可以用于生成令牌、密码和其他敏感对象。

`random` 可以用于模拟、游戏、数据分析和其他一般用途。

> **可重现性**

`secrets` 生成的对象是不可重现的。

如果我们知道“种子”，`random` 生成的对象是可重现的。

> 性能

`secrets` 在生成大量随机对象时可能会较慢。

`random` 通常更快，这使得它适合生成大量对象。因此，它通常用于数据分析场景。

## 3. 样例用例

![Image by Davie Bicker from Pixabay](img/ead894930b929c8a4591909ba720e0aa.png)

图片由 [Davie Bicker](https://pixabay.com/users/bluebudgie-4333174/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2652011) 提供，来自 [Pixabay](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2652011)

现在，让我们看看`secrets`模块的一些样例用例。

### 3.1 生成复杂密码

如果你曾经使用过像 LastPass 这样的密码管理软件，或者甚至是 Chrome 浏览器本身，这些工具可以为我们生成一个随机的安全密码。

例如，在一个场景中，我们需要生成一个安全的密码，它必须

+   包含数字和字母

+   至少 8 个字符长度

+   至少包含一个小写字母、一个大写字母和一个数字。

函数可以写成以下形式。

它首先需要确保长度大于 8，如果不是，将会引发错误。

```py
if length < 8:
    raise ValueError("Password length must be at least 8 characters")
```

然后，让我们将一个小写字母、一个大写字母和一个数字放入字符列表中。如果你担心这些必需的字符在特定位置，请暂时放下你的疑问。我们稍后会解决它。

```py
password = [
    secrets.choice(string.ascii_lowercase),
    secrets.choice(string.ascii_uppercase),
    secrets.choice(string.digits)
]
```

然后，让我们定义一个所有可以作为生成密码候选字符的字符的超集。

```py
alphabet = string.ascii_letters + string.digits
```

然后，让我们从这个候选集中随机选择字符，以组成密码的其余长度。请注意，我们已经有 3 个字符了，所以我们只需要选择`length - 3`个字符。

```py
password += [secrets.choice(alphabet) for _ in range(length - 3)]
```

现在，最重要的步骤是在输出之前对这些字符进行洗牌。这是为了保证所有字符的位置都是随机的。

```py
secrets.SystemRandom().shuffle(password)
```

最后，我们可以将所有字符连接成一个字符串并返回它。

```py
return ''.join(password)
```

为了你的方便，这个函数的代码如下。

```py
import string
import secrets

def generate_secure_password(length):
    if length < 8:
        raise ValueError("Password length must be at least 8 characters")

    # Ensure at least one lowercase, one uppercase, and one digit
    password = [
        secrets.choice(string.ascii_lowercase),
        secrets.choice(string.ascii_uppercase),
        secrets.choice(string.digits)
    ]

    # Define character sets
    alphabet = string.ascii_letters + string.digits

    # Add more characters to meet the required length
    password += [secrets.choice(alphabet) for _ in range(length - 3)]

    # Shuffle the list to ensure randomness
    secrets.SystemRandom().shuffle(password)
    return ''.join(password)

# Example usage:
print(generate_secure_password(8))
```

![图片](img/d8843a09e460f13565af86b75f673a1e.png)

如果我们需要一个更长的密码，比如 30 个字符，它也能很好地完成这项任务。

```py
print(generate_secure_password(30))
```

![图片](img/4248de4734a6563aa44a5925ea83f65a.png)

### 3.2 生成 URL 安全的令牌

另一个典型的用例是生成一个 URL 安全的令牌。它是 URL 安全的，因此可以直接在 URL 中使用支持的字符。换句话说，令牌保证可以放入地址字段，并且不需要 URL 编码。

```py
url = 'https://example.com/token=' + secrets.token_urlsafe(32)
```

![](img/1b1c94fc4dbd6908de1ae98ae6f3f758.png)

## 摘要

![Image by Luisella Planeta LOVE PEACE 💛💙 from Pixabay](img/55393b4ecd8bf5cdf83e401359e0d9b4.png)

图片由[Luisella Planeta LOVE PEACE 💛💙](https://pixabay.com//?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2227857).com/users/sweetlouise-3967705/?utm_source=link-attribution&utm_medium=referral&utm_campaign=image&utm_content=2227857)来自 Pixabay 提供

在本文中，我介绍了 Python 内置的`secrets`模块。它可以提供密码学安全的随机数、选择和其他我们在编程中需要的随机性。

我认为主要的要点应该是伪随机数和密码学安全随机数之间的区别。前者的代表是`random`模块，而`secrets`则是后者。我们应该理解`random`提供更好的、更快的和可重复的随机性，而`secrets`提供安全和不可预测的随机性，可用于密码和安全令牌生成。

希望这能帮到您！
