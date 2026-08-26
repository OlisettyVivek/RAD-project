# OMH Document Intelligence

Enterprise-style Flask application for asking grounded questions about OMH policy documents. The original LangChain, HuggingFace, Chroma, PyMuPDF, and Ollama pipeline remains the retrieval and generation layer; Flask adds document lifecycle APIs and the browser workspace.
## Ollama Cloud API Key Setup

This project uses Ollama Cloud for LLM generation.

An Ollama Cloud API key is required to run the question-answering functionality.

### Step 1: Create an Ollama account

Go to:

https://ollama.com/

Create an account or sign in.

### Step 2: Create an API key

Open the Ollama account/API key section and generate an API key.

Copy the generated key.

### Step 3: Create the `.env` file

In the project root directory, create:

.env

Add:

OLLAMA_API_KEY=your_ollama_api_key_here

Example:

OLLAMA_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxx

Do not add quotation marks unless required by your environment.

### Step 4: Verify the environment

PowerShell:

Get-Content .env

Make sure the key is present.

### Security

Never commit the real `.env` file to GitHub.

The `.gitignore` file should contain:

.env
venv/
__pycache__/
*.pyc
vectorstore/
uploads/
data/raw/

For GitHub submission, provide an `.env.example` file instead:

OLLAMA_API_KEY=your_ollama_api_key_here
## Run

```powershell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

Set `OLLAMA_API_KEY` in `.env` before asking questions. Open `http://127.0.0.1:5000`.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/` | Chat workspace |
| GET | `/documents` | Document management page |
| GET | `/api/health` | Service status and document count |
| GET | `/api/documents` | Documents and aggregate statistics |
| POST | `/api/documents/upload` | Multipart upload and synchronous indexing |
| POST | `/api/documents/<id>/process` | Confirm an existing document |
| POST | `/api/documents/<id>/reindex` | Replace indexed chunks for a document |
| DELETE | `/api/documents/<id>` | Delete source file and indexed chunks |
| GET | `/api/documents/<id>/source` | Retrieved passages for source inspection |
| POST | `/api/chat` | Retrieve context and generate a grounded answer |

Chat accepts `{ "question": "..." }` and returns `answer`, `grounded`, `sources`, `retrieved_chunks`, and `retrieval_details`. Upload accepts a `file` field and supports PDF, DOCX, and TXT up to 20 MB.

## How It Works

Uploads are validated with `secure_filename`, saved under `data/raw/` using an opaque generated filename, loaded into page-aware LangChain documents, cleaned, split, embedded, and appended to the existing Chroma collection. A JSON manifest at `data/documents.json` stores user-facing status, page, chunk, and upload metadata.

The retriever returns the top four MMR chunks. The RAG prompt explicitly restricts the model to retrieved context and provides a fixed unavailable-information response. The API marks an answer grounded only when evidence was retrieved; no-document and empty-retrieval cases return `grounded: false`.

Citations are deduplicated by source and page. Each citation opens a right-side evidence drawer with the document, page, chunk identifier, and retrieved passage. Retrieval details remain expandable below each answer for evaluation and debugging.

## Tests

```powershell
python -m pytest tests/test_api.py
python -m py_compile app.py (Get-ChildItem src -Filter *.py | ForEach-Object { $_.FullName })
node --check static/app.js
node --check static/documents.js
```

## Design Decisions and Limitations

- Flask is retained as the application boundary; the RAG components remain reusable from scripts and tests.
- Heavy embedding, Chroma, and Ollama imports are lazy so health and document pages can load even when those runtime dependencies or credentials are unavailable.
- Indexing is synchronous to keep the current project simple. Large files should move to a background job queue in production.
- The manifest is a lightweight local persistence layer, not a multi-user database. Concurrent uploads should use a transactional store.
- DOCX is read from its XML package with the standard library; complex layouts, tables, images, and scanned PDFs require richer extraction/OCR.
- Existing raw files are displayed as legacy inventory records and are not re-embedded automatically.

These choices demonstrate separation of concerns, grounded generation, source traceability, secure file handling, backward compatibility, and an observable retrieval workflow suitable for RAG evaluation.

OMH Document Intelligence — RAG Assistant

