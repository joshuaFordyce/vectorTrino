

📖 README.md (Trino-Centric Version)
🚀 Vectrino: The Trino-Native Vectorization Engine
Vectrino is a command-line tool that transforms data directly from any source connected to your Trino or Starburst Enterprise cluster into a high-performance vector index in Milvus. It's the simplest way to add a semantic search layer to your data lakehouse without building complex data pipelines.

Why Vectrino on Trino?

Federated ELT: Use a single SQL query to access, transform, and load data from any of the 50+ data sources supported by Trino.

Leverage Existing Architecture: No need to set up new data connectors. Vectrino works with the data ecosystem you already have in place.

Massively Scalable: By offloading data extraction to Trino's distributed query engine, Vectrino can handle datasets of any size with ease.

Simple & Powerful: Go from raw text to a searchable vector store with one command.

📦 Installation
Install Vectrino and its dependencies with pip.

Bash

pip install vectrino
⚙️ Quick Start
Connect to your Trino cluster and run a query to select the data you want to vectorize.

Use Vectrino to extract, transform, and load the data into Milvus.

Bash

vectrino sync \
  --trino-host trino-coordinator:8080 \
  --milvus-host milvus-cluster:19530 \
  --query "SELECT document_id, text_content FROM hive.default.my_docs_table"
Vectrino handles the rest: It executes the query on Trino, runs the text through an embedding model, and populates your Milvus collection with the resulting vectors.

📚 Documentation
Connecting to Starburst Enterprise: A guide for enterprise users on how to configure and optimize Vectrino for the Starburst platform.

Querying Best Practices: Tips for writing efficient Trino queries for vectorization.

Supported Embedding Models: A list of the pre-packaged models and how to use them.