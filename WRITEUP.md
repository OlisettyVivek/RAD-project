\# OMH RAG Assistant - Technical Write-up



\## 1. Project Overview



This project implements a Retrieval-Augmented Generation (RAG) assistant for answering questions from OMH policy documents.



The system allows documents to be processed into searchable chunks, stores their embeddings in a vector database, retrieves relevant passages for a user question, and uses an LLM to generate an answer grounded in the retrieved document content.



The main goal was to make sure that the assistant does not rely only on the language model's general knowledge. Instead, it retrieves relevant evidence from the uploaded documents and uses that evidence to generate the response.



The system also handles questions that are not covered by the documents. For example, when asked:



"What is OMH's policy regarding travel to Mars?"



the system responds that the provided OMH policy documents do not contain information about the topic instead of inventing an answer.



\---



\## 2. Tools and Technologies Used



\### Python



Python was used as the main programming language because the RAG ecosystem has strong support for document processing, embeddings, vector databases, and LLM integration.



\### LangChain



LangChain was used to connect the different parts of the RAG pipeline:



PDF documents

→ document cleaning

→ chunking

→ embeddings

→ vector database

→ retrieval

→ LLM generation.



\### ChromaDB



ChromaDB was selected as the vector database.



It stores the embeddings of document chunks and allows similarity-based retrieval when a user asks a question.



The vector store is persisted locally in:



vectorstore/



The final ingestion created 32 document chunks.



\### Hugging Face Sentence Transformers



The embedding model used is:



sentence-transformers/all-MiniLM-L6-v2



This model converts both document chunks and user questions into numerical vectors so that semantically similar content can be retrieved.



\### Ollama Cloud



Ollama Cloud was used for answer generation.



The model configured in the project is:



gpt-oss:120b



The LLM receives the retrieved document context and the user's question and generates a grounded response.



\### Flask



A Flask-based web application was implemented instead of Streamlit.



The Flask application provides the document upload, document management, and question-answering interface.



\### HTML / CSS / JavaScript



The frontend uses standard HTML, CSS, and JavaScript.



The UI includes:



\- Document upload

\- Document management

\- Uploaded document list

\- Document statistics

\- Question input

\- Answer display

\- Source/citation information

\- Retrieved evidence details



\---



\## 3. RAG Pipeline



The implemented pipeline is:



PDF

↓

PDF document loader

↓

Text cleaning

↓

Text splitting

↓

Embedding generation

↓

ChromaDB

↓

Similarity retrieval

↓

Relevance filtering

↓

Context construction

↓

Ollama LLM

↓

Grounded answer + sources



The main project components are separated into different Python modules.



Examples include:



src/document\_loader.py

src/text\_cleaner.py

src/text\_splitter.py

src/embeddings.py

src/vector\_store.py

src/retriever.py

src/prompts.py

src/rag\_chain.py



This separation makes the system easier to test and modify.



\---



\## 4. PDF Cleaning and Processing



The input documents are PDF policy manuals.



The PDF loader extracts the text page by page while preserving useful metadata such as:



\- filename

\- page number

\- document ID

\- source

\- total pages

\- document type



The extracted documents are then passed through the cleaning stage.



The cleaning process removes or normalizes unnecessary formatting and prepares the text for chunking.



The cleaned pages are divided into smaller chunks before embedding.



During testing, the ingestion process reported:



Total pages loaded: 12



Created chunks: 32



The 12 pages came from two six-page PDF files containing the same OMH policy content.



The metadata is retained with each chunk so that retrieved evidence can later be associated with the original document and page.



\---



\## 5. Retrieval Evaluation



A retrieval evaluation script was created:



tests/evaluate\_retrieval.py



Five evaluation questions were used.



Four questions were answerable from the policy and one was intentionally unanswerable.



Example answerable question:



"What is the main purpose of this policy?"



Example unanswerable question:



"What is OMH's policy regarding travel to Mars?"



The retriever successfully returned relevant policy pages for the answerable questions.



The unanswerable question also returned semantically similar chunks, which is expected with similarity search. Therefore, the RAG generation layer was also designed to determine whether the retrieved evidence actually supports the question.



The final RAG test correctly produced:



"The provided OMH policy documents do not contain information about this topic."



for the Mars question.



\---



\## 6. Relevance Scoring



During development, retrieval scores were inspected directly.



For example, the question:



"What is the main purpose of this policy?"



returned four documents with scores approximately:



0.1546

0.1063

0.0939

0.0374



This helped identify an important issue with the initial relevance threshold.



A threshold that was too high caused relevant documents to be discarded even though the retriever was returning useful information.



The retrieval and generation logic was therefore adjusted so that relevant evidence could reach the LLM while still allowing the system to return "information not found" when the question was not supported.



\---



\## 7. Citation and Evidence Handling



The system keeps document metadata with every retrieved chunk.