An enterprise-style Retrieval-Augmented Generation (RAG) application for asking questions about uploaded documents and receiving grounded answers with source citations.

The project uses:

Python

Flask for the web application/API

LangChain for the RAG pipeline

Ollama Cloud for LLM generation

Hugging Face Sentence Transformers for embeddings

ChromaDB for vector storage

PyPDF / LangChain document loaders for PDF processing

HTML/CSS/JavaScript for the professional web UI

The system is designed to answer questions only from retrieved document evidence and to explicitly report when supporting information cannot be found.

1. Project Objective

The goal is to build a professional document-question-answering system that can:

Upload documents.

Extract document text.

Clean the extracted text.

Split documents into retrieval-friendly chunks.

Generate embeddings.

Store embeddings in ChromaDB.

Retrieve relevant chunks for a user question.

Send retrieved evidence to an Ollama Cloud LLM.

Generate a grounded answer.

Display document/page citations.

Display retrieval details and relevance scores.

Resist hallucination for questions not supported by the uploaded documents.

Provide a Flask-based professional UI.

Example:

Question

What is the main purpose of this policy?

Answer

The policy's primary purpose is to promote responsible, work-related use of the Internet while supporting productivity, communication, collaboration, and protection of agency resources.

The UI should also display the supporting document and page.

For an unsupported question such as:

What is OMH's policy regarding travel to Mars?

the system should respond that the uploaded documents do not contain information about that topic.

2. RAG Architecture

                    ┌─────────────────────┐
                    │     Flask UI        │
                    │ Upload / Ask / Docs │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
              Upload                       Question
                 │                           │
                 ▼                           ▼
        ┌─────────────────┐         ┌─────────────────┐
        │ Document Loader │         │    Retriever    │
        └────────┬────────┘         └────────┬────────┘
                 │                           │
                 ▼                           │
        ┌─────────────────┐                  │
        │ Text Cleaning   │                  │
        └────────┬────────┘                  │
                 │                           │
                 ▼                           │
        ┌─────────────────┐                  │
        │ Text Chunking   │                  │
        └────────┬────────┘                  │
                 │                           │
                 ▼                           │
        ┌─────────────────┐                  │
        │   Embeddings    │                  │
        └────────┬────────┘                  │
                 │                           │
                 ▼                           │
        ┌─────────────────┐                  │
        │    ChromaDB     │◄─────────────────┘
        │ Vector Database │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Retrieved Chunks│
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ RAG Prompt      │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │  Ollama Cloud   │
        │      LLM        │
        └────────┬────────┘
                 │
                 ▼
        ┌─────────────────┐
        │ Grounded Answer │
        │ + Citations     │
        └─────────────────┘

3. Main RAG Pipeline

The project follows this sequence:

Document
   ↓
Load
   ↓
Clean
   ↓
Chunk
   ↓
Embed
   ↓
ChromaDB
   ↓
Retrieve
   ↓
Filter relevant evidence
   ↓
Build context
   ↓
Ollama Cloud
   ↓
Grounded answer
   ↓
Citation generation

4. Project Structure

Recommended structure:

omh-rag-assistant/
│
├── app.py
├── ingest.py
├── test_rag.py
├── test_vectorstore.py
├── test_scores.py
├── .env
├── .gitignore
├── requirements.txt
├── README.md
│
├── data/
│   └── raw/
│       └── source documents
│
├── uploads/
│       └── files uploaded from Flask UI
│
├── vectorstore/
│       └── ChromaDB persistent database
│
├── src/
│   ├── document_loader.py
│   ├── text_cleaner.py
│   ├── text_splitter.py
│   ├── embeddings.py
│   ├── vector_store.py
│   ├── retriever.py
│   ├── prompts.py
│   └── rag_chain.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
│
├── tests/
│   ├── evaluation_questions.json
│   ├── evaluate_retrieval.py
│   ├── test_citations.py
│   └── test_citation_uniqueness.py
│
└── docs/
    ├── DESIGN_DECISIONS.md
    └── EXECUTION_MANUAL.md

5. Environment Setup

5.1 Open PowerShell

Go to the project:

cd "C:\Users\user\Desktop\agentic ai\omh-rag-assistant"

5.2 Create virtual environment

If the virtual environment does not exist:

python -m venv venv

