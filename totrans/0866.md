# 克服保护共享生成式人工智能环境中的安全挑战

> 原文：[`towardsdatascience.com/overcoming-security-challenges-in-protecting-shared-generative-ai-environments-1ffb27da1bde`](https://towardsdatascience.com/overcoming-security-challenges-in-protecting-shared-generative-ai-environments-1ffb27da1bde)

[免费链接](https://towardsdatascience.com/overcoming-security-challenges-in-protecting-shared-generative-ai-environments-1ffb27da1bde?sk=859dd0b0d33e5567b01596d873a4dfc3) => 请帮助[这样](https://www.linkedin.com/posts/hanheloiryan_overcoming-security-challenges-in-protecting-activity-7269387661981757443-MrZm?utm_source=share&utm_medium=member_desktop)的 LinkedIn 帖子来传播这篇文章。

## **简介**

让我们先概述一下该领域的现状：许多组织正在搭乘生成式人工智能的浪潮。在一项[最近的研究报告](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)中，超过 65%的组织报告称已在业务流程中实施了生成式人工智能。然而，经过仔细检查，这些应用中的大多数要么处于早期阶段，要么主要处于概念设计阶段，这主要是由于公司部署这些应用的乐观偏见。

![Pawel Czerwinski 在 Unsplash 上的照片](img/10c9a31c90ad63b91ff9ea1679b7962a.png)

由[Pawel Czerwinski](https://unsplash.com/@pawel_czerwinski?utm_source=medium&utm_medium=referral)在[Unsplash](https://unsplash.com?utm_source=medium&utm_medium=referral)上的照片

概念与生产之间的差距源于几个挑战：数据集成问题、遗留系统限制、用例回报率（ROI）考虑以及安全障碍。在本文中，我们将重点关注一个关键的安全方面——**多个租户的资源**。

在由生成式人工智能驱动的应用中，很少仅仅是关于编写文本或响应。大多数应用执行数据查找操作，向大型语言模型（LLM）提供相关信息以确保输出质量。当人工智能模型在针对多个客户或内部部门的生成式人工智能中使用时，我们通常让每个客户或部门内部使用不同的数据集。这一需求使得多租户成为确保安全和可扩展性的基本方面。

## **现实生活中的多租户问题**

为了展示多租户的必要性，让我们考虑两个来自现实生活的案例研究：

### **案例研究 1：一家外国国际银行公司的内部聊天机器人**

一家国际银行公司实施了一个由 RAG（检索增强生成工具）驱动的知识管理应用。该系统需要执行以下功能：

+   一般信息：在公司范围内可用的信息类型，例如，人力资源指南或法律合规性变更。

+   部门间租户：中央存储库的主要单元。与各种以全球为中心的部门（如人力资源部、财务部、开发与产品部）相关联的众多敏感、高度依赖的文档。所有这些部门都作为系统的租户。

在隐私方面，一个部门的员工不应查看其他部门的敏感信息，例如，人力资源部的员工不应接触到财务文件或产品开发敏感数据。

![现实生活中的多租户挑战](img/3eca87daaa95054efca2c2554cd773cd.png)

现实生活中的多租户挑战

### **案例研究 2：面向中小企业的云 ERP 系统**

一家商业 IT 公司依靠生成式人工智能方法来加速中小企业的客户服务。提供的应用程序使：

+   客户能够提交带有特定案例信息的支持请求。

+   支持人员能够在知识库信息中搜索来自更广泛受众的类似过往案例的能力。

另一个客户的数据，包括支持案例、知识库以及关于协议的其他敏感信息，不得与其他客户的数据混合。这确保了公司 A 的支持案例不会在公司 B 的支持回答中可见，即使两者都在使用相同的生成式人工智能平台。

在任何情况下，多租户不仅仅是蛋糕上的樱桃，它是绝对必要的。

### 多租户的挑战和选择适当的参数以定义正确平衡的问题

**信任和数据隔离**

允许一个租户访问另一个租户的数据会损害关系并违反关于个人信息保密性的法律义务。问题在于在不损害应用程序性能或开发者生产力的前提下，提供强大的数据隔离。过于复杂的隔离策略可能会降低性能，并且如果执行不当，还可能增加数据泄露的风险。

**开发者生产力**

新的通用人工智能（Gen AI）用例和应用将为不同的租户解决和扩展其需求的地域。在对象级别建立单独的数据集或访问控制确实会产生技术开销，这可能会减慢开发速度并在实施过程中增加错误。关键问题是，如何在不过度复杂化开发者工作且难以管理的情况下，为不同和多样化的访问设计有效且安全的控制措施。

**灵活性和定制化**

将会有不同的租户，他们会有不同的需求，因此架构应允许在不进行主要重开发的情况下进行不同级别的配置。目标是启用或定制特定于租户的功能或配置，而不违反系统设计。

开发者和架构师可以设计一个多租户系统，该系统能够有效解决数据隔离、安全和效率问题。然而，达到最佳的目标权衡并非易事，因为这需要尽职调查并对所有相关和适用的技术及商业影响有深入的理解。

## 多租户架构的解决方案

在处理生成式 AI 应用程序中的多租户时，可以应用许多架构技术以实现安全性、可扩展性和个性化。以下是有其优点、挑战和代码实现的三个实际解决方案：

### 选项 1：分离的集合

在这种方法中，每个租户雇主的数据都保存在特定数据库中的一个单独集合中。基于集合的权限被授予，这保证了不同租户的数据不会混合。

有效的隔离：这涉及到与一条记录相关的每个租户数据。角色被分配给特定的集合属性。安全和隐私通常很高。

然而，当部署许多租户时，这可能导致集合膨胀的问题。它需要应用程序后端对不同集合进行分类以进行查询。

![选项 1：分离的集合](img/672275a8bde091cf695be04c458944be.png)

选项 1：分离的集合

**定义集合访问的角色：**

```py
{
  "role": "HR_Access",
  "db": "Tenant_DB",
  "collection": "HR_Docs"
},
{
  "role": "Finance_Access",
  "db": "Tenant_DB",
  "collection": "Finance_Docs"
}
```

**动态集合路由：** 租户的标识符（X-Tenant-ID）包含在请求头中。后端根据此 X-Tenant-ID 动态确定适当的集合。

**向量搜索查询：** `$vectorSearch` 聚合操作符旨在与集合中托管的嵌入一起使用，以提供与输入查询向量最近的 n 个邻居。

**API 请求流程：** 租户发出一个指定租户唯一 ID 的向量搜索请求。后端将查询引导到租户集合中并执行搜索。

```py
 from flask import Flask, request, jsonify
from pymongo import MongoClient

# Initialize Flask app
app = Flask(__name__)

# MongoDB Atlas Connection
client = MongoClient("mongodb+srv://<username>:<password>@cluster.mongodb.net/")
db = client["TenantDB"]  # Replace with your database name

# Middleware to fetch tenant ID from request headers
@app.before_request
def fetch_tenant():
    tenant_id = request.headers.get("X-Tenant-ID")
    if not tenant_id:
        return jsonify({"error": "Tenant ID is required"}), 400
    request.tenant_id = tenant_id

# Route for vector search
@app.route('/vector-search', methods=['POST'])
def vector_search():
    try:
        # Get tenant-specific collection
        tenant_id = request.tenant_id
        collection_name = f"{tenant_id}_Collection"  # e.g., TenantA_Collection
        collection = db[collection_name]

        # Get input query vector and search parameters
        query_vector = request.json.get("vector")
        num_candidates = request.json.get("numCandidates", 10)
        limit = request.json.get("limit", 5)

        if not query_vector:
            return jsonify({"error": "Vector is required"}), 400

        # Perform vector search
        results = collection.aggregate([
            {
                "$vectorSearch": {
                    "vector": query_vector,
                    "path": "embedding",  # Field storing the embeddings
                    "numCandidates": num_candidates,
                    "limit": limit
                }
            }
        ])

        # Format the results
        results_list = [result for result in results]
        return jsonify(results_list)

    except Exception as e:
        return jsonify({"error": str(e)}), 500

# Start the Flask server
if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

### 选项 2：角色 + 内容集合控制

所有租户的信息都记录在同一个数据库中，但每个文档都包含一个重要的标识元数据。用户的角色和权限存储在其他单独的数据库中。此外，可以使用嵌入在查询语言中的元数据控制来控制访问。

通过在一个集合中托管所有租户的数据，消除了创建许多集合的需要。这使得组织和管理业务信息变得更加容易。由于有许多集合，因此比单独的集合更容易扩展。

正确的角色和元数据标签管理是至关重要的。

### **它是如何工作的？**

![选项 2：角色 + 内容集合控制](img/0a26552388285567885ab47315eb36a3.png)

选项 2：角色 + 内容集合控制

1.  **基于元数据的访问控制：**

每个文档都包含有关具有访问权限的资源角色或租户的相关元数据。元数据用于查询以过滤数据，从而控制对某些信息的访问。

1.  **用户角色管理：**

用户角色访问集合包含用户、角色、组和租户。• 使用这些信息，可以在查询执行时动态构建访问查询。

这种方法通过减少集合数量来简化存储和检索的复杂性。

### 如何实现它？

**用户角色集合示例**

```py
{
  "_id": "12345",
  "username": "user123",
  "roles": ["HR_Manager", "HR_Staff"],
  "tenant": "TenantA"
}
```

**文档内容集合示例**

```py
{
  "_id": "67890",
  "title": "Employee Handbook",
  "content": "HR policies and guidelines...",
  "roles": ["HR_Manager", "HR_Staff"],
  "tenant": "TenantA",
  "embedding": [0.123, 0.456, 0.789...]  // For vector search
}
```

**向量搜索索引定义**

在对集合进行相似性搜索查询之前，您需要首先在该集合上创建一个向量搜索索引。以下是您可以使用 **PyMongo 库**执行此操作的方法。

```py
from pymongo.mongo_client import MongoClient
from pymongo.operations import SearchIndexModel
import time

# Connect to your MongoDB Atlas deployment
uri = "<connectionString>"  # Replace with your MongoDB Atlas URI
client = MongoClient(uri)

# Access the database and collection
database = client["MultiTenantDB"]
# Access the Content Collection
collection = db["ContentCollection"]

# Define the vector search index model
search_index_model = SearchIndexModel(
    definition={
        "fields": [
            {
                "type": "vector",
                "path": "embedding",  # Field storing embeddings
                "numDimensions": 1536,  # Set to your embedding dimension size
                "similarity": "euclidean"  # Similarity metric (e.g., euclidean, cosine)
            },
            {
                "type": "filter",
                "path": "roles"  # Field for role-based filtering
            }
        ]
    },
    name="embedding_index",
    type="vectorSearch"
)

# Create the search index
result = collection.create_search_index(model=search_index_model)
print("New search index named " + result + " is building.")

# Wait for the index to be ready
print("Polling to check if the index is ready. This may take up to a minute.")
predicate = lambda index: index.get("queryable") is True

while True:
    indices = list(collection.list_search_indexes(result))
    if len(indices) and predicate(indices[0]):
        break
    time.sleep(5)

print(result + " is ready for querying.")
client.close()
```

**检索用户角色**

为了保持对系统的安全访问，系统从 UserAccess 集合中获取用户的角色。这些角色在执行向量搜索时充当过滤器的作用。

```py
def get_roles_by_user_id(user_id):
    """
    Fetch the roles assigned to a user from the UserAccess collection.
    """
    user = db["UserAccess"].find_one({"_id": user_id})
    return user["roles"] if user else []

# Example usage
user_roles = get_roles_by_user_id("user123")  # Replace with the actual user ID
print(f"Retrieved roles for user: {user_roles}")
```

**执行带有过滤器的向量搜索**

在获取角色后，系统在 DocumentAccessRights 集合中执行向量搜索。返回的文档被修剪，仅保留基于用户角色的可访问文档。

```py
def vector_search_with_filter(query_vector, user_roles):
    """
    Perform a vector search with metadata filtering.
    """
    results = db["ContentCollection"].aggregate([
        {
            "$vectorSearch": {
                "exact": False,
                "filter": {"roles": {"$in": user_roles}},
                "index": "embedding_index",  # Replace with your vector index name
                "limit": 10,
                "numCandidates": 100,
                "path": "embedding",  # Field storing the embeddings
                "queryVector": query_vector,  # Input query vector
            }
        }
    ])
    return list(results)

# Example usage
query_vector = [0.1, 0.2, 0.3]  # Replace with your actual query vector
search_results = vector_search_with_filter(query_vector, user_roles)
print(f"Search results: {search_results}")
```

用户角色检索和带有过滤选项的向量搜索是两个步骤的工作，这允许在 MongoDB Atlas 中实现安全且可扩展的多租户访问控制。通过这种配置，需要语义搜索和基于角色的访问控制的应用程序可以得到满足，因为元数据过滤与向量搜索功能相结合。

### **选项 3：利用 Credal AI 的权限服务**

[Credal AI](https://www.credal.ai/) 提供了一个全面的权限服务 API，它简化了动态、资源特定的授权检查。通过将此服务与 MongoDB Atlas 的向量搜索功能集成，组织可以确保用户只能访问他们被授权查看的数据，从而保持严格的数据隔离和安全。

**集中式授权管理**定义并强制执行跨各种资源和用户的访问策略。执行**即时 - 实时**授权检查，以确保用户在访问资源之前拥有必要的权限。高效处理复杂的访问控制需求，使其适用于大规模、多租户环境。

### 如何实现它？

![选项 3：利用 Credal AI 的权限服务](img/dc7d21fd74bfb6e6028e061e12f21376.png)

选项 3：利用 Credal AI 的权限服务

**在 Credal AI 中定义权限：**

我们需要在 Credal AI 权限服务中配置角色、用户和资源，并根据用户角色分配资源权限。

```py
curl -X POST https://api.credal.ai/v0/permissions/add 
-H "Authorization: Bearer <API_KEY>" 
-H "Content-Type: application/json" 
-d '{
  "resourceIdentifier": {
    "type": "external-resource-id",
    "externalResourceId": "resource123",
    "resourceType": "DOCUMENT"
  },
  "permissions": [
    {
      "role": "viewer",
      "userEmail": "[[email protected]](/cdn-cgi/l/email-protection)"
    }
  ]
}'
```

**执行授权检查：**

在授予资源访问权限之前，使用 Credal AI 的 API 验证用户的权限。

```py
import requests

def check_authorization(user_email, resource_id, api_key):
    url = "https://api.credal.ai/v0/permissions/checkResourceAuthorizationForUser"
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }
    data = {
        "resourceIdentifier": {
            "type": "external-resource-id",
            "externalResourceId": resource_id,
            "resourceType": "DOCUMENT"
        },
        "userEmail": user_email
    }
    response = requests.post(url, headers=headers, json=data)
    return response.json().get("authorized", False)

# Example usage
api_key = "<YOUR_API_KEY>"
is_authorized = check_authorization("[[email protected]](/cdn-cgi/l/email-protection)", "resource123", api_key)
if is_authorized:
    print("Access Granted")
else:
    print("Access Denied")
```

这种方法为开发者提供了完全的控制权。

**与 MongoDB Atlas 向量搜索集成：**

一旦设置完成，我们就可以执行向量搜索以检索相关文档。我们可以使用 Credal AI 的 API 来检查用户是否有权访问检索到的每个文档。

```py
from pymongo import MongoClient
import requests

# MongoDB Atlas Connection
client = MongoClient("mongodb+srv://<username>:<password>@cluster.mongodb.net/")
db = client["YourDatabase"]
collection = db["YourCollection"]

# Credal AI Authorization Check
def check_authorization(user_email, resource_id, api_key):
    url = "https://api.credal.ai/v0/permissions/checkResourceAuthorizationForUser"
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }
    data = {
        "resourceIdentifier": {
            "type": "external-resource-id",
            "externalResourceId": resource_id,
            "resourceType": "DOCUMENT"
        },
        "userEmail": user_email
    }
    response = requests.post(url, headers=headers, json=data)
    return response.json().get("authorized", False)