The response can expose:



\- Document filename

\- Page number

\- Chunk ID

\- Relevance score

\- Retrieved text preview

\- Section information



Duplicate citations are removed using the document/page combination.



A citation uniqueness test was also created:



tests/test\_citation\_uniqueness.py



The test produced:



PASS: No duplicate citations found.



Unique citations: 3

Total citations: 3



This ensures that the same document page is not unnecessarily displayed multiple times as a separate source.



\---



\## 8. Problems Encountered



Several issues were encountered during development.



\### Vector store function mismatch



Initially, the retriever expected:



get\_vector\_store()



but the vector store implementation did not expose that function.



This produced:



ImportError:

cannot import name 'get\_vector\_store'



The vector store was updated to provide the required function.



\---



\### Empty retrieval results



At one stage, the evaluation returned:



Retrieved chunks: 0



for every question.



The vector database itself contained 32 chunks, so the issue was not that the database was empty.



The problem was related to the retrieval/relevance filtering logic.



Retrieval scores were then inspected directly to understand the behavior.



\---



\### Duplicate document ingestion



Two copies of the OMH policy PDF were present in the raw data directory.



The ingestion process therefore loaded:



12 pages



instead of the expected 6 pages.



This resulted in:



32 chunks



and duplicate-looking retrieval results.



The issue was identified by inspecting the source filenames and vector store metadata.



\---



\### RAG relevance threshold



The first implementation used a minimum relevance score that was too restrictive.



Although the retriever returned useful documents, the RAG layer sometimes rejected them because their scores were below the threshold.



The threshold and retrieval logic were adjusted after inspecting actual retrieval scores.



\---



\### Flask development server reloads



While developing the Flask application, Flask debug mode repeatedly restarted the application when source files changed.



Some reloads also occurred after files inside the virtual environment changed.



This caused the embedding model to load multiple times.



For a production deployment, a production WSGI server and appropriate reload configuration would be preferable.



\---



\### Frontend "Failed to fetch"



During UI testing, the frontend displayed:



"Failed to fetch"



The Flask server itself was running and document-related APIs were returning successful responses.



The next debugging step was to verify that the frontend question endpoint matches the Flask question API and to inspect the browser network request.



\---



\## 9. Testing Performed



Several tests were performed during development.



\### Vector store test



The vector store was tested directly to confirm that documents could be retrieved.



\### Retrieval evaluation



The five-question evaluation tested both answerable and unanswerable questions.



\### RAG test



The RAG pipeline was tested using:



tests/test\_rag.py



For example, the question:



"What is the main purpose of this policy?"



produced a grounded answer based on the OMH policy.



The Mars question correctly returned that the information was not available in the uploaded documents.



\### Citation test



The citation output was inspected to make sure retrieved sources included document and page information.



\### Citation uniqueness test



The citation uniqueness test confirmed that duplicate document/page citations were removed.



\---



\## 10. What I Would Improve With More Time



If more development time were available, I would improve the system in several areas.



\### Better retrieval



I would evaluate additional embedding models and compare retrieval quality using a larger evaluation dataset.



I would also experiment with:



\- hybrid keyword + semantic retrieval

\- reranking

\- better chunk sizes

\- overlap tuning

\- metadata filtering



\### Better document ingestion



I would add stronger duplicate-document detection so that the same PDF is not indexed multiple times.



I would also add support for additional document formats such as DOCX and TXT if required.



\### Better citation accuracy



I would make citations directly traceable to the exact retrieved passage and page.



The UI could allow users to click a citation and view the exact evidence used to generate the answer.



\### Better evaluation



I would expand the evaluation dataset beyond five questions.



The evaluation could measure:



\- Retrieval Precision

\- Recall

\- Hit@K

\- MRR

\- Answer correctness

\- Citation correctness

\- Groundedness



\### Production deployment



The current Flask application is suitable for development and demonstration.



For production, I would use:



\- Production WSGI server

\- Environment-based configuration

\- Authentication

\- File size/type validation

\- Better logging

\- Error monitoring

\- Persistent database configuration

\- Secure API key handling



\### Improved frontend



The assignment does not require a polished frontend, but the current Flask UI could be improved with better loading indicators, upload progress, clearer citation navigation, and better error messages.



\---



\## 11. Final Result



The final system demonstrates an end-to-end RAG workflow:



1\. Upload policy documents.

2\. Extract and clean document text.

3\. Split documents into chunks.

4\. Generate embeddings.

5\. Store embeddings in ChromaDB.

6\. Retrieve relevant chunks for a question.

7\. Filter and organize retrieved evidence.

8\. Send the evidence to the Ollama LLM.

9\. Generate a grounded response.

10\. Display document/page citations.

11\. Refuse to invent information when the documents do not support the question.



The system was tested using both answerable and unanswerable questions and includes retrieval and citation evaluation scripts.

