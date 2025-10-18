# 如何使用 Python 布隆过滤器仅用 77MB 存储和查询一亿个项目

> 原文：[`towardsdatascience.com/how-to-store-and-query-100-million-items-using-just-77mb-with-python-bloom-filters-6b3e8549f032`](https://towardsdatascience.com/how-to-store-and-query-100-million-items-using-just-77mb-with-python-bloom-filters-6b3e8549f032)

![以编程视角编程（图片由 ChatGPT 提供）](img/9f3b7721166d615975820ca36c8cce89.png)

以编程视角编程（图片由 ChatGPT 提供）

布隆过滤器是一种超级快速、内存高效的数据结构，具有许多应用场景。布隆过滤器回答一个简单的问题：集合中是否包含一个特定的值？一个好的布隆过滤器可以包含一亿个条目，只使用 77MB 的内存，并且仍然非常快速。它通过概率性实现这种不可思议的效率：当你询问它是否包含一个项目时，它可以以两种方式回答：**绝对不**或**可能是的**。

> 布隆过滤器可以**确定**地告诉你一个项目**不是**集合的成员，或者它**可能**是。

在这篇文章中，我们将了解布隆过滤器的工作原理，如何实现它，以及我们将探讨一些实际的应用案例。最后，你将拥有一个新工具来显著优化你的脚本！让我们开始编码！

* * *

## 在我们开始之前...

本文探讨了布隆过滤器的机制，并提供了一个基本的 Python 实现，以 6 个步骤说明其内部工作原理：

1.  何时使用布隆过滤器？特性和用例

1.  布隆过滤器是如何工作的？非代码解释

1.  如何添加值和检查成员资格？

1.  我该如何配置布隆过滤器？

1.  哈希函数扮演什么角色？

1.  在 Python 中实现布隆过滤器。

本文产生的代码在教育方面比在效率方面更有价值。如果你正在寻找一个优化、内存高效且高速的布隆过滤器，请查看**[bloomlib](https://pypi.org/project/bloomlib/)**；这是一个使用 Rust 实现的超级快速、易于使用的 Python 包，提供了布隆过滤器。更多信息**[在此](https://github.com/mike-huls/bloomlib)**。

```py
pip install bloomlib
```

* * *

## 1. 何时使用布隆过滤器？

布隆过滤器在速度和空间至关重要的场合非常有用。这在数据科学中尤为如此，但在处理大数据的其他情况下也是如此。想象一下，你有一个字典应用程序。每次用户提交一个单词时，我们都会执行一个**昂贵的数据库查询**。请注意，当用户输入错误时，这也会发生，例如。

> 仅添加一亿个字符串只使用了 77MB 的内存

在这种情况下，我们可以使用布隆过滤器来严重限制我们必须执行的查询数量，首先检查单词是否实际上存在。由于我们的布隆过滤器非常内存高效，我们可以简单地添加所有来自英语字典的单词。这样，我们就可以**快速检查**提交的单词**是否存在**，如果不存在，则避免执行昂贵的数据库查询！

*我已经通过添加一亿个字符串测试了**bloomlib**，发现它只使用了 77MB 的内存（5%的误报率）。相比之下，牛津词典只包含 273,000 个单词（少 366 倍）。*

> [**用两行 Python 代码应用多进程**](https://towardsdatascience.com/applying-python-multiprocessing-in-2-lines-of-code-3ced521bac8f)

* * *

### 特性

布隆过滤器具有独特的特性组合：

1.  **空间与内存高效**：布隆过滤器所需的存储空间比哈希表或集合等其他数据结构要少得多。

1.  **超级快速**：添加新项目或查找操作非常快，这对于性能关键型应用是有益的。

1.  **可扩展性**：过滤器可以处理大量元素，使其非常适合大数据应用。

1.  **便携性**：过滤器可以被序列化并保存。这样，布隆过滤器的状态可以在系统重启或分布式系统中保持。

* * *

### 实际应用案例

布隆过滤器独特的特性组合使它们在许多情况下非常方便：

1.  **数据去重**：它们用于识别大规模数据集中的唯一项目，通过快速过滤重复项来帮助数据清洗过程，从而节省处理时间和存储空间。

1.  **大数据处理**：Hadoop、Apache Spark 和其他大数据框架使用布隆过滤器来优化数据处理。

1.  **数据库查询**：有助于快速查询记录是否存在于数据库中，而无需实际查询数据库。

1.  **缓存过滤**：在查询慢速缓存之前，可以使用布隆过滤器来检查项目是否可能不在缓存中，这样可以节省时间。

1.  **拼写检查器**：用于快速检查一个单词是否在字典中。

1.  **网络应用**：在网络路由器中使用，以快速判断一个 URL 是否在恶意 URL 列表中。

> [**Python：**init**不是一个构造函数：Python 对象创建的深入探讨**](https://towardsdatascience.com/python-init-is-not-a-constructor-a-deep-dive-in-python-object-creation-9134d971e334)

* * *

## 2. 它是如何工作的？

布隆过滤器不存储整个对象，而是存储一个更简单的表示。想象一下，不是存储三维对象，而是存储照片。我们可以存储比三维对象多得多的二维照片。缺点是会丢失一些信息：“从顶部拍摄的照片，摩天大楼和金字塔的轮廓可能看起来相同；一个**”。

为了实现空间效率，布隆过滤器通过应用不同的哈希函数来简化对象，并将这些哈希函数的结果存储起来。它首先取一个大的位数组，初始时所有位都设置为 0。当向过滤器添加一个项目时，它会被多个哈希函数处理，每个哈希函数都会产生一个整数，这个整数将作为位数组的索引。这些索引处的位被设置为 1。

要检查一个元素是否在集合中，你只需将其通过相同的哈希函数，并查看这些位置上的所有位是否都是 1。如果是，则**有概率**该元素包含在集合中；如果不是，则**肯定**不在集合中。本文后面我们将更详细地探讨这在实际例子中的工作原理。

> [**SQL 中 UNION 和 JOIN 的区别是什么？**](https://towardsdatascience.com/what-is-the-difference-between-union-and-join-in-sql-c7cff3975ff4)

* * *

### 假阳性与配置

假阳性是指**布隆过滤器告诉你它可能包含该元素，但实际上并不包含**。在像布隆过滤器这样的概率数据结构中，这可能会发生，因为不同的元素可以产生相同的哈希值。

正如我们将在本文后面看到的那样，我们可以通过调整**位数组的长度**和**我们哈希值的次数**来“设置”假阳性发生的速率。增加任何一个都会降低假阳性的可能性，但也会对内存使用和速度产生后果。

* * *

## 3. 添加和获取值 – 演示示例

我们将通过初始化一个位数组来创建一个新的布隆过滤器。这个简单的例子有 5 个位，最初都设置为 0：

```py
[0 0 0 0 0]
```

* * *

### 添加值

为了将字符串 `"some_value"` 添加到过滤器中，我们需要对其应用多个哈希函数；在这个例子中，我们将使用两个。将 `"some_value"` 应用到第一个**哈希函数**的结果是整数 `3`。我们将使用这个索引并将位数组中相应的位设置为 1。

接下来，我们将对 "some_value" 应用第二个**哈希函数**，结果为 `12`。由于 12 大于我们位数组的长度，我们不得不对其进行取模：`12 % 5 = 2`，结果为我们的索引 `2`。我们将使用这个索引来设置索引 `2` 处的位：

![值被哈希为 3 和 4，我们将使用这些作为索引来在我们的位数组中翻转一个位（图片由作者提供）](img/e50ece97279cf36ff93345c690d3376d.png)

值被哈希为 3 和 4，我们将使用这些作为索引来在我们的位数组中翻转一个位（图片由作者提供）

* * *

### 添加第二个值

让我们在位数组中添加第二个元素："other_value"。应用两个哈希函数的结果是索引 `0` 和 `3`。我们只需要设置索引 `0` 的位，因为索引 `3` 的位已经设置了：

![值哈希结果为 0 和 3，因此我们将这些索引处的位设置为 1（图片由作者提供）](img/b70e59bd3d599478e0354edb75d8f20c.png)

值哈希结果为 0 和 3，因此我们将这些索引处的位设置为 1（图片由作者提供）

> [**Cython 入门教程：两步实现 30 倍速度的代码**](https://towardsdatascience.com/cython-for-absolute-beginners-30x-faster-code-in-two-simple-steps-bbb6c10d06ad)

* * *

### 执行查找

我们想检查`"unknown_value"`是否包含在布隆过滤器中。当我们通过哈希函数运行它时，我们会得到索引`2`和`4`。在这些索引处的不是所有位都设置为 1，所以我们知道**肯定**我们的布隆过滤器不包含`"unknown_value"`。

![至少有一个从结果哈希函数中得到的索引对应一个未设置的位：值不包含（图片由作者提供）](img/99dcc241714388db9c7b96ab12ad2161.png)

至少有一个从结果哈希函数中得到的索引对应一个未设置的位：值不包含（图片由作者提供）

* * *

### 冲突 - 错误正率

接下来，我们将在布隆过滤器中查找`"a_new_value"`。通过哈希函数运行它，我们得到`22`和`23`。应用模运算后，我们得到索引`2`和`3`。巧合的是，这些正是`"some_value"`给出的索引。

![值哈希偶然与已设置的位索引相对应。有可能这个值包含在内（图片由作者提供）](img/709f7668cf1a8fc27b726ce679daa1c6.png)

值哈希偶然与已设置的位索引相对应。有可能这个值包含在内（图片由作者提供）

我们必须得出结论，存在一个**概率**，即`"a_new_value"`包含在布隆过滤器中。这就是布隆过滤器概率性的原因。

> [**为什么 Python 运行得如此慢以及如何加速它**](https://towardsdatascience.com/why-is-python-so-slow-and-how-to-speed-it-up-485b5a84154e)

* * *

## 4. 配置我的布隆过滤器

当配置你的布隆过滤器时，你希望将**错误正率降至我们特定应用可接受的水平**。你可以通过两种方式校准你的布隆过滤器：

+   位数组的长度（位数）

+   要使用的哈希函数数量

* * *

### 位数组的长度

更多的位意味着有更多的空间来分配元素；当元素被散列到更大的空间时，两个不同的元素将具有相同的散列位置集合的机会降低。确定所需位数公式的样子如下：

![计算所需的位数](img/49ea308556b6884d9c65143c41b49b0a.png)

计算所需的位数

这个公式的简单解释：给定**期望的错误正率**（ε）和**期望的项目数量**（n），返回**所需的位数**（m）。在 Python 中，此公式如下实现：

```py
def optimal_memory_size(n:int, p:float) -> int:
    """ Return the required size of bit array(m)
        m = -(n * lg(p)) / (lg(2)²)
    """
    m = -(n * math.log(p))/(math.log(2)**2)
    return int(m)
```

* * *

### 要使用的哈希函数数量

增加哈希函数的数量会导致更高的精度，因为它增加了每个元素需要设置的位数。另一方面，使用更多的哈希函数也会增加不同元素设置相同位的机会，尤其是在位填满的情况下。

![计算最优的哈希函数数量](img/8dffef45716260e766b819aeb3cb5bd4.png)

计算最优的哈希函数数量

上述公式展示了如何找到最优的哈希函数数量：给定位阵列的大小（m）和预期项目数量（n），我们找到所需的**哈希函数数量**。在 Python 中，这可以这样实现：

```py
def optimal_n_hashes(self, m:int, n:int) -> int:
    """
    Return the number of required hash functions
        k = (m/n) * lg(2)
    """
    k = (m/n) * math.log(2)
    return int(k)
```

> [**你应该使用 slots 吗？slots 如何影响你的类，以及何时何地使用它们**](https://towardsdatascience.com/should-you-use-slots-how-slots-affect-your-class-when-and-how-to-use-ab3f118abc71)

* * *

## 5. 如何设计哈希函数

哈希是布隆过滤器的一个重要部分。应用哈希函数将把我们的“复杂”对象转换为“简单”对象，就像在上一章中，`"some_value"`被转换为索引`3`和`4`一样。实现哈希函数可以非常简单：

```py
def hash_item(item: str, num_hashes:int) -> Iterable[int]:
    """ Hashes item, yields bit array indices """
    for i in range(num_hashes):
        yield hash(f"{item}{i}") % self.size
```

上述代码的工作原理如下：它遍历所需哈希数的范围。然后，在给 num_hashes（i）的索引后缀后，将 Python 的内置`hash`函数应用于项目`item`。你可以这样使用该函数：

```py
for index in _hashes(item="my_value", num_hashes=6, bitarray_size=10_000):
    print("index: ", index)  # prints each index

# or

print([i for i in _hashes(item="my_value", num_hashes=6, bitarray_size=10_000)])
# "my_value" is hashed to 6 indices: [2473, 5047, 71, 9362, 8558, 9368]
```

你不仅可以将索引后缀到项目上，还可以使用 6 种不同的哈希算法。只需注意，哈希函数应该是独立的、均匀分布的，并且尽可能快。一个很好的例子是[murmur](https://pypi.org/project/murmurhash3/)。

* * *

## 6. Python 实现

现在我们已经知道了如何计算最优的位数和哈希数，也知道如何进行哈希处理，现在是时候实现我们的布隆过滤器了。

> 请记住，这种实现纯粹是为了理解简化的布隆过滤器的工作原理，远非最优：它只能处理字符串等。如果你在寻找更快的 Python 布隆过滤器包，请查看**[BloomLib](https://pypi.org/project/bloomlib/)**。

```py
class BloomFilter:
    expected_number_of_items: int
    desired_fp_rate: float
    size: int
    num_hashes: int
    bit_array: list[int]

    def __init__(self, expected_number_of_items: int, desired_false_positive_rate: float) -> None:
        self.expected_number_of_items: int = expected_number_of_items
        self.desired_fp_rate: float = desired_false_positive_rate
        self.size: int = self._calculate_optimal_size(expected_number_of_items, desired_false_positive_rate)
        self.num_hashes: int = self._calculate_optimal_num_hashes(self.size, expected_number_of_items)
        self.bit_array: list[int] = [0] * self.size

    def _calculate_optimal_size(self, n: int, p: float) -> int:
        m = -(n * math.log(p)) / (math.log(2) ** 2)
        return int(m)

    def _calculate_optimal_num_hashes(self, m: int, n: int) -> int:
        k = (m / n) * math.log(2)
        return int(k)

    def hash_item(self, item: str) -> typing.Iterable[int]:
        """ Hashes item, yields bit array indices """
        for i in range(self.num_hashes):
            yield hash(f"{item}{i}") % self.size

    def add(self, item: str) -> None:
        """ Takes the outputs of the hash functions and sets the corresponding bits in the bit array """
        for hash_value in self.hash_item(item):
            self.bit_array[hash_value] = 1

    def contains(self, item: str) -> bool:
        """ Checks if all bit-indices from the hash functions are set to 1 in the bit array; only then the item may be contained """
        for hash_value in self.hash_item(item=item):
            if not self.bit_array[hash_value]:
                return False
        return True
```

`add`和`contains`函数是新的；它们使用`hash_item`方法，并设置或检查结果索引。我们可以这样看到我们的布隆过滤器在行动：

```py
expected_number_of_items = 1000
desired_fp_rate = 0.05 

bloom = BloomFilter(expected_number_of_items, desired_fp_rate)

# Add some values
bloom.add(item="apple")
bloom.add(item="banana")

# Lookup values
print("apple:", bloom.contains("apple"))    # Should return True
print("banana:", bloom.contains("banana"))  # Should return True
print("cherry:", bloom.contains("cherry"))  # Might return False, but can return True (false positive)
```

> [**Python 的 args, kwargs 以及所有传递参数到函数的方法**](https://towardsdatascience.com/python-args-kwargs-and-all-other-ways-to-pass-arguments-to-your-function-bd2acdce72b5)

* * *

## 结论

在这篇文章中，我们深入探讨了 Python 对象创建，了解了如何以及为什么它工作。然后，我们查看了一些实际例子，展示了我们可以用我们新获得的知识做很多有趣的事情。控制对象创建可以使你创建高效的类，并显著提高你的代码的专业性。

为了进一步提高你的代码质量，我认为最重要的是真正理解你的代码，了解 Python 的工作原理，并应用合适的数据结构。为此，请查看我其他的**[文章](https://mikehuls.com/articles?tags=fast)**或这个**[演示](https://www.youtube.com/watch?v=N7cgUnW-tZQ)**。

我希望这篇文章和我希望的一样清晰，但如果不是这样，请告诉我我可以做些什么来进一步澄清。同时，查看我关于各种编程相关主题的其他文章，比如这些：

+   [Git for absolute beginners: understanding Git with the help of a video game](https://mikehuls.medium.com/git-for-absolute-beginners-understanding-git-with-the-help-of-a-video-game-88826054459a)

+   [创建并发布您自己的 Python 包](https://mikehuls.medium.com/create-and-publish-your-own-python-package-ea45bee41cdc)

+   [用 FastAPI 在 5 行代码中创建一个快速、自动文档化、可维护且易于使用的 Python API](https://mikehuls.medium.com/create-a-fast-auto-documented-maintainable-and-easy-to-use-python-api-in-5-lines-of-code-with-4e574c00f70e)

Happy coding!

— Mike

*P.S: 喜欢我在做的事情吗？[关注我](https://mikehuls.medium.com/)!*

> [**Mike Huls – Medium**](https://mikehuls.medium.com)
