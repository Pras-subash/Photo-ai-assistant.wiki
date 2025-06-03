= Photo-AI-Assistant =

'''Photo-AI-Assistant''' is an intelligent tool designed to provide efficient retrieval of photography knowledge. It leverages the power of the '''llama3 LLM''', '''Huggingface sentence transformers''', and a '''Retrieval-Augmented Generation (RAG)''' architecture to deliver contextual and accurate answers to photography-related queries.

== Description ==
This project aims to create an AI assistant that can answer questions about photography by processing and accessing relevant documentation. By utilizing a RAG architecture, the assistant can provide more informed and contextually relevant responses, enhancing the user's ability to quickly find specific photography knowledge. The system supports local document processing and storage, making it a powerful offline knowledge retrieval tool.

== Key Features ==

'''Intelligent Knowledge Retrieval:''' Quickly access photography-related information.

'''LLM Integration:''' Powered by the llama3 Large Language Model for advanced understanding.

'''Sentence Transformers:''' Utilizes Huggingface sentence transformers for efficient semantic search.

'''Retrieval-Augmented Generation (RAG):''' Enhances response quality by retrieving relevant documents before generating answers.

'''Local Document Processing:''' Ability to process and store documentation locally.

'''Contextual Answers:''' Provides answers that are relevant to the query's context.

== How It Works ==
The Photo-AI-Assistant operates on a RAG architecture. When a user poses a question, the system first retrieves relevant documents from its local knowledge base using sentence transformers. These retrieved documents, along with the user's query, are then fed into the llama3 LLM, which generates a comprehensive and contextually accurate answer. This approach ensures that the responses are not only grammatically correct but also factually grounded in the provided documentation.

== Tools Used ==
The Photo-AI-Assistant relies on several powerful tools and libraries to achieve its functionality:

'''llama3 LLM:''' This is the core Large Language Model responsible for understanding queries and generating human-like responses. Its advanced natural language processing capabilities enable it to provide comprehensive answers based on the retrieved context.

'''Huggingface Sentence Transformers:''' These models are used for converting text (both queries and documents in the knowledge base) into numerical vector representations (embeddings). This allows for efficient semantic search, where the system can find documents that are conceptually similar to the user's query, even if they don't share exact keywords.

'''Retrieval-Augmented Generation (RAG) Architecture:''' This is the overarching framework that combines information retrieval with text generation. It's crucial for grounding the LLM's responses in factual data, preventing hallucinations, and ensuring accuracy.

'''Python:''' The entire project is implemented in Python, leveraging its extensive ecosystem of libraries for AI and data processing.

== Alternative Tools ==
While the current implementation uses specific tools, several alternatives could be considered for different components of the Photo-AI-Assistant:

'''Alternative LLMs:'''
** '''GPT-3/GPT-4 (OpenAI):''' Powerful proprietary models known for their strong performance across various NLP tasks.
** '''Mistral, Falcon, LLaMA (other versions):''' Other open-source LLMs that could be fine-tuned for specific photography knowledge.
** '''Cohere Command:''' Another strong commercial LLM offering.

'''Alternative Embedding Models (instead of Huggingface Sentence Transformers):'''
** '''OpenAI Embeddings:''' Commercial embedding models from OpenAI.
** '''Google's Universal Sentence Encoder (USE):''' Another popular open-source model for generating sentence embeddings.
** '''FastText or Word2Vec:''' While more traditional word-level embeddings, they can be adapted for document similarity.

'''Alternative Vector Databases/Retrieval Systems (if scaling beyond local files):'''
** '''Faiss:''' A library for efficient similarity search and clustering of dense vectors.
** '''Pinecone, Weaviate, Milvus:''' Dedicated vector databases designed for large-scale similarity search and RAG applications.
** '''Elasticsearch with vector capabilities:''' Can be used for combined keyword and semantic search.

== Running on Desktop ==
To run the Photo-AI-Assistant on your desktop, you will generally follow these steps. Please note that specific commands might vary slightly based on your operating system and Python environment setup.

'''Prerequisites:'''

'''Python 3.8+''': Ensure you have a compatible version of Python installed.

'''Git:''' For cloning the repository.

'''Installation Steps:'''

'''Clone the Repository:'''
Navigate to your desired directory in the terminal or command prompt and clone the GitHub repository:

git clone https://github.com/Pras-subash/Photo-ai-assistant.git
cd Photo-ai-assistant

'''Create a Virtual Environment (Recommended):'''
It's good practice to create a virtual environment to manage dependencies:

python -m venv venv

Activate the virtual environment:

'''On Windows:'''

.\venv\Scripts\activate

'''On macOS/Linux:'''

source venv/bin/activate

'''Install Dependencies:'''
Install all the required Python libraries using the requirements.txt file:

pip install -r requirements.txt

'''Prepare the Knowledge Base:'''
Place your photography documentation (e.g., text files, PDFs converted to text) into the knowledge_base/ directory. The system will process these files to build its understanding.

'''Run the Assistant:'''
Once dependencies are installed and the knowledge base is populated, you can run the main script:

python photography_ai.py

Follow any on-screen prompts or instructions provided by the photography_ai.py script to interact with the AI assistant.

'''Deactivating the Virtual Environment:'''
When you are done using the assistant, you can deactivate the virtual environment:

deactivate

== Files and Structure ==
The repository includes the following key components:

README.md: General information and project overview.

photography_ai.py: The core Python script for the AI assistant.

requirements.txt: Lists the necessary Python dependencies.

knowledge_base/: A directory intended to store photography documentation and knowledge files.

.gitignore: Specifies intentionally untracked files to ignore.