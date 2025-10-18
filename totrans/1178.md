# NLP 推荐系统的主题对齐

> 原文：[`towardsdatascience.com/topic-alignment-for-nlp-recommender-systems-b35ef2902c1a`](https://towardsdatascience.com/topic-alignment-for-nlp-recommender-systems-b35ef2902c1a)

在基于自然语言处理（NLP）的系统中的。

![Emmanuel Ikwuegbu 在 Unsplash 上的照片](img/2fae0f0653632891f0859d54c5a9a866.png)

图片由 [Emmanuel Ikwuegbu](https://unsplash.com/@emmages?utm_source=medium&utm_medium=referral) 在 [Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral) 提供

## 简介

随着大型语言模型（LLM）如 ChatGPT 和 Llama 的能力不断提高，一个不断增长的研究领域是适应这些系统的语义推理。虽然这些模型在基于先前人类知识进行预测的基础上提供响应方面做得很好，但幻觉、泛泛之谈以及未能满足用户请求的答案的问题仍然很常见。推荐系统在根据用户输入提供推荐方面与 LLM 平行。今天，我们将探讨在查询中添加主题的附加元数据时，推荐响应的进一步改进以及它们如何与创建响应所使用的数据对齐。

**这项研究很重要，因为它最终可能导致通过结合人类推理能力来推断信息体中固有的总体主题，从而提高大型语言模型（LLMs）的语义深度。**

## 主题建模概述

让我们快速回顾一下 *主题建模*。

> **主题建模是一种机器学习技术，用于从大量文本数据中识别和提取隐藏的主题或主题。**

主题建模的基本步骤包括：

1.  收集数据（本质上是文本的。一个文本文档被称为**语料库**）

1.  使用通用的自然语言处理（NLP）实践来预处理数据（分词、小写化、去除标点符号和停用词、词形还原等）

1.  词-文档矩阵创建 – 这个矩阵的行表示文档，其中每个条目的值是该词在其给定数据点中的频率。

1.  主题识别 – 使用类似潜在狄利克雷分配（LDA）或非负矩阵分解（NMF）的算法来检测词汇使用中的模式，并将频繁共现的词汇分组为主题。

1.  文档-主题分布 – 文档表示为主题的组合，权重基于每个主题对给定文档的贡献程度。

1.  解释 – 从计算权重中推断出的主题。

![图：主题建模（作者创作）](img/e8fdaa29abf01c2b3bc9f4852dad63d9.png)

图：主题建模（作者创作）

上面的图像展示了整个过程。我们应用 LDA 或 NMF 等算法来识别语料库中的潜在主题。利用这些主题，我们可以根据文档的主题相似性进行聚类。此外，通过分析主题及其在每个文档中的相应权重之间的关系，可以使用推理来得出更深入的见解，揭示语料库中的整体意义。

**引入主题通过组织数据、揭示隐藏的主题和增强信息的相关性提供了显著的好处。当系统提供信息时，相关性至关重要，但往往被忽视，尤其是在大型语言模型（LLMs）的情况下。** 这是因为这些系统在语义理解方面的当前局限性。然而，我预计该领域的进步将在未来几年内解决这些挑战。

## 过去的工作

您可以在[这里](https://medium.com/towards-data-science/a-recommendation-system-for-academic-research-and-other-data-types-db5c5a68f1f5)找到我写的原始推荐系统文章。以下是代码工作原理的简要概述

+   **pdfReader**：从 PDF 中提取文本作为一个单行字符串。

+   **xlsxReader**：从 Excel 文档中提取文本作为一个单行字符串。

+   **csvReader**：从 CSV 文件中提取文本作为一个单行字符串。

+   **pptReader**：从 powerpoint 中提取文本作为一个单行字符串

+   **wordDocReader**：从单个 Word 文档中提取文本

+   **dataprocessor**：设计用于处理和分析文档集合，执行文本预处理，将文本转换为向量，并根据文本相似度推荐文档。

下面的图表解释了代码的工作流程以及如何向用户提供建议。

![图：一般推荐系统架构（由作者创建）](img/46dbeb0460617279873b3334f046987a.png)

图：一般推荐系统架构（由作者创建）

首先，用户创建一个数据库（简单地将文件放入文件夹中），其中包含他们希望查询的信息。我建议使用您想要存档的信息，但也可能对将来使用感兴趣。然后，数据库使用常见的 NLP 预处理进行处理并存储。然后，用户提供查询，系统向用户提供一个权重建议。该系统使用术语频率、余弦相似度和网络分析中的距离相似度来提供其建议。加权推荐如下：

![](img/d626172ac49308bcb98adc57933e3fb5.png)

加权输出基于系统内部计算的指标。根据您的偏好，您可以相应地更改权重，以输出定制的最终推荐列表。

### 旧版与新版之间的差异

![图：带有主题建模的一般推荐系统架构（由作者创建）](img/a74247f3930e066b684de39046c2d5ba.png)

图：基于主题建模的一般推荐系统架构（作者创作）

过程与之前相同，但现在预期主题将被包括在内，并且相似度分数是从查询中发现的主题与向量数据库中的主题计算得出的。

![图片](img/f90a461365faf8b90dd00ea7fe0f7279.png)

这些权重可以根据用户的偏好进行调整，但请确保它们等于 1！现在，输出将包含主题信息，这有助于向用户推荐更好的信息！以下是我们可以获得的一些信息示例输出：

```py
Example Output

File: 3\. McCloskey, Cox, Champagne &amp; Bihl - Benefits of using blended generative adversarial network images to augment classification model training data sets - Copy.pdf
Topic distribution: [0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1]
  Topic 9: collection need machine look pattern make follow point hyperparameter level
  Topic 8: collection need machine look pattern make follow point hyperparameter level
  Topic 7: collection need machine look pattern make follow point hyperparameter level

File: Published Research - Extracting Insight from Small Corpora.pdf
Topic distribution: [0.00522037 0.00522037 0.00522404 0.00522037 0.95301298 0.00522037
 0.00522037 0.00522037 0.00522037 0.00522037]
  Topic 4: review word topic chatgpt corpus research business model customer data
  Topic 2: image model dataset training combine object truck car gan set
  Topic 9: collection need machine look pattern make follow point hyperparameter level

File: MS_THESIS - Using Generative Adversarial Networks to Augment Unmanned Aerial.pdf
Topic distribution: [0.00619424 0.00619424 0.94424855 0.00619424 0.00619753 0.00619424
 0.00619424 0.00619424 0.00619424 0.00619424]
  Topic 2: image model dataset training combine object truck car gan set
  Topic 4: review word topic chatgpt corpus research business model customer data
  Topic 9: collection need machine look pattern make follow point hyperparameter level

Query: generative adversarial network image
Topic distribution: [0.03350991 0.03350991 0.69841058 0.03350991 0.03351012 0.03350991
 0.03350991 0.03350991 0.03350991 0.03350991]
  Topic 2: image model dataset training combine object truck car gan set
  Topic 4: review word topic chatgpt corpus research business model customer data
  Topic 9: collection need machine look pattern make follow point hyperparameter level
```

我上传了我发表的不同论文并计算了它们的主题。您可以在底部看到，系统还计算了我的查询主题“生成对抗网络图像”的主题。这为我的系统增加了一个额外的语义理解层，现在我们正在整合更多的背景信息！这对于确保您创建一个更个性化的推荐系统至关重要。

**未来工作**

+   拥有一个主题数据库，然后使用这些作为查询和检索增强生成（RAG）数据库中文档的标签。这可以帮助增加过程的稳定性以及语义理解。

+   使用一个大型语言模型（LLM）来创建从查询和 RAG 数据库中提取的主题摘要，并找出哪些主题与查询最为吻合。

## 结论

今天，我们回顾了如何使用主题建模来帮助将推荐引擎提供的答案与用户对齐。这一理论旨在将人类使用的基于知识理解添加到系统中，结合我们构建关于信息集合的具体主题的能力。这有两个原因很重要。

1.  虽然它采取了一个更宏观的视角，并基于信息泛化提供了一个指标，但其泛化方法是可以量化的，并且不是一个简单的是或否的决定。

1.  它有助于克服微观层面的问题，在微观层面，可以在两个实体之间比较特定的单词，随着时间的推移，信息集合背后的意义可能会被误解。

1.  使用主题作为推荐系统想法是可扩展到 LLM 的，并且可以帮助我们进一步理解如何将这些系统中的语义意义进行适配，以及观察 LLM 架构如何从抽象信息中创造意义。这目前是一个正在增长的研究领域，我邀请您对此进行思考！

**如果您喜欢今天的文章并想阅读更多，请关注我！请随时推荐您想看到的其他主题。感谢阅读！**

代码

```py
#Imports
import string
import csv
from io import StringIO
from pptx import Presentation
import docx2txt
import PyPDF2
import spacy
import pandas as pd
import numpy as np
import nltk
import re
import openpyxl
from nltk.stem import WordNetLemmatizer
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
from gensim.parsing.preprocessing import STOPWORDS as SW
from sklearn.decomposition import LatentDirichletAllocation
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
from scipy.sparse import csr_matrix
from nltk.corpus import wordnet
import networkx as nx
from networkx.algorithms.shortest_paths import weighted
import glob
import sys

#Add system path
sys.path.append('your_path here')

#NLTK downloads for preprocessing
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('omw-1.4')
nltk.download('averaged_perceptron_tagger')

#PDF Reader Class
class pdfReader:

    def __init__(self, file_path: str) -> str:
        self.file_path = file_path

    def PDF_one_pager(self) -> str:
        """A function returns a one line string of the
            pdf.

            Returns:
            one_page_pdf (str): A one line string of the pdf.

        """
        content = ""
        p = open(self.file_path, "rb")
        pdf = PyPDF2.PdfReader(p)
        num_pages = len(pdf.pages)
        for i in range(0, num_pages):
            content += pdf.pages[i].extract_text() + "n"
        content = " ".join(content.replace(u"xa0", " ").strip().split())
        page_number_removal = r"d{1,3} of d{1,3}"
        page_number_removal_pattern = re.compile(page_number_removal, re.IGNORECASE)
        content = re.sub(page_number_removal_pattern, '',content)

        return content

    def pdf_reader(self) -> str:
        """A function that can read .pdf formatted files
            and returns a python readable pdf.

            Returns:
            read_pdf: A python readable .pdf file.
        """
        opener = open(self.file_path,'rb')
        read_pdf = PyPDF2.PdfFileReader(opener)

        return read_pdf

    def pdf_info(self) -> dict:
        """A function which returns an information dictionary of a
        pdf.

        Returns:
        dict(pdf_info_dict): A dictionary containing the meta
        data of the object.
        """
        opener = open(self.file_path,'rb')
        read_pdf = PyPDF2.PdfFileReader(opener)
        pdf_info_dict = {}
        for key,value in read_pdf.documentInfo.items():
            pdf_info_dict[re.sub('/',"",key)] = value
        return pdf_info_dict

    def pdf_dictionary(self) -> dict:
        """A function which returns a dictionary of
            the object where the keys are the pages
            and the text within the pages are the
            values.

            Returns:
            dict(pdf_dict): A dictionary pages and text.
        """
        opener = open(self.file_path,'rb')

        read_pdf = PyPDF2.PdfReader(opener)
        length = read_pdf.pages
        pdf_dict = {}
        for i in range(length):
            page = read_pdf.getPage(i)
            text = page.extract_text()
            pdf_dict[i] = text
            return pdf_dict

#Excel Reader Class
class xlsxReader:

    def __init__(self, file_path: str) -> str:
        self.file_path = file_path

    def xlsx_text(self):
      """A function which returns a string of an
         excel document.

          Returns:
          text(str): String of text of a document.
      """
      inputExcelFile = self.file_path
      text = str()
      wb = openpyxl.load_workbook(inputExcelFile)
      for sn in wb.sheetnames:
        excelFile = pd.read_excel(inputExcelFile, engine = 'openpyxl', sheet_name = sn)
        excelFile.to_csv("ResultCsvFile.csv", index = None, header=True)

        with open("ResultCsvFile.csv", "r") as csvFile:
          lines = csvFile.read().split(",") # "rn" if needed
          for val in lines:
            if val != '':
              text += val + ' '
          text = text.replace('ufeff', '')
          text = text.replace('n', ' ')
      return text

#CSV Reader Class
class csvReader:

    def __init__(self, file_path: str) -> str:
        self.file_path = file_path

    def csv_text(self):
      """A function which returns a string of an
         csv document.

          Returns:
          text(str): String of text of a document.
      """
      text = str()
      with open(self.file_path, "r") as csvFile:
        lines = csvFile.read().split(",") # "rn" if needed
        for val in lines:
          text += val + ' '
        text = text.replace('ufeff', '')
        text = text.replace('n', ' ')
      return text

#Powerpoint Reader Class
class pptReader:

    def __init__(self, file_path: str) -> str:
        self.file_path = file_path

    def ppt_text(self):
      """A function which returns a string of an
        Mirocsoft PowerPoint document.

        Returns:
        text(str): String of text of a document.
    """
      prs = Presentation(self.file_path)
      text = str()
      for slide in prs.slides:
        for shape in slide.shapes:
          if not shape.has_text_frame:
              continue
          for paragraph in shape.text_frame.paragraphs:
            for run in paragraph.runs:
              text += ' ' + run.text

      return text

#Word Document Reader Class
class wordDocReader:
  def __init__(self, file_path: str) -> str:
    self.file_path = file_path

  def word_reader(self):
    """A function which returns a string of an
          Microsoft Word document.

          Returns:
          text(str): String of text of a document.
      """
    text = docx2txt.process(self.file_path)
    text = text.replace('n', ' ')
    text = text.replace('xa0', ' ')
    text = text.replace('t', ' ')
    return text

#Data Processing and Recommendation Functions
class dataprocessor:
  def __init__(self):
    return

  @staticmethod
  def get_wordnet_pos(text: str) -> str:
    """Map POS tag to first character lemmatize() accepts
    Inputs:
    text(str): A string of text

    Returns:
    tag_dict(dict): A dictionary of tags
    """
    tag = nltk.pos_tag([text])[0][1][0].upper()
    tag_dict = {"J": wordnet.ADJ,
                "N": wordnet.NOUN,
                "V": wordnet.VERB,
                "R": wordnet.ADV}

    return tag_dict.get(tag, wordnet.NOUN)

  @staticmethod
  def preprocess(text: str):
    """A function that prepoccesses text through the
    steps of Natural Language Processing (NLP).
      Inputs:
      text(str): A string of text

      Returns:
      text(str): A processed string of text
      """
    #lowercase
    text = text.lower()

    #punctuation removal
    text = "".join([i for i in text if i not in string.punctuation])

    #Digit removal (Only for ALL numeric numbers)
    text = [x for x in text.split(' ') if x.isnumeric() == False]

    #Stop removal
    stopwords = nltk.corpus.stopwords.words('english')
    custom_stopwords = ['n','nn', '&amp;', ' ', '.', '-', '$', '@']
    stopwords.extend(custom_stopwords)

    text = [i for i in text if i not in stopwords]
    text = ' '.join(word for word in text)

    #lemmanization
    lm = WordNetLemmatizer()
    text = [lm.lemmatize(word, dataprocessor.get_wordnet_pos(word)) for word in text.split(' ')]
    text = ' '.join(word for word in text)

    text = re.sub(' +', ' ',text)

    return text

  @staticmethod
  def data_reader(list_file_names, file_dict = dict()):
    """A function that reads in the data from a directory of files.

    Inputs:
    list_file_names(list): List of the filepaths in a directory.

    Returns:
    text_list (list): A list where each value is a string of the text
    for each file in the directory
    file_dict(dict): Dictionary where the keys are the filename and the values
    are the information found within each given file
    """

    text_list = []
    reader = dataprocessor()
    for file in list_file_names:
      temp = file.split('.')
      filetype = temp[-1]
      if filetype == "pdf":
        file_pdf = pdfReader(file)
        text = file_pdf.PDF_one_pager()

      elif filetype == "docx":
        word_doc_reader = wordDocReader(file)
        text = word_doc_reader.word_reader()

      elif filetype == "pptx" or filetype == 'ppt':
        ppt_reader = pptReader(file)
        text = ppt_reader.ppt_text()

      elif filetype == "csv":
        csv_reader = csvReader(file)
        text = csv_reader.csv_text()

      elif filetype == 'xlsx':
        xl_reader = xlsxReader(file)
        text = xl_reader.xlsx_text()
      else:
        print('File type {} not supported!'.format(filetype))
        continue

      text = reader.preprocess(text)
      text_list.append(text)

      for i,file in enumerate(list_file_names):
        file_dict[i] = (file, file.split('/')[-1])
    return text_list, file_dict

  @staticmethod
  def database_processor(file_dict,text_list: list):
    """A function that transforms the text of each file within the
    database into a vector.

    Inputs:
    file_dixt(dict): Dictionary where the keys are the filename and the values
    are the information found within each given file
    text_list (list): A list where each value is a string of the text
    for each file in the directory

    Returns:
    list_dense(list): A list of the files' text turned into vectors.
    vectorizer: The vectorizor used to transform the strings of text
    file_vector_dict(dict): A dictionary where the file names are the keys
    and the vectors of each files' text are the values.
    """
    file_vector_dict = dict()
    vectorizer = TfidfVectorizer()
    vectors = vectorizer.fit_transform(text_list)
    feature_names = vectorizer.get_feature_names_out()
    matrix = vectors.todense()
    list_dense = matrix.tolist()
    for i in range(len(list_dense)):
      file_vector_dict[file_dict[i][1]] = list_dense[i]

    return list_dense, vectorizer, file_vector_dict
  @staticmethod
  def input_processor(text, vectorizer):
      """A function that accepts a string of text and vectorizes it using a
      TFIDF vectorizer.

      Inputs:
      text (str): A string of text
      vectorizer: A pre-trained TFIDF vectorizer

      Returns:
      text_vector (sparse matrix): The vectorized form of the input text
      """
      # If the input is mistakenly passed as a list, join it into a single string
      if isinstance(text, list):
          text = ' '.join(text)

      # Convert the text to its TF-IDF vectorized form
      text_vector = vectorizer.transform([text])  # Note that vectorizer expects a list of strings
      return text_vector

  @staticmethod
  def similarity_checker(vector_1, vector_2):
    """A function accepts two vectors and computes their cosine similarity.

    Inputs:
    vector_1(int): A numerical vector
    vector_2(int): A numerical vector

    Returns:
    cosine_similarity([vector_1], vector_2) (int): Cosine similarity score
    """
    vectors = [vector_1, vector_2]
    for vec in vectors:
      if np.ndim(vec) == 1:
        vec = np.expand_dims(vec, axis=0)
    return cosine_similarity([vector_1], vector_2)

  @staticmethod
  def recommender(vector_file_list, query_vector, file_dict, lda_model, lda_vectorizer, topic_distributions):
      """Recommender method accepts vectors instead of raw text."""

      similarity_list = []
      topic_similarity_list = []
      score_dict = dict()

      # Get topic distribution for the query
      query_topic_dist = dataprocessor.get_topic_distribution(query_vector, lda_model, lda_vectorizer)

      for i, file_vector in enumerate(vector_file_list):
          # Compute cosine similarity between vector representations
          cosine_sim = dataprocessor.similarity_checker(file_vector, query_vector.toarray())  # Use toarray() to convert csr_matrix to array
          score_dict[file_dict[i][1]] = cosine_sim[0][0]

          # Compute topic similarity
          doc_topic_dist = topic_distributions[i].reshape(1, -1)
          topic_sim = dataprocessor.topic_similarity(query_topic_dist, doc_topic_dist)
          topic_similarity_list.append(topic_sim)

          # Combine cosine similarity and topic similarity
          combined_score = 0.7 * cosine_sim[0][0] + 0.3 * topic_sim
          similarity_list.append(combined_score)

      # Sort the combined similarities
      recommended = sorted(score_dict.items(), key=lambda x: -x[1])[:int(np.round(.5*len(similarity_list)))]

      final_recommendation = [rec[0] for rec in recommended]
      return final_recommendation, similarity_list[:len(final_recommendation)], topic_similarity_list[:len(final_recommendation)]

  @staticmethod
  def ranker(recommendation_val, file_vec_dict):
    """A function accepts a list of recommendaton values and a dictionary
    files wihin the databse and their vectors.

    Inputs:
    reccomendation_val(list): A list of recommendations found through cosine
    similarity
    file_vec_dic(dict): A dictionary of the filenames as keys and their
    text in vectors as the values.

    Returns:
    ec_recommended(list): A list of the top 20% recommendations found using the
    eigenvector centrality algorithm.
    """
    my_graph = nx.Graph()
    for i in range(len(recommendation_val)):
      file_1 = recommendation_val[i]
      for j in range(len(recommendation_val)):
        file_2 = recommendation_val[j]

        if i != j:
          #Calculate sim_score between two values (weight)
          edge_dist = cosine_similarity([file_vec_dict[recommendation_val[i]]],[file_vec_dict[recommendation_val[j]]])
          #add an edge from file 1 to file 2 with the weight
          # Check if edge_dist is greater than a threshold (e.g., 0.1)
          # This prevents adding edges with very low similarity

          if edge_dist[0][0] > 0.1: #Added threshold to prevent zero values
            my_graph.add_edge(file_1, file_2, weight=edge_dist[0][0])

    # Check if the graph is empty before calculating eigenvector centrality
    if my_graph.number_of_nodes() == 0:
        # Handle the case where the graph is empty
        # This could involve returning an empty list or a default ranking
        print("Warning: Empty graph. Returning original recommendations.")
        return [(rec, 1) for rec in recommendation_val] # Return original recommendations with default rank
    else:
      #Pagerank the graph
      rec = nx.eigenvector_centrality(my_graph, max_iter = 1000) #Added an max iterations in case of convergence issues
      #Takes 20% of the values
      ec_recommended = sorted(rec.items(), key=lambda x:-x[1])[:int(np.round(len(rec)))]

      return ec_recommended

  @staticmethod
  def weighted_final_rank(sim_list, ec_recommended, final_recommendation, topic_sim_list):
      """A function that incorporates topic similarity into the final ranking."""
      final_dict = dict()

      for i in range(len(sim_list)):
          combined_value = (0.6 * sim_list[final_recommendation.index(ec_recommended[i][0])].squeeze()) + 
                          (0.2 * ec_recommended[i][1]) + 
                          (0.2 * topic_sim_list[final_recommendation.index(ec_recommended[i][0])])
          final_dict[ec_recommended[i][0]] = combined_value

      weighted_final_recommend = sorted(final_dict.items(), key=lambda x: -x[1])[:int(np.round(len(final_dict)))]

      return weighted_final_recommend

  @staticmethod
  def fit_topic_model(documents, n_topics=10):
      """Fit a topic model (LDA) on the documents and return the model and topic distributions."""
      vectorizer = TfidfVectorizer(stop_words='english')
      tfidf_matrix = vectorizer.fit_transform(documents)

      lda_model = LatentDirichletAllocation(n_components=n_topics, random_state=42)
      topic_distributions = lda_model.fit_transform(tfidf_matrix)

      return lda_model, vectorizer, topic_distributions

  @staticmethod
  def get_topic_distribution(text, lda_model, vectorizer):
      """Get the topic distribution for a given text using the LDA model."""
      # Check if text is a csr_matrix and convert to dense if necessary
      if isinstance(text, csr_matrix):
          text = text.toarray()

      # Assuming text is now a string or dense array, can be converted to string
      text = str(text)

      text_vector = vectorizer.transform([text]) #Applying transform to str(text)
      topic_distribution = lda_model.transform(text_vector)

      return topic_distribution

  # ... other methods ...

  @staticmethod
  def topic_similarity(query_topic_dist, document_topic_dist):
      """Compute similarity between query topic distribution and document topic distribution."""
      return cosine_similarity(query_topic_dist, document_topic_dist)[0][0]

#Final Code To Get Recommendations
# Define the path to the database
path = 'your path here'

db = [f for f in glob.glob(path + '*')]

# Read documents and create the file dictionary
research_documents, file_dictionary = dataprocessor.data_reader(db)

# Preprocess and vectorize the documents
list_files, vectorizer, file_vec_dict = dataprocessor.database_processor(file_dictionary, research_documents)

# Fit the topic model (LDA)
lda_model, lda_vectorizer, topic_distributions = dataprocessor.fit_topic_model(research_documents)

# Define the query
query = 'generative adversarial network images'

# Preprocess the query
query = dataprocessor.preprocess(query)

# Convert query to vector
query_vector = dataprocessor.input_processor(query, vectorizer)

# Get recommendations using both cosine similarity and topic similarity
recommendation, sim_list, topic_sim_list = dataprocessor.recommender(list_files, query_vector, file_dictionary, lda_model, lda_vectorizer, topic_distributions)

# Rank the recommendations using eigenvector centrality
ec_recommendation = dataprocessor.ranker(recommendation, file_vec_dict)

# Get the final weighted recommendation, incorporating topic similarity
final_weighted_recommended = dataprocessor.weighted_final_rank(sim_list, ec_recommendation, recommendation, topic_sim_list)

# Print the final recommendations
print(final_weighted_recommended)
```

```py
 query = "Generative Adversarial Networks"

Example Output
[('Using Generative Adversarial Networks to Augment Unmanned Aerial.pdf', 0.5214213562373095), (
'Published Research - Extracting Insight from Small Corpora.pdf', 0.27088670405465454)]
```

### 主题？

以下代码如果您想知道数据库中文档以及您的查询的主题时很有用

```py
#Topic Check
def print_document_topics(file_dict, topic_distributions, lda_model, vectorizer, n_top_words=10):
    """Prints the topics for each document along with its filename."""

    # Get the feature names from the vectorizer (i.e., the words in the vocabulary)
    feature_names = vectorizer.get_feature_names_out()

    # Print topics for each document
    for i, doc_topic_dist in enumerate(topic_distributions):
        file_name = file_dict[i][1]
        print(f"nFile: {file_name}")
        print(f"Topic distribution: {doc_topic_dist}")

        # For each document, print the most prominent topics and their words
        sorted_topics = doc_topic_dist.argsort()[::-1]  # Sort topics in descending order
        for topic_idx in sorted_topics[:3]:  # Show the top 3 topics
            topic_words = [feature_names[i] for i in lda_model.components_[topic_idx].argsort()[:-n_top_words - 1:-1]]
            print(f"  Topic {topic_idx}: {' '.join(topic_words)}")
```

```py
def print_query_topics(query, lda_model, vectorizer, n_top_words=10):
    """Prints the topics for the query."""

    # Vectorize and get the topic distribution for the query
    query_vector = vectorizer.transform([query])
    query_topic_dist = lda_model.transform(query_vector)[0]

    # Get the feature names from the vectorizer
    feature_names = vectorizer.get_feature_names_out()

    print(f"nQuery: {query}")
    print(f"Topic distribution: {query_topic_dist}")

    # Print the most prominent topics for the query
    sorted_topics = query_topic_dist.argsort()[::-1]  # Sort topics in descending order
    for topic_idx in sorted_topics[:3]:  # Show the top 3 topics
        topic_words = [feature_names[i] for i in lda_model.components_[topic_idx].argsort()[:-n_top_words - 1:-1]]
        print(f"  Topic {topic_idx}: {' '.join(topic_words)}")
```

```py
# Assuming topic_distributions, lda_model, vectorizer, and file_dict have already been defined

# Print topics for each document in the database
print_document_topics(file_dictionary, topic_distributions, lda_model, lda_vectorizer)

# Define your query
query = 'generative adversarial network images'
query = dataprocessor.preprocess(query)

# Print topics for the query
print_query_topics(query, lda_model, lda_vectorizer)
```

```py
Example Output

File: 3\. McCloskey, Cox, Champagne &amp; Bihl - Benefits of using blended generative adversarial network images to augment classification model training data sets - Copy.pdf
Topic distribution: [0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1 0.1]
  Topic 9: collection need machine look pattern make follow point hyperparameter level
  Topic 8: collection need machine look pattern make follow point hyperparameter level
  Topic 7: collection need machine look pattern make follow point hyperparameter level

File: Published Research - Extracting Insight from Small Corpora.pdf
Topic distribution: [0.00522037 0.00522037 0.00522404 0.00522037 0.95301298 0.00522037
 0.00522037 0.00522037 0.00522037 0.00522037]
  Topic 4: review word topic chatgpt corpus research business model customer data
  Topic 2: image model dataset training combine object truck car gan set
  Topic 9: collection need machine look pattern make follow point hyperparameter level

File: MS_THESIS - Using Generative Adversarial Networks to Augment Unmanned Aerial.pdf
Topic distribution: [0.00619424 0.00619424 0.94424855 0.00619424 0.00619753 0.00619424
 0.00619424 0.00619424 0.00619424 0.00619424]
  Topic 2: image model dataset training combine object truck car gan set
  Topic 4: review word topic chatgpt corpus research business model customer data
  Topic 9: collection need machine look pattern make follow point hyperparameter level

Query: generative adversarial network image
Topic distribution: [0.03350991 0.03350991 0.69841058 0.03350991 0.03351012 0.03350991
 0.03350991 0.03350991 0.03350991 0.03350991]
  Topic 2: image model dataset training combine object truck car gan set
  Topic 4: review word topic chatgpt corpus research business model customer data
  Topic 9: collection need machine look pattern make follow point hyperparameter level
```