# Vector Search with Authorization
def vector_search_with_auth(query_vector, user_email, api_key):
    results = collection.aggregate([
        {
            "$vectorSearch": {
                "index": "vector_index",
                "queryVector": query_vector,
                "path": "embedding",
                "limit": 10,
                "numCandidates": 100
            }
        }
    ])
    authorized_results = []
    for result in results:
        resource_id = result["_id"]
        if check_authorization(user_email, resource_id, api_key):
            authorized_results.append(result)
    return authorized_results

# Example usage
query_vector = [0.1, 0.2, 0.3, ...]  # Replace with your query vector
api_key = "<YOUR_API_KEY>"
user_email = "[[email protected]](/cdn-cgi/l/email-protection)"
authorized_docs = vector_search_with_auth(query_vector, user_email, api_key)
for doc in authorized_docs:
    print(doc)
```

除了这种方法之外，Credal 还提供了**[Copilot API](https://docs.credal.ai/api-reference/copilots/send-message)**和**[权限搜索 API](https://docs.credal.ai/api-reference/search/search-document-collection)**，以实现无缝、高性能的查询。**Credal Copilot API**为特定用户查询生成精确、有引用的答案。**权限搜索 API**允许在文档集合中进行高性能、动态搜索，以探索更大的数据集。

### 选项 4：**OpenFGA 开源访问权限控制**

对于每个寻求动态实现细粒度访问控制的案例，OpenFGA（开放细粒度授权）是一个额外的选项。OpenFGA 允许您定义用户、角色和资源之间的关系和政策。这种方法与 MongoDB Atlas 或其他数据存储无缝集成，以管理多租户数据访问。

OpenFGA 允许定义动态租户访问的复杂策略。策略可以涉及诸如“如果用户 X 是租户 Z 的成员并且具有角色 R，则用户 X 可以读取文档 Y”的关系。

您可以为文档、集合或其他资源定义细粒度的权限。这对于高度定制和动态访问控制场景是理想的。

![选项 4：OpenFGA 开源访问权限控制](img/589817207b518476050b1c9ffd2bdf48.png)

选项 4：OpenFGA 开源访问权限控制

**在 OpenFGA 中定义授权模型示例**

授权模型定义了用户、角色和资源之间的关系。

```py
{
  "authorization_model_id": "model123",
  "type_definitions": {
    "document": {
      "relations": {
        "reader": {
          "this": {}
        },
        "editor": {
          "this": {}
        }
      }
    },
    "user": {
      "relations": {
        "member": {
          "this": {}
        }
      }
    }
  }
}
```

**关系**：

+   一个“阅读者”可以查看文档。

+   一个“编辑者”可以修改文档。

+   用户可以与特定文档或租户建立关系。

如何实现它？

```py
import asyncio
import requests
import json
import pymongo
from unstructured.partition.auto import partition
from openai import AzureOpenAI

