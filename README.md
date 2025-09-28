# Agent_RAG_with_Contextual_AI

Building Retrieval-Augmented Generation (RAG) systems for enterprise applications can be complex, involving infrastructure, chunking, and retrieval strategies. This code repo with sample financial documents demonstrates how to use **Contextual AI's managed platform** to simplify the process of building RAG agents.
Traditional RAG implementations face numerous challenges:
 - **Complex Infrastructure**: Setting up vector databases, embedding models, and retrieval systems
 - **Document Processing**: Handling diverse formats, tables, charts, and hierarchical content
 - **Hallucination Control**: Ensuring responses stay grounded in source documents
 - **Performance Evaluation**: Testing and optimizing retrieval accuracy and response quality

 Contextual AI offers a managed system designed to address these challenges and help you get started with RAG agents quickly.
 https://app.contextual.ai -- create API key 
 Step 2: Create Your Document Datastore

### Understanding Datastores

A **datastore** in Contextual AI is a secure, isolated container for your documents and their processed representations. Each datastore provides:

- **🔒 Isolated Storage**: Documents are kept separate and secure for each use case
- **🧠 Intelligent Processing**: Automatic parsing, chunking, and indexing of uploaded documents
- **⚡ Optimized Retrieval**: High-performance search and ranking capabilities


### Why Separate Datastores?

Each agent should have its own datastore to ensure:
- **Data isolation** between different use cases
- **Security compliance** for sensitive document collections
- **Performance optimization** agents can be customized for specific document types and query patterns

- ##  Step 3: Document Ingestion and Processing

Now that your agent's datastore is set up, let's add some financial documents to it. Contextual AI's document processing engine provides **enterprise-grade parsing** that expertly handles:

- **📊 Complex Tables**: Financial data, spreadsheets, and structured information
- **📈 Charts and Graphs**: Visual data extraction and interpretation
- **📑 Multi-page Documents**: Long reports with hierarchical structure

### Supported File Formats

The platform supports a wide range of document formats:
- **PDF**: PDF documents
- **HTML**: Web pages and HTML documents
- **DOC/DOCX**: Microsoft Word documents
- **PPT/PPTX**: PowerPoint presentations
Sample Financial Documents

we'll use sample financial documents that demonstrate various challenging scenarios:
- **Quarterly revenue reports** with complex tabular information across several files
- **Data analysis documents** with comparative data
- **Statistical reports** with charts and metrics

- Key Observations from Agent Testing

Our RAG agent demonstrates several important capabilities:

✅ **Accurate Data Extraction**: Finds specific numerical data and provides exact figures with citations

✅ **Source Attribution**: Includes inline citations linking responses back to source documents

Step 6: Evaluate your Agent

### Understanding LMUnit Testing Framework

To ensure our RAG agent performs reliably in production, we need systematic evaluation beyond manual testing. Contextual AI provides **LMUnit** - a natural language testing framework that evaluates RAG systems across multiple dimensions.

LMUnit is specifically trained for evaluating natural language unit tests and provides:

* Scores on a continuous 1-5 scale
* Consistent evaluation across different criteria
* Better performance than general-purpose LLMs
* Ability to add rubrics to evaluation

we can visualize the metrics with polar plots. Polar plots as an output (also called radar charts or spider plots) are particularly useful for visualizing multidimensional scores because they excel at showing patterns and trade-offs across several related metrics simultaneously





 