Activate it:

.\venv\Scripts\Activate.ps1

You should see:

(venv) PS C:\Users\user\Desktop\agentic ai\omh-rag-assistant>

If PowerShell blocks activation:

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

Then:

.\venv\Scripts\Activate.ps1

6. Install Dependencies

Install the core dependencies:

pip install flask flask-cors werkzeug
pip install langchain langchain-core
pip install langchain-ollama
pip install langchain-chroma chromadb
pip install langchain-huggingface
pip install sentence-transformers
pip install pypdf
pip install python-dotenv

Optional:

pip install docx2txt

Check Flask:

python -c "import flask; print('Flask OK')"

Check Ollama integration:

python -c "from langchain_ollama import ChatOllama; print('ChatOllama OK')"

Check Chroma:

python -c "from langchain_chroma import Chroma; print('Chroma OK')"

7. Ollama Cloud Configuration

Create:

.env

Example:

OLLAMA_API_KEY=YOUR_OLLAMA_API_KEY

Do not commit the real API key to GitHub.

Your .gitignore should contain:

venv/
.env
__pycache__/
*.pyc
vectorstore/
uploads/
data/raw/
.streamlit/

The important security rule is:

NEVER commit .env

8. Test Ollama

Create or use:

test_ollama.py

Test:

python test_ollama.py

Expected result:

OLLAMA RESPONSE
...

If the model responds, Ollama Cloud is working.

9. Document Ingestion

The ingestion pipeline is implemented in:

ingest.py

It performs:

PDF
 ↓
Document Loader
 ↓
Cleaning
 ↓
Chunking
 ↓
Embedding
 ↓
ChromaDB

Run:

python ingest.py

Expected output:

OMH RAG DOCUMENT INGESTION

[1/5] Loading PDF documents...
[2/5] Cleaning documents...
[3/5] Creating chunks...
[4/5] Loading embedding model...
[5/5] Creating vector database...

INGESTION COMPLETED SUCCESSFULLY

10. Verify ChromaDB

Run:

python -c "from src.vector_store import get_vector_store; v=get_vector_store(); print('Total Chroma documents:', v._collection.count())"

Example:

Total Chroma documents: 32

This confirms that embeddings/chunks are stored.

11. Verify Vector Retrieval

Run:

python test_vectorstore.py

The test should display retrieved documents, metadata, page numbers, and text previews.

Example:

Vector store loaded successfully.

Retrieved documents:

1. OMH_Policy_Manual_1.pdf
Page: 6

2. OMH_Policy_Manual_1.pdf
Page: 1

12. Retrieval Evaluation

The project includes a retrieval evaluation set:

tests/evaluation_questions.json

Example:

[
    {
        "question": "What is the main topic of this policy?",
        "type": "answerable"
    },
    {
        "question": "What is the purpose of this policy?",
        "type": "answerable"
    },
    {
        "question": "Who does this policy apply to?",
        "type": "answerable"
    },
    {
        "question": "What are the responsibilities described in the policy?",
        "type": "answerable"
    },
    {
        "question": "What is OMH's policy regarding travel to Mars?",
        "type": "unanswerable"
    }
]

Run:

python tests\evaluate_retrieval.py

The test checks whether relevant chunks are retrieved for answerable and unanswerable questions.

13. Retrieval Score Evaluation

To inspect actual similarity scores:

python test_scores.py

Example:

RETRIEVAL SCORES

Document 1
Score: 0.1546
Page: 4

Document 2
Score: 0.1063
Page: 2

Document 3
Score: 0.0939
Page: 1

Important:

The score is a retrieval similarity/relevance signal. It must not be described as "answer accuracy."

14. RAG Generation

The main RAG implementation is:

src/rag_chain.py

The RAG chain performs:

Question
 ↓
Retriever
 ↓
Relevant chunks
 ↓
Relevance filtering
 ↓
Context creation
 ↓
RAG prompt
 ↓
Ollama Cloud
 ↓
Answer
 ↓
Sources

Run:

python test_rag.py

Example answerable question:

What is the main purpose of this policy?

Expected behavior:

Grounded: True
Answer State: grounded
Retrieved Chunks: ...
Sources: ...

15. Hallucination / Unanswerable Test

Run:

