# LLM-Powered Parsing and Analysis of Semi-Structured & Structured Documents

> 原文：[`towardsdatascience.com/llm-powered-parsing-and-analysis-of-semi-structured-structured-documents-f03ac92f063e`](https://towardsdatascience.com/llm-powered-parsing-and-analysis-of-semi-structured-structured-documents-f03ac92f063e)

### 如何从您的文档中提取所需信息

文档解析是将文档内容（非结构化或半结构化）分析以提取特定信息或将内容转换为更结构化格式的过程。文档解析的目标是将文档分解为其组成部分并解释这些部分。对于处理大量各种格式的数据的组织来说，文档解析非常有用，需要自动数据提取。在商业中，文档解析可能有多种用例，例如发票处理、法律合同的分析、来自多个来源的客户反馈分析以及财务报表分析，仅举几例。

在大型语言模型（LLMs）出现之前，文档解析是通过预定义的规则，如正则表达式（Regex）来完成的。然而，这些规则缺乏灵活性，并且仅限于预定义的结构。现实世界的文档往往存在不一致性，并不遵循固定的结构或格式。这就是 LLMs 在提取半结构化或非结构化文档中的特定信息以进行进一步分析方面具有巨大潜力的地方。

在本文中，我将通过一个实际案例来解释如何使用 LLM 自动从半结构化和非结构化文档中提取所需信息，并随后分析这些信息。本实验中使用的文档包括我们[FAIR (Finnish AI Region)](https://www.fairedih.fi/en/frontpage/)项目中对公司 AI 成熟度、当前解决方案、AI 集成需求、AI 集成未来计划、技术专长、从 AI 顾问处寻求的服务以及 AI 专家的详细建议的数据。从这些文档中提取关键信息及其后续分析可以提供关于各行业 AI 采用趋势的最新趋势的有用见解，以及公司在实施 AI 解决方案时面临的特定需求和挑战，以及目前需求量大的 AI 技术类型。

下图显示了使用 LLM 进行文档解析和后续分析的整个工作流程。

![使用 LLM 和数据分析的文档解析工作流程（图片由作者提供）](img/5e25b83ec7c012de33ee3c73a0a9cc5d.png)

使用 LLM 和数据分析的文档解析工作流程（图片由作者提供）

***实现此整个工作流程的代码可在[GitHub](https://github.com/umairalipathan1980/LLM-Powered-Document-Parsing-and-Analysis)上找到。***

让我们一步一步地来探讨这些步骤。

### 1. 文本提取

本例中使用的文档包括我们在咨询会议后向公司提供的 AI 咨询反馈。这些公司包括希望将 AI 集成到其业务或希望推进其现有 AI 解决方案的初创公司和成熟公司。反馈文档是一个半结构化文档，其格式如下所示。由于隐私限制，此文档中的姓名和其他信息已更改。

![我们 AI 咨询反馈的示例文档（图片由作者提供）](img/91d3b83bd9a19f7c5a090ae04be99208.png)

我们 AI 咨询反馈的示例文档（图片由作者提供）

AI 专家为每个字段提供他们的分析。然而，随着数百个此类文档的出现，从数据中提取见解变得具有挑战性。为了从这些数据中获得见解，需要将其转换为简洁、结构化的格式，以便可以使用现有的统计或机器学习方法进行分析。手动执行此转换不仅劳动密集且耗时，而且容易出错。

除了文档中显而易见的信息，如公司名称、咨询日期和涉及的专家（们）外，我还旨在提取用于进一步分析的具体细节。这些包括每个公司运营的主要行业或领域、当前提供的解决方案的简要描述、AI 主题（们）、公司类型、AI 成熟度水平、目标以及建议的简要总结。这种提取需要在每个字段相关的详细文本上执行。此外，反馈模板随着时间的推移而演变，这导致了格式不一致的文档。

在我们讨论从文档中提取文本之前，请注意，以下库需要安装才能运行本文中使用的完整代码。

```py
# Install the required libraries
!pip install tqdm  # For displaying a progress bar for document processing
!pip install requests  # For making HTTP requests
!pip install pandas  # For data manipulation and analysis
!pip install python-docx  # For processing Word documents
!pip install plotly  # For creating interactive visualizations
!pip install numpy  # For numerical computations
!pip install scikit-learn  # For machine learning algorithms and tools
!pip install matplotlib  # For creating static, animated, and interactive plots
!pip install openai  # For interacting with the OpenAI API
!pip install seaborn  # For statistical data visualization
```

以下代码使用 *python-docx* 库从文档（.docx 格式）中提取文本。提取所有格式的文本非常重要，包括段落、表格、标题和页脚。

```py
def extract_text_from_docx(docx_path: str):
    """
    Extract text content from a Word (.docx) file.
    """
    doc = docx.Document(docx_path)
    full_text = []

    # Extract text from paragraphs
    for para in doc.paragraphs:
        full_text.append(para.text)

    # Extract text from tables
    for table in doc.tables:
        for row in table.rows:
            for cell in row.cells:
                full_text.append(cell.text)

    # Extract text from headers and footers 
    for section in doc.sections:
        header = section.header
        footer = section.footer
        for para in header.paragraphs:
            full_text.append(para.text)
        for para in footer.paragraphs:
            full_text.append(para.text)

    return 'n'.join(full_text).strip()
```

### 2. 设置 LLM 提示

我们需要指导 LLM 如何从文档中提取所需信息。同时，我们还需要解释要提取的每个感兴趣字段的含义，以便它能从文档中提取语义匹配的信息。这一点尤为重要，因为一个包含一个或多个单词的所需字段可能有几种不同的解释方式。例如，我们需要解释“*目标*”的含义，它基本上指的是公司对 AI 集成的计划或它希望如何推进其现有解决方案。因此，为这个目的制定正确的提示非常重要。

我在 *system prompt* 中设置了指令来引导 LLM 的行为。*input prompt* 包含 LLM 要处理的数据。系统提示如下。

```py
# System prompt with extraction instructions
system_message = """
You are an expert in analyzing and extracting information from the feedback forms written by AI experts after AI advisory sessions with companies.  
Please carefully read the provided feedback form and extract the following 15 key information. Make sure that the key names are exactly the same as 
given below. Do not create any additional key names other than these 15\. 
Key names and their descriptions:
1\. Company name: name of the company seeking AI advisory
2\. Country: Company's country [output 'N/A' if not available]
3\. Consultation Date [output 'N/A' if not available]
4\. Experts: persons providing AI consultancy [output 'N/A' if not available]
5\. Consultation type: Regular or pop-up [output 'N/A' if not available]
6\. Area/domain: Field of the company's operations. Some examples: healthcare, industrial manufacturing, business development, education, etc. 
7\. Current Solution: description of the current solution offered by the company. The company could be currently in ideation phase. Some examples of 'Current Solution' field include i) Recommendation system for cars, houses, and other items, ii) Professional guidance system, iii) AI-based matchmaking service for educational peer-to-peer support. [Be very specific and concise]
8\. AI field: AI's sub-field in use or required. Some examples: image processing, large language models, computer vision, natural language processing, predictive modeling, speech recognition, etc. [This field is not explicitly available in the document. Extract it by the semantic understanding of the overall document.]
9\. AI maturity level: low, moderate, high [output 'N/A' if not available].
10\. Company type: 'startup' or 'established company'
11\. Aim: The AI tasks the company is looking for. Some examples: i) Enhance AI-driven systems for diagnosing heart diseases, ii) to automate identification of key variable combinations in customer surveys, iii) to develop AI-based system for automatic quotation generation from engineering drawings, iv) to building and managing enterprise-grade LLM applications. [Be very specific and concise]
12\. Identified target market: The targeted customers. Some examples: healthcare professionals, construction firms, hospitality, educational institutions, etc. 
13\. Data Requirement Assessment: The type of data required for the intended AI integration? Some examples: Transcripts of therapy sessions, patient data, textual data, image data, videos, etc. 
14\. FAIR Services Sought: The services expected from FAIR. For instance, technical advice, proof of concept. 
15\. Recommendations: A brief summary of the recommendations in the form of key words or phrase list. Some examples: i) Focus on data balance, monitor for bias, prioritize transparency, ii) Explore machine learning algorithms, implement decision trees, gradient boosting. [Be very specific and concise] 
Guidelines:
- Very important: do not make up anything. If the information of a required field is not available, output 'N/A' for it.
- Output in JSON format. The JSON should contain the above 15 keys.
"""
```

> 强调 LLM 应该关注的内容非常重要。例如，需要提取的关键元素数量，使用与指定完全相同的字段名，以及如果信息不可用则不发明任何信息。对每个字段进行解释以及一些所需信息的示例（如果可能的话）也很重要。值得指出的是，最佳的提示可能不会在第一次尝试中就制作出来。

### 3. 处理文档

处理文档指的是将数据发送到 LLM 进行解析。我使用了 OpenAI 的*[gpt-4o-mini](https://platform.openai.com/docs/models/gpt-4o-mini)*模型进行文档解析，这是一个经济且智能的小型模型，适用于快速、轻量级任务。*GPT-4o mini*比 GPT-3.5 Turbo 更便宜且功能更强大。然而，像*[Llama](https://huggingface.co/models?other=llama)*、*[Mistral](https://docs.mistral.ai/getting-started/models/)*或*[Phi-3](https://azure.microsoft.com/en-us/products/phi-3)*这样的开源 LLM 的轻量级版本也可以为此目的进行测试。

以下代码遍历目录及其子目录以查找 AI 咨询文档（.docx 格式），从每个文档中提取文本，并通过 API 调用将文档发送到 _gpt-4o-min_i。

```py
def process_files(directory_path: str, api_key: str, system_message: str):
    """
    Process all .docx files in the given directory and its subdirectories,
    send their content to the LLM, and store the JSON responses.
    """
    json_outputs = []
    docx_files = []

    # Walk through the directory and its subdirectories to find .docx files
    for root, dirs, files in os.walk(directory_path):
        for file in files:
            if file.endswith(".docx"):
                docx_files.append(os.path.join(root, file))

    if not docx_files:
        print("No .docx files found in the specified directory or sub-directories.")
        return json_outputs

    # Iterate through all .docx files in the directory with a progress bar
    for file_path in tqdm(docx_files, desc="Processing files...", unit="file"):
        filename = os.path.basename(file_path)
        extracted_text = extract_text_from_docx(file_path)
        # Prepare the user message with the extracted text
        input_message = extracted_text

        # Prepare the API request payload
        headers = {
            "Content-Type": "application/json",
            "Authorization": f"Bearer {api_key}"
        }
        payload = {
            "model": "gpt-4o-mini",
            "messages": [
                {"role": "system", "content": system_message},
                {"role": "user", "content": input_message}
            ],
            "max_tokens": 2000,
            "temperature": 0.2
        }

        # Send the request to the LLM API
        response = requests.post("https://api.openai.com/v1/chat/completions", headers=headers, json=payload)

        # Extract the JSON response
        json_response = response.json()
        content = json_response['choices'][0]['message']['content'].strip("```jsonn").strip("```py")
        parsed_json = json.loads(content)

        # Normalize the parsed JSON output
        normalized_json = normalize_json_output(parsed_json)

        # Append the normalized JSON output to the list
        json_outputs.append(normalized_json)

    return json_outputs
```

在调用负载中，我将最大令牌数(_max*tokens*)设置为 2000，以容纳输入/输出令牌。我设置了一个相对较低的*温度*（0.2），这样 LLM 就不会有高创造力，这对于这项任务是不必要的。高温度可能导致 LLM 产生幻觉，即 LLM 可能会发明新的信息。

LLM 的响应以 JSON 对象的形式接收，并在下一节中进一步解析和标准化。

### 4. 解析 LLM 输出

如上图代码所示，API 的响应以 JSON 对象(_parsed*json*)的形式接收，并使用以下函数进一步标准化。

```py
def normalize_json_output(json_output):
    """
    Normalize the keys and convert list values to comma-separated strings.
    """
    normalized_output = {}
    for key, value in json_output.items():
        normalized_key = key.lower().replace(" ", "_")
        if isinstance(value, list):
            normalized_output[normalized_key] = ', '.join(value)
        else:
            normalized_output[normalized_key] = value
    return normalized_output
```

此函数通过将键转换为小写并替换空格为下划线来标准化 JSON 对象的键。此外，它将任何列表值转换为以逗号分隔的字符串，以便更容易处理和分析数据。

包含从所有文档中提取的关键信息的标准化 JSON 对象(_json*outputs*)最终被保存到 Excel 文件中。

```py
def save_json_to_excel(json_outputs, output_file_path: str):
    """
    Save the list of JSON objects to an Excel file with a SNO. column.
    """
    # Convert the list of JSON objects to a DataFrame
    df = pd.DataFrame(json_outputs)

    # Add a Serial Number (SNO.) column
    df.insert(0, 'SNO.', range(1, len(df) + 1))

    # Ensure all columns are consistent and save the DataFrame to an Excel file
    df.to_excel(output_file_path, index=False)
```

下图显示了 Excel 文件的一个快照。由 LLM 驱动的解析产生了与所需字段相关的精确信息。快照中的“N/A”表示文档中不可用的数据（旧的反馈模板缺少此信息）。

![包含从所有 AI 咨询反馈文档中提取信息的 Excel 文件（图片由作者提供）](img/ea53e5d907834547d24cbd05d7ac1b66.png)

包含从所有 AI 咨询反馈文档中提取信息的 Excel 文件（图片由作者提供）

最后，以下是调用上述所有函数的代码。请注意，运行此代码需要 OpenAI 的 API 密钥。

```py
# Directory containing files
directory_path = 'Documents'
# API key for GPT-4-mini
api_key = 'YOUR_OPENAI_API_KEY'
# Process files and get the JSON outputs
json_outputs = process_files(directory_path, api_key, system_message)

if json_outputs:
    # Save the JSON outputs to an Excel file
    output_file_path = 'processed-gpt-o-mini.xlsx'
    save_json_to_excel(json_outputs, output_file_path)
    print(f"Processed data has been saved to {output_file_path}")
else:
    print("No .docx file found.")
```

我还解析了一些相同文档的非结构化版本。以下是相同 AI 反馈的非结构化版本快照。由于隐私限制，此版本中的名称和重要细节已更改。

![展示 AI 咨询反馈非结构化版本的快照（作者图片）](img/d3f390befa7a47fa9b29aa1681de6e61.png)

展示 AI 咨询反馈非结构化版本解析的快照（作者图片）

解析提供了相同精确和准确的信息。以下展示了解析结果的快照。

![展示 AI 咨询反馈非结构化版本解析的快照（作者图片）](img/faf047e24631438805cc7381a6227be6.png)

展示 AI 咨询反馈非结构化版本解析的快照（作者图片）

### 5. 执行数据分析

现在我们有了结构化文档，我们可以对这份数据进行多种分析。即使是 LLM 也可以进一步用于建议多种分析，甚至可以使用给定数据进行分析，或帮助编写分析代码。例如，我快速进行了以下两个分析，以找到公司的 AI 成熟度水平分布和公司类型分布。以下代码生成了这些分布的视觉洞察。

```py
import pandas as pd
import plotly.express as px

# Load the dataset
file_path = 'processed-gpt-o-mini.xlsx' # Update this to match your file path
data = pd.read_excel(file_path)

# Convert fields to lowercase
data['ai_maturity_level'] = data['ai_maturity_level'].str.lower()
data['company_type'] = data['company_type'].str.lower()

# Plot for AI Maturity Level
fig_ai_maturity = px.bar(data, 
                         x='ai_maturity_level', 
                         title="AI Maturity Level Distribution",
                         labels={'ai_maturity_level': 'AI Maturity Level', 'count': 'Number of Companies'})

# Update layout for AI Maturity Level plot
fig_ai_maturity.update_layout(
    xaxis_title="AI Maturity Level",
    yaxis_title="Number of Companies",
    xaxis={'categoryorder':'total descending'},  # Order bars by descending number of companies
    yaxis=dict(type='linear'),
    showlegend=False
)

# Display the AI Maturity Level figure
fig_ai_maturity.show()

# Plot for Company Type
fig_company_type = px.bar(data, 
                          x='company_type', 
                          title="Company Type Distribution",
                          labels={'company_type': 'Company Type', 'count': 'Number of Companies'})

# Update layout for Company Type plot
fig_company_type.update_layout(
    xaxis_title="Company Type",
    yaxis_title="Number of Companies",
    xaxis={'categoryorder':'total descending'},  # Order bars by descending number of companies
    yaxis=dict(type='linear'),
    showlegend=False
)

# Display the Company Type figure
fig_company_type.show()
```

这里是此代码生成的图表。

![展示公司类型分布的快照（作者图片）](img/524961b3c92e458d5234dfd5f776141b.png)

公司类型的分布（作者图片）

![展示寻求 AI 咨询的公司 AI 成熟度水平的分布快照（作者图片）](img/28ed9453f4193152572d202b1e50229c.png)

寻求 AI 咨询的公司 AI 成熟度水平的分布（作者图片）

可以对领域/领域、当前解决方案、AI 领域、目标市场和专家建议等字段进行进一步分析，以找到这些字段的主要主题或聚类。为了演示目的，我只对领域/领域字段进行了聚类，以找到这些公司运营的主要行业。

为了这个目的，我执行了以下步骤。

1.  使用 OpenAI 的*text-embedding-3-small*嵌入模型计算了`area/domain`字段中的文本嵌入。或者，也可以使用如*[all-MiniLM-L12-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L12-v2)*这样的开源嵌入模型。

1.  对嵌入应用了 K-means 聚类算法，并尝试了不同的聚类数量以找到最佳数量。这是通过计算每个聚类结果的 Silhouette 分数来评估聚类质量，选择 Silhouette 分数最高的聚类数量作为最佳数量。

1.  使用最佳聚类数量对数据进行聚类。

1.  将聚类发送到 *gpt-4o-mini* 模型，根据聚类内所有数据点的语义相似性为每个聚类分配标签。

1.  使用标记的聚类来表示寻求人工智能咨询的公司所属的主要行业。

想了解更多关于嵌入的信息，请参阅我的以下文章。

> [**嵌入对语义搜索的强大作用**](https://medium.com/@umairali.khan/the-power-of-embeddings-for-semantic-search-8883f3fe8ba2)

以下代码使用 OpenAI 的 _text-embedding-3-small_e 嵌入模型计算嵌入。

```py
def fetch_embeddings(texts, filename):
    # Check if the embeddings file already exists
    if os.path.exists(filename):
        print(f"Loading embeddings from {filename}...")
        with open(filename, 'rb') as f:
            embeddings = pickle.load(f)
    else:
        print("Computing embeddings...")
        embeddings = []
        for text in texts:
            embedding = client.embeddings.create(input=[text], model="text-embedding-3-small").data[0].embedding
            embeddings.append(embedding)
        embeddings = np.array(embeddings)
        # Save the embeddings to a file for future use
        print(f"Saving embeddings to {filename}...")
        with open(filename, 'wb') as f:
            pickle.dump(embeddings, f)
    return embeddings
```

在计算嵌入后，以下代码片段使用计算出的嵌入进行 k-means 聚类以找到最佳聚类数。在计算嵌入之前，计算区域/域字段中的唯一名称；然而，跟踪原始索引以供后续分析也很重要。*area/domain* 字段中的唯一名称包含在 _deduplicated*domains* 列表中。

```py
# Load the dataset
file_path = 'C:/Users/h02317/Downloads/processed-gpt-o-mini.xlsx'
data = pd.read_excel(file_path)

# Extract the "area/domain" field and process the data
area_domain_data = data['area/domain'].dropna().tolist()

# Deduplicate the data while keeping track of the original indices
deduplicated_domains = []
original_to_dedup = []
for item in area_domain_data:
    item_lower = item.strip().lower()
    if item_lower not in deduplicated_domains:
        deduplicated_domains.append(item_lower)
    original_to_dedup.append(deduplicated_domains.index(item_lower))
# Fetch embeddings for all deduplicated domain data points
embeddings = fetch_embeddings(deduplicated_domains, filename="all_domains_embeddings_2.pkl")

# Determine the optimal number of clusters using the silhouette score
silhouette_scores = []
K_range = list(range(2, len(deduplicated_domains)))  # Testing between 2 and the total number of unique domains
print('Finding optimal number of clusters')
for k in K_range:
    kmeans = KMeans(n_clusters=k, random_state=42)
    kmeans.fit(embeddings)
    score = silhouette_score(embeddings, kmeans.labels_)
    silhouette_scores.append(score)

# Find the optimal number of clusters
optimal_k = K_range[np.argmax(silhouette_scores)]
print(f'Optimal number of clusters: {optimal_k}')
# Plot the silhouette scores
plot_silhouette_scores(K_range, silhouette_scores, optimal_k)
```

以下图表显示了所有聚类的轮廓分数和最佳聚类数。

![通过不同数量的聚类进行 k-means 聚类计算出的轮廓分数。最高的轮廓分数表示最佳聚类数（n=11）](img/dc504a9968309a7f8498822eb4a08c2a.png)

通过不同数量的聚类进行 k-means 聚类计算出的轮廓分数。最高的轮廓分数表示最佳聚类数（n=11）（图片由作者提供）

使用以下代码片段，以最佳聚类数（_optimal*k*）进行聚类。具有唯一数据点的聚类存储在 _dedup*clusters* 中。这些聚类也映射到原始数据点，并存储在 _original*clusters* 中以供后续使用。

```py
# Perform k-means clustering with the optimal number of clusters
kmeans = KMeans(n_clusters=optimal_k, random_state=42)
kmeans.fit(embeddings)
dedup_clusters = kmeans.labels_

# Map clusters back to the original data points
original_clusters = [dedup_clusters[idx] for idx in original_to_dedup]
```

将 _original*clusters* 发送到 *gpt-4o-mini* 模型进行标签分配。以下代码片段显示了与有效载荷一起发送的系统和输入提示。输出以 JSON 格式接收。为此任务，选择较高的温度（0.7），以便模型在分配合适的标签时能够发挥一些创造力。

```py
# Function to label clusters using GPT-4-o-mini
def label_clusters_with_gpt(clusters, api_key):
    # Prepare the input for GPT-4
    cluster_descriptions = []
    for cluster_id, data_points in clusters.items():
        cluster_descriptions.append(f"Cluster {cluster_id}: {', '.join(data_points)}")

    # Prepare the system and input messages
    system_message = "You are a helpful assistant"
    input_message = (
        "Please label each of the following clusters with a concise, specific label based on the semantic similarity "
        "of the data points within each cluster."
        "Output in a JSON format where the keys are cluster numbers and the values are cluster labels."
        "nn" + "n".join(cluster_descriptions)
    )

    # Set up the request payload
    headers = {
        "Content-Type": "application/json",
        "Authorization": f"Bearer {api_key}"
    }
    payload = {
        "model": "gpt-4o-mini",  # Model name
        "messages": [
            {"role": "system", "content": system_message},
            {"role": "user", "content": input_message}
        ],
        "max_tokens": 2000,
        "temperature": 0.7
    }

    # Send the request to the API
    response = requests.post("https://api.openai.com/v1/chat/completions", headers=headers, json=payload)

    # Extract and parse the response
    if response.status_code == 200:
        response_data = response.json()
        response_text = response_data['choices'][0]['message']['content'].strip()
        try:
            # Ensure that the JSON is correctly formatted
            response_text = response_text.replace("```json", "").replace("```py", "").strip()
            cluster_labels = json.loads(response_text)
        except json.JSONDecodeError as e:
            print("Failed to parse JSON:", e)
            cluster_labels = {}

        return cluster_labels
    else:
        print(f"Request failed with status code {response.status_code}")
        print("Response Body:", response.text)
        return None
```

以下函数，_clusters_to*dataframe*，将 *gpt-4o-mini* 的 JSON 输出转换为结构化的 pandas DataFrame。它通过将每个聚类的标签、相关数据点和原始数据点的数量转换为表格格式来组织标记的聚类。该函数确保每个聚类通过其编号、标签和内容清晰识别，使其更容易分析和可视化聚类结果。结果数据帧按聚类编号排序，提供干净、有序的数据视图。

```py
# Function to convert the JSON labeled clusters into a DataFrame
def clusters_to_dataframe(cluster_labels, clusters, original_clustered_data):
    data = {"Cluster Number": [], "Label": [], "Data Points": [], "Original Data Points": []}

    # Iterate through the cluster labels
    for cluster_num, label in cluster_labels.items():
        cluster_num = int(cluster_num)  # Convert cluster number to integer
        data["Cluster Number"].append(cluster_num)
        data["Label"].append(label)
        data["Data Points"].append(repr(clusters[cluster_num]))  # Use repr to retain the original list format
        data["Original Data Points"].append(len(original_clustered_data[cluster_num]))  # Count original data points

    # Convert to DataFrame and sort by "Cluster Number"
    df = pd.DataFrame(data)
    df = df.sort_values(by='Cluster Number').reset_index(drop=True)
    return df
```

该函数返回的最终数据帧如下所示。

![由 gpt-4o-mini 分配给每个聚类的标签。这些标签代表公司所属的主要行业。"Original Data Points"代表每个行业中公司的数量（作者图片）](img/b3cdc1aecce75cfc0564d2ba27751be1.png)

由 gpt-4o-mini 分配给每个聚类的标签。这些标签代表公司所属的主要行业。"Original Data Points"代表每个行业中公司的数量（作者图片）

以下代码片段绘制了每个行业中公司数量的可视化。

```py
'''draw visualization'''
import plotly.express as px

# Use the "Original Data Points" column for the number of companies
df_labeled_clusters['No. of companies'] = df_labeled_clusters['Original Data Points']

# Create the Plotly bar chart
fig = px.bar(df_labeled_clusters, 
             x='Label', 
             y='No. of companies', 
             title="Number of Companies per Sector", 
             labels={'Label': 'Sectors', 'No. of companies': 'No. of Companies'})

# Update layout for better visibility
fig.update_layout(
    xaxis_title="Sectors",
    yaxis_title="No. of Companies",
    xaxis={'categoryorder':'total descending'},  # Order bars by descending number of companies
    yaxis=dict(type='linear'),
    showlegend=False
)

# Display the figure
fig.show()
```

![每个行业/聚类的公司数量（作者图片）](img/2e9d710e0c3a53dea9240255c12b8b6f.png)

每个行业/聚类的公司数量（作者图片）

### 结论

在这篇文章中，我展示了如何使用 LLM 将半结构化和非结构化文档中的数据转换为结构化格式。随后，可以使用传统的机器学习和统计方法进一步分析这些结构化数据。

为了说明目的，我只关注对"*area/domain*"字段进行聚类，以识别公司运营的主要行业。然而，这种方法可以扩展到其他各种数据字段，例如识别公司提供的当前解决方案类型、分析正在使用或考虑中的 AI 技术、聚类"*aim*"字段以揭示商业中的主要 AI 趋势、检查"_data_requirement*assessment*"字段以了解现有的数据需求，以及聚类"_fair_services*sought*"字段以找到公司的主要咨询兴趣。此外，包含跨不同领域丰富咨询数据的"*recommendation*"字段也可以使用这种技术进行分析。

由于隐私限制，我无法分享原始数据集。然而，我已经在[GitHub](https://github.com/umairalipathan1980/LLM-Powered-Document-Parsing-and-Analysis)上提供了样本文档，这些文档可以用来运行和测试整个代码。

这种方法和代码不仅限于在本演示中使用的特定文档。代码和 LLM 参数，尤其是提示，可以适应其他类型的文档。代码也可以修改为解析图像中的数据（例如，扫描的发票、金融和医疗保健文件等）以及随后的分析。

* * *

*如果你喜欢这篇文章，请为文章鼓掌，并在 Medium 和/或[LinkedIn](http://www.linkedin.com/in/uakhan80)上关注我*。

* * *

### GitHub

要查看完整的代码参考，请查看我的存储库：

> [**GitHub – umairalipathan1980/LLM-Powered-Document-Parsing-and-Analysis: 用于提取关键信息的存储库**](https://github.com/umairalipathan1980/LLM-Powered-Document-Parsing-and-Analysis)

### 参考文献和其他你可能喜欢的相关帖子

Magyar, Dávid, 和 Sándor Szénási. "通过正则表达式解析。" *2021 IEEE 第 19 届世界应用机器智能和信息学研讨会（SAMI）*。IEEE，2021。

[`platform.openai.com/docs/models/gpt-4o-mini`](https://platform.openai.com/docs/models/gpt-4o-mini)

> [**使用语义匹配推荐审稿人/专家**](https://medium.com/@umairali.khan/recommending-reviewers-experts-using-semantic-matching-0b7b24c4e11a)
> 
> [**使用大型语言模型从大型结构化文档中排名和选择数据**](https://medium.com/@umairali.khan/ranking-and-selecting-data-from-large-structured-documents-using-large-language-models-2d9816bca1c7)
> 
> [**使用大型语言模型嵌入进行文本聚类**](https://arxiv.org/html/2403.15112v1)
