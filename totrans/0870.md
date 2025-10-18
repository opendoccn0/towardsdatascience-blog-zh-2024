# Pandas for Data Engineers

> 原文：[`towardsdatascience.com/pandas-for-data-engineers-a191965ac538`](https://towardsdatascience.com/pandas-for-data-engineers-a191965ac538)

在这个故事中，我想谈谈我喜欢 Pandas 的地方，以及我在编写的 ETL 应用程序中经常使用它来处理数据。我们将涉及探索性数据分析、数据清洗和数据框转换。我将展示一些我最喜欢的技术，以优化内存使用并有效地使用这个库处理大量数据。在 Pandas 中处理相对较小的数据集很少是问题。它轻松处理数据框中的数据，并提供了一套非常方便的命令来处理它。当涉及到对非常大的数据框（1Gb 及以上）进行数据转换时，我通常会使用 Spark 和分布式计算集群。它可以处理千兆和太字节的数据，但运行所有这些硬件可能也会花费很多钱。这就是为什么当我们必须处理中等大小的数据集且内存资源有限的环境中，Pandas 可能是一个更好的选择。

* * *

### Pandas 和 Python 生成器

在我之前的一个故事中，我写过了如何使用 Python 生成器高效处理数据 [1]。

> [**Python for Data Engineers**](https://towardsdatascience.com/python-for-data-engineers-f3d5db59b6dd)

这是一个简单的技巧来优化内存使用。想象一下，我们有一个巨大的数据集存储在外部存储中。它可能是一个数据库，或者只是一个简单的大型 CSV 文件。想象一下，我们需要处理这个 2–3 TB 的文件，并对文件中的每一行数据应用一些转换。让我们假设有一个服务将执行这个任务，并且它只有 32 Gb 的内存。这将限制我们的数据加载，我们无法将整个文件加载到内存中，然后逐行分割，应用简单的 Python `split('n')` 操作符。解决方案是逐行处理它，并在每次处理后将它 `yield` 出来，为下一行释放内存。这可以帮助我们创建一个持续流式传输的 ETL 数据到我们数据管道的最终目的地。它可以是一切——一个云存储桶、另一个数据库、一个数据仓库解决方案（DWH）、一个流式主题或另一个应用程序。我在这里写过了关于数据管道设计的内容：

> [**数据管道设计模式**](https://towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3)
> 
> 那么我们如何在 Python 中做到这一点呢？

考虑下面的代码片段。它将使用 `yield` 分块处理数据。

```py
 def etl(cursor):

     cursor.execute(query)

     for row in cursor.fetchall():
         # some ETL
         yield row 
```

现在我们想要创建一个数据框，其中数据作为流式行（记录）进行处理。在这种情况下，我们不需要将整个数据集一次性加载到内存中。这段 Pandas 代码将做到这一点：

```py
def df_generator(cursor):
    print('Creating pandas DF using generator...')

    column_names = ['id', 
                'merchant', 
                'status', 
                'transaction_date', 
                'amount_usd']

    df = pd.DataFrame(data = etl(cursor), columns=column_names)

    print('DF successfully created!n')

    return df 
```

以类似的方式，我们可以分块处理数据以生成数据框（如下）。我们仍然在我们的数据库上使用 `cursor.execute(query)` 来提取我们需要的所有记录，但我们不希望一次性将它们加载到内存中。我们将分块处理它们，然后我们将使用 `pd.concat` 将我们的新块添加到最终的数据框中。

```py
 def df_create_from_batch(cursor, batch_size):
     print('Creating pandas DF using generator...')
     colnames = ['id', 
                'merchant', 
                'status', 
                'transaction_date', 
                'amount_usd']

     df = pd.DataFrame(columns=colnames)
     # execute a database query to extract data
     cursor.execute(query)
     while True:
         rows = cursor.fetchmany(batch_size)
         if not rows:
             break
         # some ETL on a chunk of data of batch_size
         batch_df = pd.DataFrame(data = rows, columns=colnames)        
         df = pd.concat([df, batch_df], ignore_index=True)
     print('DF successfully created!n')
     return df
```

> Python 生成器非常强大！

我们甚至可以从我们创建的数据框中产生每个块并对其进行处理，例如，将转换后的数据上传到云存储。在这种情况下，我们不需要将整个数据集加载到内存中。考虑下面的示例。它将从我们的数据库中以块的形式提取数据，然后加载到 Pandas 中。然后我们将在那里应用一些 ETL，并将每个块上传到 AWS S3。现在我们的 `df_create_from_batch` 是一个生成器，产生每个块，我们可以简单地将这个生成器传递给我们的新函数 `upload_chunks(chunk_gen,...)` 来上传数据到云存储：

```py
import boto3
import json
from datetime import datetime
import pytz
s3 = boto3.client('s3')

def upload_chunks(chunk_gen, s3_bucket, s3_file_prefix):
    '''
    Perform Multi-part upload to AWS S3 datalake:
    '''
    try:
        cnt = 0
        logs = []
        for chunk in chunk_gen:
            part = bytes(json.dumps(chunk), encoding='utf8')
            key = s3_file_prefix + file_key()
            s3.put_object(Body=part, Bucket=s3_bucket, Key=key)
            logs.append(f'aws s3 cp s3://{s3_bucket}/{key} ./ ')
            cnt += 1

        print(f'upload_chunks: Uploaded {cnt} chunks.')
        print('n'.join(str(i) for i in logs))
    except Exception as e:
        print(e)

def file_key():
    '''
    Get a file suffix, i.e. /data_pipe_1/2023/12/11/09/5234023930
    '''
    suffix = datetime.utcnow().replace(tzinfo=pytz.utc).strftime('%Y/%m/%d/%H/%M%S%f')
    return f'{suffix}'

def df_create_from_batch(cursor, batch_size):
     print('Creating pandas DF using generator...')
     colnames = ['id', 
                'merchant', 
                'status', 
                'transaction_date', 
                'amount_usd']

     df = pd.DataFrame(columns=colnames)
     # execute a database query to extract data
     cursor.execute(query)
     while True:
         rows = cursor.fetchmany(batch_size)
         if not rows:
             break
         # some ETL on a chunk of data of batch_size
         batch_df = pd.DataFrame(data = rows, columns=colnames)        
         yield batch_df
     print('DF successfully created!n')
     return df

s3_upload_scope = df_create_from_batch(cursor, 10000)
upload_chunks(s3_upload_scope, config.get('s3_bucket'), pipe['name'])
```

`cursor.fetchmany(batch_size)` 和 `cursor.fetchall()` 是所有现代数据库和数据仓库解决方案的典型连接模式，包括 Snowflake、Postgres 和 MySQL。考虑下面的 MySQL 示例。它也会用到它：

```py
import pymysql
conn = pymysql.connect(host=rds_host, 
                        user=user_name, 
                        passwd=password, 
                        db=db, 
                        connect_timeout=5,
                        charset='utf8mb4',
                        cursorclass=pymysql.cursors.DictCursor
                        )
logging.info("SUCCESS: Connection to RDS MySQL instance succeeded")

def get_sb_data(sql, param):
    '''
    Creates an extract generator and yield row by row from MySQL db
    '''
    try:

        with conn.cursor() as cur:
            query = sql.format(param)
            cur.execute(query)
            logging.debug('---')
            logging.debug(f'query: {query}')
            for row in cur.fetchall():
            # some ETL
                logging.debug(f'row: {row}')
                yield row 

    except pymysql.MySQLError as e:
        logging.error("ERROR: Unexpected MySQL error: Could not connect to MySQL instance.")
        logging.error(e)
        sys.exit()
```

现代数据仓库解决方案几乎相同。例如，在 Snowflake 中我们也可以这样做，然后将其加载到数据框中。

```py
import snowflake.connector

...
with conn.cursor() as cur:
  cur.execute(query)
  for row in cur.fetchall():
    # some ETL
      logging.debug(f'row: {row}')
      yield row 
```

我在我的一个故事中曾经写过它[3]：

> [**初学者的高级 ETL 技术**](https://towardsdatascience.com/advanced-etl-techniques-for-beginners-03c404f0f0ac)

Python 生成器对于这种场景非常有用，但我们还能做更多。

> 我们可以链式调用生成器！

让我们想象一下，`cursor.fetchmany()` 不存在或者由于某种原因无法工作，但我们仍然需要以给定大小的块处理数据。我们可以创建我们定制的块生成器，然后将其传递给第二个生成器，以块为单位应用一些 ETL 逻辑。考虑下面的 Python 段码，它链式调用了两个生成器。这种特定的技术在我们需要使用预定义的 id 集合在 SQL 查询 WHERE 子句中分块提取数据时非常有用，即使用字符串化的 ids 参数运行 `get_sb_data(sql, ids_str)`。

```py
def chunk_gen(itemList, chunks):
    '''Read data in chunks and yield each chunk'''
    for i in range(0, len(itemList), chunks):
        yield itemList[i:i + chunks]

def sb_batch_extract(idList_gen):
    '''Reads data generator, i.e. list of ids, and works with each batch
    to extract data from database
    '''
    try:
        step = 1
        while True:
            ids = next(idList_gen)
            logging.debug(f'> Step {step} processing ids:  {ids})')
            ids_str = ','.join(str(i) for i in ids)
            out = get_sb_data(sql, ids_str)
            logging.debug(f'> Step {step} ids used to produce : {out}')
            step += 1
            yield out
    except Exception as e:
        print(e)
    except StopIteration:
        pass
    finally:
        del idList_gen

#  Step 1: Generate user id list as generator object.
idList_gen = chunk_gen([col[0] for col in get_ids()], 250)
# Step 2: Extract in chunks from database:
extract = sb_batch_extract(idList_gen)

actual = [i for i in batch_extract_demo(idList_gen)]
```

### 现代数据仓库和 Pandas

Pandas 由于其强大的数据转换功能集而变得极其流行，包括数据概览、数据清洗、数据框操作和广泛的数据连接选项。合理地预期它将集成到许多数据仓库解决方案的 SDK 中。事实上，它得到了许多市场领导者的支持。例如，我们可以使用 Pandas 和 Google Cloud BigQuery 库将数据框加载到 DWH 表中。我们可以使用 Docker 使用 `google-cloud-bigquery` 和 `Pandas` 库的最新版本创建我们的 Cloud Function 或 AWS Lambda 微服务。考虑下面的示例。它将提供一个使用 Pandas 将数据加载到 BigQuery 表中的函数：

```py
def _load_table_from_dataframe(table_schema, table_name, dataset_id):
    '''This function loads data using Pandas.
    Source data file format must be outer array JSON:
    [
    {"id":"1"},
    {"id":"2"}
    ]
    '''
    # Use CS.get_bucket to load data from Google Cloud Storage:
    # blob = CS.get_bucket(bucket_name).blob(file_name)
    # body = json.loads(blob.download_as_string())
    # For now we supply data in blob:
    blob = """
            [
    {"id":"1","first_name":"John","last_name":"Doe","dob":"1968-01-22","addresses":[{"status":"current","address":"123 First Avenue","city":"Seattle","state":"WA","zip":"11111","numberOfYears":"1"},{"status":"previous","address":"456 Main Street","city":"Portland","state":"OR","zip":"22222","numberOfYears":"5"}]},
    {"id":"2","first_name":"John","last_name":"Doe","dob":"1968-01-22","addresses":[{"status":"current","address":"123 First Avenue","city":"Seattle","state":"WA","zip":"11111","numberOfYears":"1"},{"status":"previous","address":"456 Main Street","city":"Portland","state":"OR","zip":"22222","numberOfYears":"5"}]}
    ]
    """
    body = json.loads(blob)
    print(pandas.__version__)

    table_id = client.dataset(dataset_id).table(table_name)
    job_config = bigquery.LoadJobConfig()
    schema = create_schema_from_yaml(table_schema) 
    job_config.schema = schema

    df = pandas.DataFrame(
    body,
    # In the loaded table, the column order reflects the order of the
    # columns in the DataFrame.
    columns=["id", "first_name","last_name","dob","addresses"],

    )
    df['addresses'] = df.addresses.astype(str)
    df = df[['id','first_name','last_name','dob','addresses']]

    print(df)

    load_job = client.load_table_from_dataframe(
        df,
        table_id,
        job_config=job_config,
    )

    load_job.result()
    print("Job finished.")
```

Snowflake DWH 在其 Python 连接器中具有类似的功能，我们可以像这样从数据框加载数据：

```py
import snowflake.connector
...
conn = snowflake.connector.connect(
      user='USER',
      # password='****',
      private_key=pkb,
      account='account_test',
      session_parameters={
          'QUERY_TAG': 'Testing',
      },
      warehouse="TEST_WH",
      database="DB",
      schema="SCHEMA"
    )

    with conn.cursor() as cur:

      out_df = pd.DataFrame(['{"1": "1", "name": "2", "fields": [{"1": "1", "2": "1"}]}'], columns=["SRC"])
      print('creating df...')
      print(out_df.head)
      table = '''TEST_SRC'''
      print(f'Writing df into {table}')
      success, nchunks, nrows, _ = write_pandas(conn, out_df, table)
      print(f'Succesfully laoded {success} :: N rows = {nrows} :: _ {_}')
      print('Getting new count')
      sql = '''select * from DB.SCHEMA.TEST_SRC'''
      cur.execute(sql)
      print('New count is :')
      for df in cur.fetch_pandas_batches():
        # my_dataframe_processing_function(df)
        print(df.shape[0])
```

Snowflake 数据仓库提供了一个改进和扩展的库，称为 Snowpark，用于使用 Pandas 处理和加载数据。当我们使用 Pandas 将数据加载到我们的数据仓库解决方案中时，我们可以以与任何 Python 应用程序相同的方式对逻辑应用单元测试。考虑以下示例。它将使用`create_dataframe`方法：

```py
import snowflake.snowpark as snowpark
from snowflake.snowpark.session import Session

...

    connection_parameters = {
      "user":'USER',
      # password='****',
      "private_key":pkb,
      "account":'account_test',
      "session_parameters": {
          'QUERY_TAG': 'Testing',
      },
      "warehouse":"TEST_WH",
      "database":"DB",
      "schema":"SCHEMA"
    }
    new_session = Session.builder.configs(connection_parameters).create()
    df1 = new_session.create_dataframe([1, 2, 3, 4]).to_df("a")
    df1.show()
    new_session.close() 
```

我们可以这样将整个表加载到一个数据框中：

```py
df1=new_session.table("DB.SCHEMA.TABLE")
```

或者，我们可以将其保存为表，或者使用数据框应用到另一个表上：

```py
df1_schema=new_session.table(DB.SCHEMA.TABLE).schema
# StructType([StructField('SRC', VariantType(), nullable=True)])
df1 = new_session.create_dataframe(['{"1": "1", "name": "2",
     "fields": [{"1": "1", "2": "1"}]}'], schema=df1_schema)
df1.write.mode("overwrite").save_as_table("DB.SCHEMA.TABLE")
df1.write.mode("append").save_as_table("DB.SCHEMA.TABLE")
```

在我们运行这个命令后，我们可以看到它基本上会被翻译成这样：

```py
INSERT  INTO DB.SCHEMA.TABLE
SELECT "SRC" 
FROM ( 
  SELECT $1 AS "SRC" 
  FROM  VALUES 
('{"1": "1", "name": "2", "fields": [{"1": "1", "2": "1"}]}' :: STRING))
```

我们还可以在 Snowflake 中使用 Pandas 创建视图、展平数据、过滤、转换和链式操作，这使得它成为一种极其强大的 ETL 技术。当我们使用 Snowpark 创建视图和表时，可以轻松地应用单元测试：

```py
df.create_or_replace_view(f"{database}.{schema}.{view_name}")
```

### 结论

Pandas 库是一个用于数据操作、探索性分析和数据加载的强大工具。由于其强大的数据转换功能集，包括数据概览、数据清洗、数据框操作和广泛的连接选项，它变得极其流行。尽管有很多文章解释了 Pandas 的基础知识，但其中并不多真正讲述如何高效地使用它来加载数据。这些文章解释了如何使用 Pandas 加载数据集，但不会深入细节或进一步的探索性数据分析。考虑以下示例。这是我在互联网上一次又一次看到的内容：

```py
batchsize = 10 ** 5
with pd.read_csv(filename, chunksize=batchsize) as reader:
    for batch in reader:
        etl(batch)
```

使用 Pandas，我们可以在 ETL 方面做更多的事情。现代数据仓库解决方案[5]在其库和 SDK 中内置并完全启用了它，使其成为数据转换和加载的强大工具。我认为能够以数据框块的形式处理数据，结合现代数据仓库的能力，使数据摄取功能更强大，单元测试更容易。我希望您觉得这篇文章有用。请告诉我您对 Pandas 及其在现代 ETL 流程设计中的作用有何看法。

> [**现代数据仓库**](https://towardsdatascience.com/modern-data-warehousing-2b1b0486ce4a)

### 推荐阅读

[1] [`towardsdatascience.com/python-for-data-engineers-f3d5db59b6dd`](https://towardsdatascience.com/python-for-data-engineers-f3d5db59b6dd)

[2] [`towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3`](https://towardsdatascience.com/data-pipeline-design-patterns-100afa4b93e3)

[3] [`towardsdatascience.com/advanced-etl-techniques-for-beginners-03c404f0f0ac`](https://towardsdatascience.com/advanced-etl-techniques-for-beginners-03c404f0f0ac)

[4] [`docs.snowflake.com/en/developer-guide/snowpark/python/working-with-dataframes`](https://docs.snowflake.com/en/developer-guide/snowpark/python/working-with-dataframes)

[5] [`towardsdatascience.com/modern-data-warehousing-2b1b0486ce4a`](https://towardsdatascience.com/modern-data-warehousing-2b1b0486ce4a)

[6] [`pandas.pydata.org/`](https://pandas.pydata.org/)

[7] [`www.dataquest.io/blog/pandas-big-data/`](https://www.dataquest.io/blog/pandas-big-data/)