python test_rag.py

Ask:

What is OMH's policy regarding travel to Mars?

Expected behavior:

I couldn't find information about this topic in the uploaded documents.

And:

Grounded: False
Answer State: not_found

This is important because a professional RAG system should not invent an answer when the knowledge base does not contain supporting evidence.

16. Grounding Strategy

The system uses a minimum relevance threshold.

Example configuration:

MIN_RELEVANCE_SCORE = 0.05

The exact threshold should be documented based on evaluation results.

The reasoning is:

Retrieved chunks
      ↓
Relevance filtering
      ↓
Only sufficiently relevant evidence
      ↓
LLM context

If no sufficiently relevant evidence remains:

Do not generate an unsupported answer.
Return:
"I couldn't find information about this topic in the uploaded documents."

17. Citation System

Each source should expose:

Document
Page
Section
Chunk
Relevance score
Preview

Example:

OMH_Policy_Manual_1.pdf
Page: 1
Section: Policy Statement
Score: 0.0939

The answer can include:

[Source: OMH_Policy_Manual_1.pdf, Page 1]

The UI should also show source cards.

18. Citation Test

Run:

python tests\test_citations.py

This validates the citation output.

Example:

CITATIONS

[1] OMH_Policy_Manual_1.pdf
Page: 4
Section: Monitoring
Score: 0.1546

[2] OMH_Policy_Manual_1.pdf
Page: 2
Section: Body of Directive
Score: 0.1063

[3] OMH_Policy_Manual_1.pdf
Page: 1
Section: Policy Statement
Score: 0.0939

19. Citation Uniqueness

Run:

python tests\test_citation_uniqueness.py

Expected:

PASS: No duplicate citations found.

Unique citations: 3
Total citations: 3

This confirms that duplicate source/page citations are removed.

20. Flask Web Application

The final application uses Flask rather than Streamlit.

Start the application:

python app.py

Expected:

* Serving Flask app 'app'
* Debug mode: on
* Running on http://127.0.0.1:5000

Open:

http://127.0.0.1:5000

21. Flask UI Requirements

The UI should provide:

Dashboard

OMH Document Intelligence

AI-powered document question answering

Upload

+ Upload Document

Supported document types can include:

PDF
DOCX
TXT

depending on the implemented loaders.

Ask

Ask your documents

[ What is the main purpose of this policy? ]

[ Ask ]

Answer

Show:

Grounded answer

or:

Information not found

Sources

Each source should show:

Document
Page
Section
Relevance
Evidence preview

Retrieval details

Expandable section:

View retrieval details

Show:

Retrieved chunks
Chunk number
Document
Page
Score
Preview

22. Upload Workflow

The professional UI should follow:

User selects document
        ↓
Flask upload endpoint
        ↓
Validate file
        ↓
Save file
        ↓
Extract text
        ↓
Clean text
        ↓
Split into chunks
        ↓
Generate embeddings
        ↓
Store in ChromaDB
        ↓
Return success

The UI should show progress states such as:

Uploading...
Processing...
Creating chunks...
Generating embeddings...
Indexing...
✓ Document ready

23. Flask API Design

Recommended endpoints:

GET  /
POST /api/upload
POST /api/ask
GET  /api/documents
DELETE /api/documents/<id>

Upload

POST /api/upload

Receives a document.

Returns:

{
    "success": true,
    "filename": "example.pdf",
    "message": "Document uploaded and indexed successfully"
}

Ask

POST /api/ask

Request:

{
    "question": "What is the main purpose of this policy?"
}

Response:

{
    "answer": "...",
    "grounded": true,
    "answer_state": "grounded",
    "retrieved_chunks": 3,
    "sources": []
}

Documents

GET /api/documents

Returns uploaded documents and their processing status.

Delete

DELETE /api/documents/<id>

Deletes a document from the document management layer.

24. Source Evidence Drawer

When the user clicks a source, display a side drawer.

Example:

SOURCE EVIDENCE

Document
i-100Intranet.pdf

Page
1

Chunk
chunk_03

Relevance
0.20

Retrieved evidence

"Once a policy directive has been distributed
and implementation has been initiated..."

The drawer should have:

× Close

and optionally:

View source →

25. Professional UI Design

Recommended style:

