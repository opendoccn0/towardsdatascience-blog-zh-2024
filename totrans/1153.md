# 你需要知道的三个重要的 Pandas 函数

> 原文：[`towardsdatascience.com/three-important-pandas-functions-you-need-to-know-32325f96e3a4`](https://towardsdatascience.com/three-important-pandas-functions-you-need-to-know-32325f96e3a4)

如果你问哪个 Python 库是数据科学家最常使用的，答案无疑是 Pandas。Pandas 用于通过分析、清理、探索和操作数据等功能来处理数据集。此外，Pandas 还可以用于运行描述性统计分析。使用 Python 进行项目的数据科学家从第一天开始就会熟悉 Pandas。那么，我今天为什么要讨论 Pandas 呢？

实际上，有几个 Pandas 函数是许多用户倾向于忽视或未能充分探索的。因此，我将在今天的文章中讨论这些函数。

* * *

## 自定义函数 apply() 方法

apply() 方法沿 DataFrame 或 Series 的轴应用自定义函数。***这种方法对于需要使用用户定义的函数操作数据且需要使数据转换更加灵活的复杂计算非常有用。*** 例如，如果你想要清理包含混乱的产品名称和价格的数据集，你需要正确对齐产品名称，使用单词 "Inch" 而不是符号，添加适当的间距，保留单词的正确大小写，并在价格列中删除美元符号。你可以通过循环语句来管理所有这些任务以实现预期的结果。

```py
import pandas as pd
import numpy as np

# Create data
data = {
    'product_name': [
        'LAPTOP HP 15"  ', 
        '  iphone 13 pro', 
        'Samsung TV 55inch',
        ' airpods PRO 2nd gen  ',
        'DELL monitor 27"'
    ],
    'price_string': [
        '$899.99', 
        '1099.00$', 
        '$799.50', 
        '$249.99 ', 
        '$399'
    ]
}

df = pd.DataFrame(data)

# Show original dataset
print("Original Data:")
print(df)
print("n" + "="*50 + "n")

# Define rules for special cases
UPPERCASE_WORDS = ['TV', 'HP', 'PRO']
PRESERVED_CASES = ['2nd']

# Method 1: 
def process_method_1(df):
    clean_names, clean_prices = [], []
    for index, row in df.iterrows():
        # Clean name: handle special cases using rules
        name = row['product_name'].strip()
        name = name.replace('"', ' Inch').replace('inch', ' Inch')
        words = name.split()
        cleaned_words = []
        for word in words:
            if word.upper() in UPPERCASE_WORDS:
                cleaned_words.append(word.upper())
            elif word.lower() in [w.lower() for w in PRESERVED_CASES]:
                cleaned_words.append(word.lower())
            else:
                cleaned_words.append(word.title())
        clean_names.append(' '.join(cleaned_words))
        clean_prices.append(float(row['price_string'].strip().replace('$', '').rstrip('$')))
    return pd.DataFrame({'clean_name': clean_names, 'clean_price': clean_prices})

# Show results from Method 1
print("Cleaned Data (Mehtod 1):")
print(process_method_1(df))
print("n" + "="*50 + "n")
```

![作者截图](img/aad82d2a28c70a1e921f565b306eb6b8.png)

作者截图

然而，我们也可以使用 apply() 方法来简化代码，如下所示：

```py
# Method 2: 
def clean_name(name):
    name = name.strip().replace('"', ' Inch').replace('inch', ' Inch')
    return ' '.join(word.upper() if word.upper() in UPPERCASE_WORDS
                   else word.lower() if word.lower() in [w.lower() for w in PRESERVED_CASES]
                   else word.title()
                   for word in name.split())

def clean_price(price):
    return float(price.strip().replace('$', '').rstrip('$'))

def process_method_2(df):
    return pd.DataFrame({
        'clean_name': df['product_name'].apply(clean_name),
        'clean_price': df['price_string'].apply(clean_price)
    })

# Show results from Method 2
print("Cleaned Data (Method 2):")
print(process_method_2(df))
```

使用 apply() 方法后，我们可以观察到三个主要差异：

1.  **代码长度**：如果我们使用 apply() 方法，可以编写更少的处理代码。

1.  **可读性**：apply() 方法生成清晰、单一用途的函数，具有直接的转换，而其他方法则需要嵌套循环和多个临时列表。

1.  **可维护性**：apply() 版本使得通过简单地更新直接函数来修改清理规则变得更加容易。

* * *

## Pandas Pivot_Table()

Pandas pivot_table() 是另一个似乎不如 groupby() 等其他聚合函数受欢迎的函数。它通过跨多个维度对值进行分组来聚合和汇总数据，并创建一个类似电子表格的 pivot_table 作为 DataFrame。

我创建了一个模拟的销售数据集以供说明。数据集包括 `sales` 和 `units` 列，分别代表销售量和销售单位。它还包含 `product_category` 和 `region` 等列，用于细分。例如，如果我们想找出每个区域按类别划分的平均销售量和总销售单位，我们可以使用以下方法来实现我们的目标。

```py
import pandas as pd
import numpy as np

# Create sample sales data
np.random.seed(42)
data = {
    'date': pd.date_range('2023-01-01', '2023-12-31', freq='D').repeat(3),
    'product_category': np.random.choice(['Electronics', 'Clothing', 'Books', 'Home'], size=1095),
    'region': np.random.choice(['North', 'South', 'East', 'West'], size=1095),
    'sales': np.random.uniform(100, 1000, size=1095),
    'units': np.random.randint(1, 50, size=1095)
}

df = pd.DataFrame(data)
df['month'] = df['date'].dt.strftime('%Y-%m')

print("Original dataset:")
print(df)
print("n" + "="*80 + "n")

# Method 1: 
def analyze_method_1():
    # Calculate average sales and total units by category and region
    result = df.groupby(['product_category', 'region']).agg({
        'sales': 'mean',
        'units': 'sum'
    }).reset_index()

    # Reshape the data to get regions as columns for sales
    sales_by_region = df.groupby(['product_category', 'region'])['sales'].mean().unstack()

    # Reshape the data to get regions as columns for units
    units_by_region = df.groupby(['product_category', 'region'])['units'].sum().unstack()

    # Combine the results
    final_result = pd.DataFrame({
        'Avg_Sales_North': sales_by_region['North'],
        'Avg_Sales_South': sales_by_region['South'],
        'Avg_Sales_East': sales_by_region['East'],
        'Avg_Sales_West': sales_by_region['West'],
        'Total_Units_North': units_by_region['North'],
        'Total_Units_South': units_by_region['South'],
        'Total_Units_East': units_by_region['East'],
        'Total_Units_West': units_by_region['West']
    }).round(2)

    return final_result

print("Results by Method 1:")
print(analyze_method_1())
print("n" + "="*80 + "n")
```

上述所有聚合步骤都可以用 pivot_table() 函数替换。

```py
# Method 2: 
def analyze_method_2():
    # Create a single pivot table for both metrics
    result = pd.pivot_table(
        df,
        index='product_category',
        columns='region',
        values=['sales', 'units'],
        aggfunc={
            'sales': 'mean',
            'units': 'sum'
        }
    ).round(2)

    # Flatten column names for better readability
    result.columns = [f'{"Avg_Sales" if col[0]=="sales" else "Total_Units"}_{col[1]}' 
                     for col in result.columns]

    return result

print("Results by method 2:")
print(analyze_method_2())
```

![作者截图](img/834c71f350c5cb7db07809cbde752354.png)

作者截图

_**变量越多，我们使用 pivot_table()函数所能获得的好处就越多。**_ 因此，我们可以得出结论，Pandas 的 pivot_table()具有以下优势：

1.  **代码效率：** 与多个 groupby 操作相比，Pandas pivot_table()在生成相同结果的同时显著减少了代码长度。

1.  **灵活性：** Pandas pivot_table()可以轻松更改维度，并具有内置的缺失值处理。

1.  **性能：** Pandas pivot_table()可以针对大型数据集进行优化，并更节省内存。

1.  **特性：** Pandas pivot_table()具有自动子总计和边框、多值列、自定义聚合函数和内置数据重塑功能。

* * *

## 与各种数据格式的集成

Pandas 可以高效地读取和写入各种数据格式或外部数据。除了易于消费的数据格式，如 CSV 和 Excel，还有几个数据源通常集成到 Pandas 中。

1.  **HTML 表格**

```py
# Create sample HTML
html_data = '''
<table>
    <tr>
        <th>City</th>
        <th>Population</th>
        <th>Country</th>
    </tr>
    <tr>
        <td>New York</td>
        <td>8400000</td>
        <td>USA</td>
    </tr>
    <tr>
        <td>London</td>
        <td>8900000</td>
        <td>UK</td>
    </tr>
</table>
'''

with open('sample.html', 'w') as f:
    f.write(html_data)

# Read HTML
df_html = pd.read_html('sample.html')[0]
print(df_html)
```

![作者截图（HTML 输出）](img/65a97378d1c50cddaf06e6fe386d01cc.png)

作者截图（HTML 输出）

**2. Google BigQuery**

```py
from google.cloud import bigquery
df = pd.read_gbq('SELECT * FROM dataset.table')
```

**3. MongoDB**

```py
from pymongo import MongoClient
client = MongoClient('mongodb://localhost:27017/')
df = pd.DataFrame(list(client.db.collection.find()))
```

**4. Parquet**

```py
import pandas as pd
import numpy as np

# Create sample dataset
np.random.seed(42)
dates = pd.date_range(start='2023-01-01', end='2023-12-31', freq='D').repeat(3)
dates = dates[:1000]  
data = {
    'date': dates,
    'product': np.random.choice(['Laptop', 'Phone', 'Tablet', 'Monitor', 'Keyboard'], size=1000),
    'category': 'Electronics',  # All products are electronics
    'sales': np.random.randint(300, 2000, size=1000)
}

df = pd.DataFrame(data)

# Write to Parquet
df.to_parquet('sales_large.parquet')

# Read from Parquet
df_parquet = pd.read_parquet('sales_large.parquet')
print("Parquet data sample (first 5 rows):")
print(df_parquet.head())

# Read with specific columns and show summary
df_parquet_summary = pd.read_parquet('sales_large.parquet', columns=['product', 'sales'])
print("nSales summary by product:")
print(df_parquet_summary.groupby('product')['sales'].agg(['count', 'mean', 'sum']))
```

![作者截图](img/ae435259f092da3b4c895644c1a19fab.png)

作者截图

**5. SQL**

```py
# Create SQLite database
engine = create_engine('sqlite:///sales_large.db')
df.to_sql('sales', engine, if_exists='replace', index=False)

# Query showing monthly sales by product
query = """
SELECT 
    strftime('%Y-%m', date) as month,
    product,
    COUNT(*) as num_sales,
    AVG(sales) as avg_sale,
    SUM(sales) as total_sales
FROM sales
GROUP BY month, product
ORDER BY month, total_sales DESC
LIMIT 10
"""

df_sql_query = pd.read_sql_query(query, engine)
print("Monthly sales summary (top 10 results):")
print(df_sql_query)
```

![作者截图](img/786278c55eae5049693700bbdb2d0b51.png)

作者截图

1.  Apache Spark

```py
from pyspark.sql import SparkSession

# Initialize Spark
spark = SparkSession.builder 
    .appName("PandasSparkIntegration") 
    .master("local[*]") 
    .getOrCreate()

# Convert Pandas DataFrame to Spark DataFrame
spark_df = spark.createDataFrame(df)
print("Converted to Spark DataFrame:")
spark_df.show(5)

# Do some simple analysis in Spark
spark_df.groupBy("product").sum("sales").show()

# Convert back to Pandas DataFrame
new_pandas_df = spark_df.toPandas()
print("nConverted back to Pandas DataFrame:")
print(new_pandas_df.head())

# Clean up
spark.stop()
```

![作者截图](img/3018ce9fae9687b912852e6119735f5d.png)

作者截图

* * *

## 结论

Pandas 在处理大数据、处理来自不同格式来源的数据以及基于统计分析得出结论方面表现出色。今天介绍的 Pandas 的三个重要特性让用户通过提高代码效率、可读性和可靠性以及使更多数据源可访问脱颖而出。

如果您觉得这篇文章有帮助，请考虑给它一些点赞！感谢阅读！
