**Document Q&A Assistant**
A lightweight Google Colab script that lets you upload your own documents and chat with them. It uses OpenAI for processing text and FAISS for fast, localized search.

-**Features**
Multi-Format Support: Extracts text directly from .pdf, .docx, .txt, and .md files.

Smart Retrieval: Uses OpenAI's text-embedding-3-small and FAISS vector search to find the most relevant document chunks.

Grounded Answers: Powered by gpt-4o-mini with strict instructions to answer only based on the context of your uploaded files, complete with source file citations.

Interactive Chat: Runs a simple, continuous Q&A loop right in your Colab output.

-**How to Run in Colab**
Set your API Key: Add your OpenAI API key to Colab's 🔑 Secrets tab (on the left sidebar) under the name OPENAI_API_KEY. Ensure notebook access is toggled on.

Run the Script: Execute the cell. It will automatically install the necessary packages (openai, faiss-cpu, pypdf, python-docx, tiktoken) and prompt you to upload your files.

Start Asking: Once the files are indexed, type your questions into the text prompt. Type exit or quit when you are done.