Clean enterprise interface

White cards

Light gray background

Blue primary action

Dark navy text

Green grounded status

Amber warning state

Red error state

Rounded cards

Consistent spacing

Responsive layout

Accessible buttons

Clear typography

Avoid:

Excessive gradients

Large animations

Gaming-style UI

Unnecessary decorative elements

Technical information being shown before the answer

26. Recommended UI Layout

┌──────────────────────────────────────────────────────────┐
│ OMH Document Intelligence                 ● System Ready │
├───────────────┬──────────────────────────────────────────┤
│               │                                          │
│ + Upload      │        Ask your documents                │
│               │                                          │
│ Documents     │  ┌────────────────────────────────────┐  │
│               │  │ What is the main purpose...?       │  │
│ 📄 Policy.pdf │  └────────────────────────────────────┘  │
│               │                       [ Ask ]             │
│ 📄 Manual.pdf │                                          │
│               │  ✓ Grounded answer                       │
│ Statistics    │                                          │
│               │  The policy's primary purpose...         │
│ 2 Documents   │                                          │
│ 12 Pages      │  Sources                                 │
│ 32 Chunks     │  ┌────────────────────────────────────┐  │
│               │  │ 📄 Policy.pdf                       │  │
│               │  │ Page 1 • Policy Statement           │  │
│               │  │ Relevance: 0.20                     │  │
│               │  └────────────────────────────────────┘  │
│               │                                          │
└───────────────┴──────────────────────────────────────────┘

27. Document Statistics

The UI should show:

DOCUMENT STATISTICS

Documents
2

Pages
12

Chunks
32

These values should come from the actual document/vector store state where possible.

28. Important Duplicate-Document Issue

If the same PDF is copied into the ingestion directory twice, ChromaDB may contain duplicate content.

Before rebuilding the database:

Remove-Item -Recurse -Force .\vectorstore

Then:

python ingest.py

Verify:

python -c "from src.vector_store import get_vector_store; v=get_vector_store(); print('Total Chroma documents:', v._collection.count())"

Avoid repeatedly running ingestion without a clear duplicate-handling strategy.

The production upload system should assign a unique document_id and avoid indexing the same document twice unless the user intentionally uploads a new version.

29. Troubleshooting

Problem: PowerShell interprets Python code as commands

Wrong:

from langchain_ollama import ChatOllama

Do not type Python statements directly into PowerShell.

Correct:

python -c "from langchain_ollama import ChatOllama; print('ChatOllama OK')"

Or create a .py file:

notepad test.py

then run:

python test.py

Problem: get_vector_store import error

Check:

Get-Content .\src\vector_store.py

The file must contain:

def get_vector_store():
    ...

Then:

python -c "from src.vector_store import get_vector_store; print('Vector store import OK')"

Problem: Chroma has zero documents

Check:

python -c "from src.vector_store import get_vector_store; v=get_vector_store(); print(v._collection.count())"

If zero:

Remove-Item -Recurse -Force .\vectorstore
python ingest.py

Then verify again.

Problem: Retriever returns zero relevant chunks

First inspect raw retrieval:

python test_scores.py

Look at the actual scores.

Do not blindly increase or decrease the threshold.

Use evaluation results to justify the threshold.

Problem: RAG says "not found" for a valid question

Run:

python test_scores.py

If relevant chunks have scores below the configured threshold, adjust the threshold based on evaluation.

Then retest:

python test_rag.py

Problem: Ollama Cloud error

Check .env:

Get-Content .env

Do not paste the real API key into GitHub, screenshots, or public chats.

Test:

python test_ollama.py

Problem: Hugging Face warning

You may see:

Warning: You are sending unauthenticated requests to the HF Hub.

This means the Hugging Face Hub request is unauthenticated.

The embedding model can still load, but authenticated access can provide higher limits and more reliable downloads.

Problem: Flask startup is slow

The embedding model is loaded during application startup.

This can cause a delay:

Loading weights...

This is expected for the current architecture.

A later optimization can load/cache the embedding model once and reuse it.

30. Development Commands

Activate environment:

.\venv\Scripts\Activate.ps1

Run ingestion:

python ingest.py

Check vector database:

