+++
author = "Daniel"
title = "S3tables: Yet another SQL data store"
date = 2026-12-13T13:22:00+00:00
lastmod = 2026-12-13T13:22:00+00:00
draft = false
image = "images/2026/12/aws-s3tables.jpg"
summary = "Yet another storage for your data? Yes, but it is more than that: you get a managed serverless storage for your data, queryable with SQL using Athena. The hassle of optimizing, maintaining, rotating is taken care of for you."
categories = [
  "Serverless",
  "Database"
]
tags = [
  "AWS",
  "SQL",
  "S3",
  "Data Firehose",
  "Iceberg"
]

+++

When AWS announced [S3 Tables](https://aws.amazon.com/s3/features/tables/), my first thought was "_Why again another type of storage for your data?_".

There are already so many options to store your data, the obvious ones being [Aurora](https://aws.amazon.com/rds/aurora/) and [Aurora Serverless](https://aws.amazon.com/rds/aurora/serverless/). But these solutions demand that you build and manage a server stack. Even with the serverless options, you need to have a certain level of DBA knowledge and knowledge about your what volumes of data you want to store to configure your server correctly and plan for the future in terms of ACU and storage.

Using one of the RDS options also requires you to use [RDS-Proxy](https://aws.amazon.com/rds/proxy/) and if you need to access the database from a serverless offering like [Lambda](https://aws.amazon.com/lambda/), you also need to handle the connectivity pool to the database.

## Write Data stores for the Asynchronous Serverless world
Writing asynchronously to a data store from Lambda functions isn't something new. You can use [Data-API](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/data-api.html) if your database has it enabled: execute your http call and don't wait for a response.

but what if you don't want or need to manage an RDS server offering? You have the possibility to store your data to S3. You can store each item as a single JSON file and with the help of [Glue](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html), define a schema and you now have the ability to query your data.

But having a single file for each entry isn't very efficient. Not only do you need a `putItem` for each single file, you also need to a `listItems` and a `getItem` on every single file. This becomes very slow and expensive for a large amount of data.

### Combine multiple writes into a single file
The solution is to batch multiple requests into a single write. Reducing the amount of `putItem` and the amount of `getItem`. This is where [Data Firehose](https://aws.amazon.com/firehose/) enters the room.

Instead of writing directly to S3, your application writes to Data Firehose which acts as a buffer and delivers all your "rows" combined into a single file into S3. The drawback being that your data won't be available synchronously.

Now your data is spread across less files, but reading them still requires for the client to read the whole content of the files, this has a cost due to data transfer out of S3.

### Optimize Storage by Partitions
The first optimization is to partition your data. This needs the knowledge of how the data will be retrieved. Often this is based on time (year, month, day). But it doesn't have to, it could be by `application`, `customer` or `product`.

This is handled in S3, by storing each partition in their own prefix and Glue having the knowledge of this.

Files are stored in S3: `s3://my-bucket/my-prefix/year=YYYY/month=MM/day=DD/someFilename.jsonl`
```json
{
  "DatabaseName": "my_database",
  "TableInput": {
    "Name": "my_table",
    "Description": "Sample table partitioned by year, month, day",
    "StorageDescriptor": {
      "Columns": [
        { "Name": "id",         "Type": "string" },
        { "Name": "event_name", "Type": "string" },
        { "Name": "user_id",    "Type": "bigint" },
        { "Name": "value",      "Type": "double" },
        { "Name": "created_at", "Type": "timestamp" }
      ],
      "Location": "s3://my-bucket/my-prefix/",
      "InputFormat":  "org.apache.hadoop.mapred.TextInputFormat",
      "OutputFormat": "org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat",
      "SerdeInfo": {
        "SerializationLibrary": "org.apache.hive.hcatalog.data.JsonSerDe",
        "Parameters": {
          "serialization.format": "1"
        }
      },
      "Compressed": false
    },
    "PartitionKeys": [
      { "Name": "year",  "Type": "string" },
      { "Name": "month", "Type": "string" },
      { "Name": "day",   "Type": "string" }
    ],
    "TableType": "EXTERNAL_TABLE",
    "Parameters": {
      "classification":        "json",
      "EXTERNAL":              "TRUE",
      "projection.enabled":    "false"
    }
  }
}
```

All possible partitions need to be loaded for the query engine to be able to use them.

The query needs to be written with the partition in mind:

```sql
SELECT
    id,
    event_name,
    user_id,
    value,
    created_at
FROM my_database.my_table
WHERE year  = '2026'
  AND month = '12'
  AND day   = '13';
```

In this case, the query engine will only need to scan files in `s3://my-bucket/my-prefix/year=2026/month=12/day=13/`, reducing the amount of `listItems` and `getItem` needed.

## Optimize with columnar storage
Columnar databases have the benefit of returning only the columns needed, therefore reducing the amount of data returned.

A format like `Parquet` is optimized for this kind of queries.

## Update stored data, update schemas
Tables stored in a Parquet format can only have rows appended, and schema changes apply to all existing rows. [Apache Iceberg](https://iceberg.apache.org/) solves this: it is an open table format that sits on top of Parquet (or ORC/Avro) and adds a metadata layer that tracks snapshots of the table over time. This gives you ACID transactions, time travel (query the table as it was at any point in the past), and safe schema evolution — adding, renaming, or reordering columns without rewriting existing data files.

## S3Tables: A managed Apache Iceberg store
While you can manage an Iceberg schema directly with Glue and an S3 storage, you would still need to manage your tables and define rules if you want schema manipulation and data rotation.

S3Tables is a managed Apache Iceberg. Like any other managed service from AWS, the heavy lifting is taken care of and allows you to focus on what matters: your data.

AWS will manage the schema, the life cycle, backup and snapshots. All tables are available under a new S3 sub-class named "Table buckets", which are a new type of buckets separate from the standard "General Purpose Buckets". meaning, you won't see them in your bucket list (`aws s3 list-buckets`), but only via `aws s3tables list-table-buckets`.

Each table bucket can hold several tables organized in namespaces. Think of a bucket as a database instance and a namespace as a database.

## Setting up your first table
### Enable at the Account level
To allow querying a table from other AWS services (Athena, Redshift, EMR, ...), you need to enable your account's S3Tables with "AWS analytics services".

```bash
aws glue create-catalog \
  --name AwsDataCatalog \
  --catalog-input '{
    "FederatedCatalog": {
      "Identifier": "arn:aws:glue:us-east-1::catalog",
      "ConnectionName": "aws:s3tables"
    }
  }'
```

### Sample CDK
```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as s3tables from 'aws-cdk-lib/aws-s3tables';

export class S3TablesStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // Table Bucket
    const tableBucket = new s3tables.CfnTableBucket(this, 'MyTableBucket', {
      tableBucketName: 'my-table-bucket',
      unreferencedFileRemoval: {
        status: 'Enabled',
        noncurrentDays: 30,
        unreferencedDays: 3,
      },
    });

    // Namespace
    const namespace = new s3tables.CfnNamespace(this, 'RawNamespace', {
      tableBucketArn: tableBucket.attrTableBucketArn,
      namespace: 'raw',
    });

    // Table
    const table = new s3tables.CfnTable(this, 'EventsTable', {
      tableBucketArn: tableBucket.attrTableBucketArn,
      namespace: 'raw',
      name: 'events',
      format: 'ICEBERG',
      metadata: {
        iceberg: {
          schema: {
            fields: [
              { name: 'id',         type: 'string',    required: true  },
              { name: 'event_name', type: 'string',    required: true  },
              { name: 'user_id',    type: 'long',      required: false },
              { name: 'value',      type: 'double',    required: false },
              { name: 'created_at', type: 'timestamp', required: false },
            ],
          },
          partitionSpec: {
            fields: [
              { name: 'year',  transformType: 'year',  sourceField: 'created_at' },
              { name: 'month', transformType: 'month', sourceField: 'created_at' },
              { name: 'day',   transformType: 'day',   sourceField: 'created_at' },
            ],
          },
        },
      },
    });

    // Ensure namespace exists before the table is created
    table.addDependency(namespace);

    // Outputs
    new cdk.CfnOutput(this, 'TableBucketArn', {
      value: tableBucket.attrTableBucketArn,
    });
    new cdk.CfnOutput(this, 'TableArn', {
      value: table.attrTableArn,
    });
  }
}
```

The table is then accessible from Athena using the predefined catalogue `s3tablescatalog/<bucket-name>` in which all S3Tables are defined into.

```SQL
SELECT * FROM "s3tablescatalog/my-table-bucket".raw.events;
```

### Access to resources
By defaults, access is granted by IAM policies only. Meaning, if your role has access to the S3Tables and the Glue schema, you can read and write to the tables.

Since this is an offering integrated into the AWS Analytics Services, you can opt-in to manage the accesses via [LakeFormation](https://aws.amazon.com/lake-formation/), giving your organization the granularity access rights needed to manage access on row and column level.

### Write to S3Tables
Writing to an S3Tables table can be done through SQL via Athena. Be it from the Athena Console or by using the `StartQueryExecution` available through CLI or SDK.

Another option, is to integrate your table with Firehose, which allows you not only to store data directly via PUT requests but also from MSK or Kinesis Data Streams.

by configuring the destination as "Apache Iceberg Tables", Firehose will directly write to your S3Tables and your data is stored in a managed Apache Iceberg store.

A single Firehose can route payloads to different tables based on keys in the payload. It can either append or update data. You can also configure Firehose to transform the data before ingesting into the Table by using a "Transform Lambda function".

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as s3tables from 'aws-cdk-lib/aws-s3tables';
import * as firehose from 'aws-cdk-lib/aws-kinesisfirehose';
import * as iam from 'aws-cdk-lib/aws-iam';

export class FirehoseS3TablesStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // ─── Table Bucket ────────────────────────────────────────────────────────

    const tableBucket = new s3tables.CfnTableBucket(this, 'TableBucket', {
      tableBucketName: 'my-table-bucket',
      unreferencedFileRemoval: {
        status: 'Enabled',
        noncurrentDays: 30,
        unreferencedDays: 3,
      },
    });

    // ─── Namespace ───────────────────────────────────────────────────────────

    const namespace = new s3tables.CfnNamespace(this, 'RawNamespace', {
      tableBucketArn: tableBucket.attrTableBucketArn,
      namespace: 'raw',
    });

    // ─── Tables ──────────────────────────────────────────────────────────────

    const tableNames = ['events', 'clickstream', 'errors'];

    const tables = tableNames.map((name) => {
      const table = new s3tables.CfnTable(this, `Table-${name}`, {
        tableBucketArn: tableBucket.attrTableBucketArn,
        namespace: 'raw',
        name,
        format: 'ICEBERG',
        metadata: {
          iceberg: {
            schema: {
              fields: [
                { name: 'id',         type: 'string',    required: true  },
                { name: 'payload',    type: 'string',    required: false },
                { name: 'created_at', type: 'timestamp', required: false },
              ],
            },
            partitionSpec: {
              fields: [
                { name: 'year',  transformType: 'year',  sourceField: 'created_at' },
                { name: 'month', transformType: 'month', sourceField: 'created_at' },
                { name: 'day',   transformType: 'day',   sourceField: 'created_at' },
              ],
            },
          },
        },
      });
      table.addDependency(namespace);
      return { name, table };
    });

    // ─── Firehose IAM Role ───────────────────────────────────────────────────

    const firehoseRole = new iam.Role(this, 'FirehoseRole', {
      assumedBy: new iam.ServicePrincipal('firehose.amazonaws.com'),
      inlinePolicies: {
        S3TablesAccess: new iam.PolicyDocument({
          statements: [
            new iam.PolicyStatement({
              actions: [
                's3tables:PutTableData',
                's3tables:GetTableData',
                's3tables:GetTable',
                's3tables:ListTables',
                's3tables:ListNamespaces',
                's3tables:UpdateTableMetadataLocation',
                's3tables:GetTableMetadataLocation',
              ],
              resources: [`${tableBucket.attrTableBucketArn}/*`],
            }),
            new iam.PolicyStatement({
              actions: [
                'glue:GetTable',
                'glue:GetDatabase',
                'glue:UpdateTable',
              ],
              resources: ['*'],
            }),
          ],
        }),
      },
    });

    // ─── Firehose Delivery Streams ───────────────────────────────────────────

    tables.forEach(({ name, table }) => {
      const stream = new firehose.CfnDeliveryStream(this, `Firehose-${name}`, {
        deliveryStreamName: `firehose-${name}`,
        deliveryStreamType: 'DirectPut',
        icebergDestinationConfiguration: {
          roleArn: firehoseRole.roleArn,
          catalogConfiguration: {
            catalogArn: `arn:aws:glue:${this.region}:${this.account}:catalog`,
          },
          destinationTableConfigurationList: [
            {
              destinationTableName: name,
              destinationDatabaseName: 'raw',
              s3Prefix: `year=!{partitionKeyFromQuery:year}/month=!{partitionKeyFromQuery:month}/day=!{partitionKeyFromQuery:day}/`,
              uniqueKeys: ['id'],
            },
          ],
          bufferingHints: {
            intervalInSeconds: 120,  // wait 120s before writing
            sizeInMBs: 128,
          },
          cloudWatchLoggingOptions: {
            enabled: true,
            logGroupName: `/aws/firehose/${name}`,
            logStreamName: 'delivery',
          },
          s3BackupMode: 'FailedDataOnly',
          s3Configuration: {
            roleArn: firehoseRole.roleArn,
            bucketArn: `arn:aws:s3:::my-firehose-backup-bucket`,
            prefix: `backup/${name}/`,
            bufferingHints: {
              intervalInSeconds: 120,
              sizeInMBs: 128,
            },
          },
        },
      });

      stream.addDependency(table);

      new cdk.CfnOutput(this, `FirehoseArn-${name}`, {
        value: stream.attrArn,
        exportName: `FirehoseArn-${name}`,
      });
    });

    // ─── Outputs ─────────────────────────────────────────────────────────────

    new cdk.CfnOutput(this, 'TableBucketArn', {
      value: tableBucket.attrTableBucketArn,
    });
  }
}
```

## Write to S3Tables from a Lambda function
Using Firehose and S3Tables, you can store your data directly from a Lambda function with minimal blocking calls by issuing a `putRecord` or `putRecordBatch` to Firehose which is under 100ms using the SDK and a hot connection.

{{<amp-figure
src="images/2026/12/lambda-firehose-s3tables.png"
caption="Lambda -> Firehose -> S3Tables"
>}}


### Improve the solution with extensions
If the few milliseconds needed to issue the `putRecord` is an issue, you can make use of [Lambda Extensions](https://aws.amazon.com/blogs/compute/introducing-aws-lambda-extensions-in-preview/) to execute the requests asynchronously outside the Lambda runtime execution.

### Accessing S3Tables
Being part of the AWS Analytics Services, S3Tables can be accessed from various other services:

* Athena
* EMR (Spark, Hive, Trino)
* [Redshift Spectrum](https://docs.aws.amazon.com/redshift/latest/dg/querying-s3Tables.html)
* [Aurora Postgres (in Preview)](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/s3tables-integration.html)

This allows any end-user tool to take advantage of the data stored in S3Tables, be it for analytics, AI, Performance tests, Traceability, etc..., the possibilities are almost infinite.

## Why S3Tables matters

Managing a relational database on AWS has real overhead: you provision capacity, monitor ACUs, plan storage growth, write migration scripts for schema changes, and set up backup policies. S3Tables removes all of that. You pay per query and per GB stored — there is no instance running when nothing is happening.

Beyond cost, the Iceberg foundation gives you capabilities that a traditional RDS instance does not: time travel queries, safe schema evolution without table rewrites, and automatic compaction of small files. Access control fits into the same Lake Formation model you already use for the rest of your data lake, so permissions are managed in one place rather than scattered across database users and IAM policies.

