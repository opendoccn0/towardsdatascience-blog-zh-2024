# 如何使用 GitHub API 获取拉取请求数据

> 原文：[`towardsdatascience.com/how-to-get-pull-request-data-using-github-api-b91891cbd54c`](https://towardsdatascience.com/how-to-get-pull-request-data-using-github-api-b91891cbd54c)

GitHub 是代码的维基百科。GitHub 中的内容并非都可以理所当然地接受，但它包含了如何创建一些最佳软件工具的精髓和历史。

没有一个 API 来访问这样有价值的资源将是一件遗憾的事情。幸运的是，我们确实有一个，它出人意料地被称为 GitHub API。

让我先说明一下这篇文章不是关于什么的。我们不会讨论 git 注释或如何在软件开发中使用 git。

这篇文章更多地是关于使用 GitHub API 进行数据分析。数据分析的首要要求是数据，而 GitHub 拥有大量的数据。

我们可以从 GitHub API 获取的信息量和种类令人惊叹。此外，它是一个维护良好且文档齐全的 API，因此我们不会在获取所需信息时遇到困难。

我们可以从 GitHub API 获取大量数据，例如：

+   每个拉取请求的提交数

+   存储库的文件夹和文件结构

+   每个提交平均编辑的文件数

+   基于开发者的数据，例如谁在上个月推送了最多的提交

+   基于文件的数据，例如存储库中文件的平均长度

一旦我们获取到数据，我们可以做很多事情。让我们从如何获取访问权限开始。

我们首先需要获取一个访问令牌。转到设置 -> 开发者设置 -> 个人访问令牌，然后点击生成新令牌。

![GitHub 访问令牌（作者截图）](img/4636382e78ffa353e67d322062b2506c.png)

GitHub 访问令牌（作者截图）

生成令牌后，请确保复制并保存它。您可以使用它，但正确的方式是将它保存为环境变量并从那里访问。不建议将访问密钥写入代码中。

* * *

## 不同拉取请求之间的差异

我们可以使用 GitHub API 获取的数据量很大。因此，而不是列出 API 提供的所有类型的数据，我将尝试构建一个用例并解释我们如何获取所需的数据。

当您推送提交时，您可以看到该提交引入的变化。但是，可能会有您对较长时间段内的变化感兴趣的情况。给定 sha 值，GitHub API 允许获取两个拉取请求之间的代码更改。sha 值可以被视为提交的 ID。

我们将使用 pandas 库进行示例，因为它是一个高度流行的开源库，每个人都可以访问它。

在 GitHub 界面，您可以在拉取请求的提交标签中复制提交的 sha 值（如下面的截图中的红色框所示）：

![作者截图](img/04873c97e26894f32d3ab931a1f80a2f.png)

作者截图

如果你点击上面的 "<>"（位于截图中的红色框旁边），GitHub 将带你到该提交的存储库版本。你可以在打开页面的 URL 中看到提交 SHA：

![提交的 SHA 值（作者截图）](img/bdc86af0292d12f50f1d54081673ad39.png)

提交的 SHA 值（作者截图）

* * *

### 使用 GitHub API 获取提交 SHA

我们已经看到了如何从 UI 中获取提交 SHA，但我们需要以编程方式完成，这需要我们使用 GitHub API。

我们可以使用提交端点来获取拉取请求的提交数据。让我们以 pandas 库中的拉取请求 #[59809](https://github.com/pandas-dev/pandas/pull/59809) 为例。

```py
# import libraries
import os
import requests
from dotenv import load_dotenv, find_dotenv

# load access token from env variables and create headers
_ = load_dotenv(find_dotenv())
access_token  = os.getenv("GITHUB_PERSONAL_TOKEN")

HEADERS = {
    'Authorization': f'token {access_token}',
    'Accept': 'application/vnd.github.v3+json'
}

# repo and pull request data
owner = "pandas-dev"
repo = "pandas"
pull = 59809

# api url for commits endpoint
api_url = f"https://api.github.com/repos/{owner}/{repo}/pulls/{pull}/commits"

# request
response = requests.get(api_url, headers=HEADERS)
response_data = response.json()
```

`response_data` 是一个包含 JSON 对象的列表，其中每个 JSON 对象包含一个提交的数据。`sha` 键包含提交的 SHA 值，因此我们可以使用以下列表推导式来创建提交 SHA 值的列表。

```py
commit_sha_list = [commit.get("sha") for commit in response_data]

commit_sha_list
# output
['b5a6648cb928fee5fbac0580b6fe509e1251328b',
 '500bb6f88f4066797a617a5a64ee47c1299e33ab',
 '9420549449e6dbdad03054818122255678f9a250',
 '1bf53f29a6de29f87170f07317b6bf55b7800ddb',
 '7a054fbb0df03f4426132540829355d744488933',
 '4b47b394d26f66368fdf4118d3d6b95c815aa818',
 'b9e7af2a67fedc26692a57cf6122092c93380a88',
 'a3d353f2bb63a3a56290b141713cf4f2ff78093e',
 '35261c0f18cd933d2b19c1eb8f8d2c76de55f915',
 '566ca76e3e31828544cdd58feddef6c0e9fe91d1',
 '7c82e5b70a68b19c00d68b40b6c9d8c1262a7c27',
 '0ccc362da1910b1b655952d10d3270a75a55fead',
 '3eddd981c29916d953ce9d895402c2b0f109b0e4',
 'f9d6b8ca22ef8acc62b984badb2ed00a08a34a86']
```

你可以从 GitHub UI 中验证这一点，并看到拉取请求 #[59809](https://github.com/pandas-dev/pandas/pull/59809) 有 14 个提交，SHA 值与上面的列表匹配。

* * *

### 获取差异

假设我们想要获取这个拉取请求中第三个和最后一个提交之间的差异。

```py
third_commit = commit_sha_list[2]
last_commit = commit_sha_list[-1]
```

顺便说一下，这种方法可以扩展到不同的拉取请求（即我们可以获取不同拉取请求之间的提交差异）。我们只需要提交的 SHA 值。

我们将为此任务使用不同的端点和头信息。

```py
DIFF_HEADERS = {
    'Authorization': f'token {access_token}',
    'Accept': 'application/vnd.github.v3.diff'
}

# api url for getting the diff
basehead = f"{third_commit}...{last_commit}"        
diff_api_url = f"https://api.github.com/repos/{owner}/{repo}/compare/{basehead}"

# request
diff_response = requests.get(diff_api_url, headers=DIFF_HEADERS)
diff_data = diff_response.text
```

差异响应包含以下格式的所有文件中的更改：

```py
diff --git a/doc/source/conf.py b/doc/source/conf.py
index 77dd5d03d311c..ddbda0aa3bf65 100644
--- a/doc/source/conf.py
+++ b/doc/source/conf.py
@@ -254,7 +254,9 @@
         "json_url": "https://pandas.pydata.org/versions.json",
         "version_match": switcher_version,
     },
-    "show_version_warning_banner": True,
+    # This shows a warning for patch releases since the
+    # patch version doesn't compare as equal (e.g. 2.2.1 != 2.2.0 but it should be)
+    "show_version_warning_banner": False,
     "icon_links": [
         {
             "name": "Mastodon",
```

这显示了 `doc/source/conf.py` 文件中的更改。

我们可以用这些数据做很多事情。它不是最易用的格式，但我们可以通过一些字符串操作来重新格式化它。比如说，我只需要与 `doc/source/conf.py` 文件相关的差异。我可以从差异响应文本中提取它，如下所示：

```py
file_name = "doc/source/conf.py"

# split raw diff response where each split represents a file
diffs = diff_data.split("diff --git ")[1:]

# get the diff for the required file
file_diff = [diff for diff in diffs if file_name in diff]

print(file_diff[0])
# output
"""
a/doc/source/conf.py b/doc/source/conf.py
index 77dd5d03d311c..ddbda0aa3bf65 100644
--- a/doc/source/conf.py
+++ b/doc/source/conf.py
@@ -254,7 +254,9 @@
         "json_url": "https://pandas.pydata.org/versions.json",
         "version_match": switcher_version,
     },
-    "show_version_warning_banner": True,
+    # This shows a warning for patch releases since the
+    # patch version doesn't compare as equal (e.g. 2.2.1 != 2.2.0 but it should be)
+    "show_version_warning_banner": False,
     "icon_links": [
         {
             "name": "Mastodon",
"""
```

* * *

## 最后的话

我们可以从存储库的数据中做很多事情。它可以用于分析目的、调试或创建新的软件开发实践。

在这篇文章中，我们学习了如何获取两个提交之间的差异（不仅限于同一拉取请求中的提交，还包括不同拉取请求之间的提交）。

我将撰写更多关于使用 GitHub API 以及如何利用这些数据的内容。感谢阅读，请继续关注更多内容。 