python -c "from src.vector_store import get_vector_store; v=get_vector_store(); print('Total Chroma documents:', v._collection.count())"

Test vector store:

python test_vectorstore.py

Test retrieval:

python tests\evaluate_retrieval.py

Test scores:

python test_scores.py

Test RAG:

python test_rag.py

Test citations:

python tests\test_citations.py

Test citation uniqueness:

python tests\test_citation_uniqueness.py

Run Flask:

python app.py

Stop Flask:

CTRL + C

31. Clean Rebuild

When changing:

chunking

embedding model

document preprocessing

metadata

vector database configuration

rebuild the vector database.

Run:

Remove-Item -Recurse -Force .\vectorstore

Then:

python ingest.py

Verify:

python -c "from src.vector_store import get_vector_store; v=get_vector_store(); print('Total Chroma documents:', v._collection.count())"

Then run:

python tests\evaluate_retrieval.py

and:

python test_rag.py

32. Evaluation Strategy

The project should not be evaluated only by checking whether the UI runs.

Evaluate:

Retrieval quality
        +
Grounding
        +
Citation correctness
        +
Hallucination resistance
        +
UI functionality

The current evaluation set contains:

4 answerable questions
1 unanswerable question

Future evaluation should include more questions covering:

Policy purpose

Applicability

Responsibilities

Acceptable use

Prohibited activities

AI usage

Monitoring

Security

Privacy

Exceptions

Enforcement

33. Retrieval Configuration

The initial retriever uses a small top-k retrieval configuration.

Current target:

similarity search
k = 4

This is a baseline, not a permanent assumption.

A professional evaluation should compare:

Similarity Search
vs
MMR Search

and test:

k = 3
k = 4
k = 5

The final configuration should be selected based on observed retrieval quality.

A suitable explanation is:

"Several retrieval configurations were evaluated. The final configuration was selected because it provided sufficient relevant context while limiting irrelevant passages and redundant evidence."

34. Design Decisions

The project should be able to explain every major design choice.

Why RAG?

RAG allows the application to ground answers in external documents instead of relying only on the LLM's internal knowledge.

Why embeddings?

Embeddings convert document chunks and questions into vectors so semantically related content can be retrieved.

Why ChromaDB?

ChromaDB provides persistent vector storage and similarity search suitable for a local RAG prototype.

Why Ollama Cloud?

Ollama Cloud provides the generation model used to produce natural-language answers from retrieved context.

Why temperature 0?

A low/zero temperature favors deterministic and consistent responses for policy/document question answering.

Why citations?

Citations allow the user to inspect the evidence supporting the generated answer.

Why an unanswerable test?

A RAG system must demonstrate that it can refuse to answer when the knowledge base lacks supporting evidence.

Why relevance filtering?

Retrieving a chunk does not automatically mean that the chunk is sufficiently relevant. Filtering helps reduce irrelevant context and unsupported generation.

35. Phase Completion

Project phases:

PHASE 1   Environment Setup             ✅
PHASE 2   PDF Ingestion                 ✅
PHASE 3   PDF Cleaning                  ✅
PHASE 4   Chunking                      ✅
PHASE 5   Embeddings                    ✅
PHASE 6   ChromaDB                      ✅
PHASE 7   Retriever                     ✅
PHASE 8   Ollama Cloud                  ✅
PHASE 9   RAG Generation                ✅
PHASE 10  Grounding                     ✅
PHASE 11  Basic Citations               ✅
PHASE 12  Source Deduplication          ✅
PHASE 13  Retrieval Evaluation          ✅
PHASE 14  Citation Improvement          ✅
PHASE 15  Professional Flask UI         ✅ 
PHASE 16  Explanation Document          ✅
PHASE 17  Execution Manual              ✅

36. Final Testing Checklist

Before submission:

[ ] Virtual environment works
[ ] Dependencies installed
[ ] .env configured
[ ] API key not committed
[ ] Documents load successfully
[ ] Text cleaning works
[ ] Chunking works
[ ] Embeddings work
[ ] ChromaDB contains documents
[ ] Retrieval works
[ ] Retrieval evaluation completed
[ ] RAG generation works
[ ] Answerable questions return grounded answers
[ ] Unanswerable questions return not_found
[ ] Citations are displayed
[ ] Duplicate citations are removed
[ ] Flask application starts
[ ] Upload button works
[ ] Uploaded document is indexed
[ ] Document list updates
[ ] Question answering works from uploaded documents
[ ] Source evidence drawer works
[ ] Retrieval details are visible
[ ] Delete document works
[ ] UI handles errors
[ ] README is complete
[ ] Design decisions are documented
[ ] Execution manual is documented
[ ] GitHub repository is cleaned