class FGA_MDB_DEMO:
    def __init__(self, azure_endpoint, api_version, api_key, mongo_uri, fga_api_url, fga_store_id, fga_api_token, authorization_model_id, db_name, collection_name):
        self.az_client = AzureOpenAI(azure_endpoint=azure_endpoint, api_version=api_version, api_key=api_key)
        self.mongo_client = pymongo.MongoClient(mongo_uri)
        self.fga_api_url = fga_api_url
        self.fga_store_id = fga_store_id
        self.fga_api_token = fga_api_token
        self.authorization_model_id = authorization_model_id
        self.db_name = db_name
        self.collection_name = collection_name

    def generate_embeddings(self, text, model=""): 
        return self.az_client.embeddings.create(input = [text], model=model).data[0].embedding

    def check_authorization(self, tuple_key):
        url = f"{self.fga_api_url}/stores/{self.fga_store_id}/check"
        headers = {
            "Authorization": f"Bearer {self.fga_api_token}",
            "content-type": "application/json",
        }
        data = {
            "authorization_model_id": self.authorization_model_id,
            "tuple_key": tuple_key
        }
        response = requests.post(url, headers=headers, data=json.dumps(data))
        return response.json()

    def add_tuple(self, USER, RESOURCE):
        url = f"{self.fga_api_url}/stores/{self.fga_store_id}/write"
        headers = {
            "Authorization": f"Bearer {self.fga_api_token}",
            "content-type": "application/json",
        }
        data = {
            "writes": {
                "tuple_keys": [
                {
                    "user": "user:"+USER,
                    "relation": "viewer",
                    "object": "doc:"+RESOURCE
                }
                ]
            },
            "authorization_model_id": self.authorization_model_id
        }
        response = requests.post(url, headers=headers, data=json.dumps(data))
        return response.json()

    def search_tool(self, text, USER_ID):
        response = self.mongo_client[self.db_name][self.collection_name].aggregate([
        {
            "$vectorSearch": {
                "index": "vector_index",
                "queryVector": self.az_client.embeddings.create(model="text-embedding-ada-002",input=text).data[0].embedding,
                "path": "embeddings",
                "limit": 5,
                "numCandidates": 30
            }
        }, {"$project":{"_id":0, "embeddings":0, "metadata":0}}
        ])
        for doc in response:
            tuple_key = {"user":"user:"+USER_ID,"relation":"viewer","object":"doc:"+doc["source"]}
            response = self.check_authorization(tuple_key)
            if response['allowed']:
                print(f"Access Granted: User '{USER_ID}' has permission to read document '{doc['source']}'.")
            else:
                print(f"Access Denied: User '{USER_ID}' does not have permission to read document '{doc['source']}'.")

    def partition_pdf(self, resource):
        mdb_db = self.mongo_client[self.db_name]
        mdb_collection = mdb_db[self.collection_name]
        print("Clearing the db first...")
        mdb_collection.delete_many({})
        print("Database cleared.")
        print("Starting PDF document partitioning...")
        elements = partition(resource)
        for element in elements:
            mdb_collection.insert_one({
                "text":str(element.text),
                "embeddings":self.generate_embeddings(str(element.text), "text-embedding-ada-002"),
                "metadata": {
                    "raw_element":element.to_dict(),
                },
                "source":resource
            })
        print("PDF partitioning and database insertion completed successfully.")

    def fga_setup(self, user, resource):
        response = self.add_tuple(user, resource)
        print(f"FGA setup response: {response}")

    async def main(self, user, resource):
        print("Starting FGA setup...")
        self.fga_setup(user, resource)
        self.partition_pdf(resource)
        print("Waiting for index to be updated. This may take a few seconds...")
        await asyncio.sleep(15)
        print("Starting search tool...")
        self.search_tool("test",user)
        self.search_tool("test",user+"-denyme")
        print("Process completed successfully.")

