# Azure Cosmos DB data access and request units

This Python project demonstrates writing partitioned product documents, running a parameterized SQL query, and observing the request-unit (RU) charge for Azure Cosmos DB for NoSQL operations.

## Data model

The examples use database `ai-demo`, container `products`, and `/category` as the logical partition key. Product documents contain `id`, `name`, `category`, `price`, and `in_stock`.

## Prerequisites

- Python 3.10 or later
- An Azure Cosmos DB for NoSQL account
- Database `ai-demo`
- Container `products` with partition key `/category`

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export COSMOS_CONNECTION_STRING="<connection-string>"
```

## Run

Seed 500 randomly generated products:

```bash
python write.py
```

Query products with a price below the parameterized maximum:

```bash
python cosmos_demo.py
```

Both scripts print request-charge information. Because `cosmos_demo.py` enables cross-partition querying, its RU cost depends on data volume and partition distribution.

## Important behavior

Every run of `write.py` creates 500 new items with unique IDs and consumes provisioned/serverless request units. Reduce the loop count while experimenting if you want fewer writes. The script does not delete previous data.

## Security and production guidance

Keep the connection string out of source control. For Azure-hosted applications, prefer managed identity and Cosmos DB data-plane roles. Use parameterized queries, choose partition keys from real access patterns, and handle throttling (`429`) with the SDK's retry behavior and suitable capacity.

## Cleanup

Delete only the generated items, or remove the `products` container/database if it exists solely for this demo. Container and database deletion is irreversible.