37. Git Commands

Initialize repository if required:

git init

Check status:

git status

Add files:

git add .

Commit:

git commit -m "Build OMH document intelligence RAG assistant"

Add remote:

git remote add origin YOUR_GITHUB_REPOSITORY_URL

Push:

git branch -M main
git push -u origin main

Before pushing, verify:

git status

Make absolutely sure .env is not included.

Check:

git status --short

38. Recommended GitHub Repository

The repository should contain:

README.md
requirements.txt
app.py
ingest.py
src/
templates/
static/
tests/
docs/
.gitignore
.env.example

Create an example environment file:

.env.example

with:

OLLAMA_API_KEY=your_api_key_here

Never put the real key there.

39. Demo Flow

For a company/demo presentation:

Step 1

Start environment:

.\venv\Scripts\Activate.ps1

Step 2

Start Flask:

python app.py

Step 3

Open:

http://127.0.0.1:5000

Step 4

Upload:

OMH_Policy_Manual_1.pdf

Step 5

Ask:

What is the main purpose of this policy?

Show:

Grounded answer
+
Source
+
Page
+
Evidence

Step 6

Ask:

Who does this policy apply to?

Show the supporting citation.

Step 7

Ask:

What is OMH's policy regarding travel to Mars?

Show:

Information not found

This demonstrates hallucination resistance.

Step 8

Open:

View retrieval details

Explain:

Question
 ↓
Embedding
 ↓
Vector search
 ↓
Top-k chunks
 ↓
Relevance filtering
 ↓
LLM
 ↓
Grounded answer
 ↓
Citations

40. What to Explain During the Company Review

Be prepared to explain:

Document processing

"Uploaded documents are loaded, cleaned, and divided into smaller chunks before embedding."

Embeddings

"The embedding model converts document chunks and questions into vector representations so semantically related content can be retrieved."

Vector database

"ChromaDB stores the embeddings and associated metadata for persistent retrieval."

Retrieval

"The retriever performs similarity-based search and returns the most relevant chunks."

Relevance filtering

"Retrieved chunks are filtered using a relevance threshold so weak evidence is not unnecessarily passed to the LLM."

Generation

"The retrieved evidence is inserted into a controlled RAG prompt and sent to Ollama Cloud."

Grounding

"The application instructs the model to answer from the provided evidence and return an explicit not-found response when the evidence does not support the question."

Citations

"Every displayed source is associated with document and page metadata so users can inspect the evidence."

Evaluation

"I created answerable and unanswerable evaluation questions to test retrieval quality and hallucination resistance."

Why Flask?

"Flask provides a lightweight Python backend for exposing the RAG pipeline through web endpoints while allowing a custom professional frontend."

41. Final System

The final product should look like:

                OMH DOCUMENT INTELLIGENCE
                         │
          ┌──────────────┴──────────────┐
          │                             │
     Upload Documents              Ask Questions
          │                             │
          ▼                             ▼
   Document Processing              Retriever
          │                             │
          ▼                             ▼
      Chunking                    Relevant Evidence
          │                             │
          ▼                             ▼
      Embeddings                   Relevance Filter
          │                             │
          ▼                             ▼
       ChromaDB ───────────────────► Context
                                        │
                                        ▼
                                  Ollama Cloud
                                        │
                                        ▼
                                Grounded Answer
                                        │
                              ┌─────────┴─────────┐
                              ▼                   ▼
                         Citations          Evidence Drawer

42. Submission Goal

The completed project should demonstrate more than "a chatbot."

It should demonstrate a complete, explainable RAG system:

Document ingestion
        +
Vector retrieval
        +
LLM generation
        +
Grounding
        +
Citation
        +
Evaluation
        +
Professional Flask UI
        +
Documentation

The most important principle is:

Every answer should be traceable back to retrieved document evidence.