if __name__ == "__main__":
    fga_mdb_demo = FGA_MDB_DEMO(
        azure_endpoint="",
        api_version="2024-04-01-preview",
        api_key="",
        mongo_uri="mongodb+srv://<username>:<password>@cluster.mongodb.net/",
        fga_api_url='http://localhost:8080',
        fga_store_id='01J8VP1HYCHN459VT76DQG0W2R',
        fga_api_token='',
        authorization_model_id='01J8VP3BMPZNFJ480G5ZNF3H0C',
        db_name="demo",
        collection_name="mdb_fga"
    )
    asyncio.run(fga_mdb_demo.main("demo_user", "demo.pdf"))
```

这段 Python 代码实现可以分成 3 个步骤：

**分区和嵌入生成**：

partition_pdf 函数将 PDF 分割成文本块，并使用 **Azure OpenAI** 为每个块生成嵌入。

**授权设置**：

add_tuple 函数在 OpenFGA 中定义关系，例如授予用户对特定文档的“查看”访问权限。

**向量搜索和授权检查**：

search_tool 函数使用 MongoDB Atlas 执行向量搜索，并使用 OpenFGA 检查访问权限。

请参阅 [Fabian Valle 的笔记本](https://github.com/ranfysvalle02/mdb-openfga)以获取有关此选项的更多详细信息。

## 结论

总结整个讨论，对于任何生成式 AI 应用，确定多租户级别是至关重要的，因为提高多租户级别可能会增强安全性、可扩展性和用户信心。然而，确保数据 CRUD 权限的组合通常是一项具有挑战性的任务。企业需要在安全性和允许定制或用户个性化之间找到适当的平衡。然后可以开发出能够实现信息安全共享的系统，同时在共享 AI 中适应和演变，这取决于所需的安全级别。

## 在你离开之前！🦸🏻‍♀️

1.  如果你觉得这篇文章有价值，并希望表达你的支持，**请‘点赞’这篇 LinkedIn 帖子。你还可以在 LinkedIn 帖子中找到免费友链。**你的参与将有助于扩大这篇文章的传播范围，你的支持对我来说是一个巨大的激励。✍🏻 🦾❤️

1.  为我的文章鼓掌 50 次，这真的会对我有很大帮助，并推动这篇文章被更多人看到。👏

1.  在 Medium（https://medium.com/@han.heloir）、LinkedIn（https://www.linkedin.com/in/hanheloiryan/）和订阅（https://medium.com/@han.heloir/about）上关注我，以获取我的最新文章。

## 你可能还感兴趣的其他故事：

> [**缩小巨人：生产中高维向量效率**](https://ai.gopubby.com/shrinking-the-giant-high-dimensional-vector-efficiency-in-production-26408df5b431)
> 
> [**使用缓存最大化生产中 AI 效率：成本效益的性能提升器**](https://towardsdatascience.com/maximizing-ai-efficiency-in-production-with-caching-a-cost-efficient-performance-booster-9b8afd200efd)
> 
> [**生成式 AI 的未来是代理式：你需要知道的信息**](https://towardsdatascience.com/the-future-of-generative-ai-is-agentic-what-you-need-to-know-01b7e801fa69)
> 
> [**分块的艺术：提升 RAG 架构中 AI 性能**](https://towardsdatascience.com/the-art-of-chunking-boosting-ai-performance-in-rag-architectures-acdbdb8bdc2b)
