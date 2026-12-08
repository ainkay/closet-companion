# 👗 Closet Companion

**Your personal fashion bestie!**

Closet Companion is an AI-powered fashion assistant that helps users explore outfit combinations, colour coordination, wardrobe essentials, and clothing care. It uses Retrieval-Augmented Generation (RAG) to answer questions based on a collection of fashion and clothing guides rather than relying entirely on the LLM's general knowledge.

## ✨ Features

- **Fashion Q&A:** Ask questions about styling, outfits, wardrobe essentials, and clothing care.
- **Colour Coordination:** Get guidance on combining colours and creating coordinated outfits.
- **Wardrobe Essentials:** Learn about basic clothing pieces and how to build a versatile wardrobe.
- **Clothing Care:** Find information about garment maintenance, washing, and storage.
- **Document-Based Answers:** Responses are generated using information retrieved from the uploaded knowledge base.
- **Source References:** View the documents and page numbers used to generate an answer.
- **Custom Documents:** Upload your own PDF, TXT, or Markdown files to ask questions about them.
- **Conversational Interface:** Interact with the assistant through a Streamlit chat interface.

## 🧠 How It Works

Closet Companion uses a Retrieval-Augmented Generation (RAG) pipeline.

1. **Document Loading:** Fashion guides are loaded from the `knowledge_base` folder.
2. **Text Extraction:** PDF pages are extracted and converted into documents.
3. **Text Splitting:** Documents are divided into smaller chunks with overlapping content.
4. **Embeddings:** Google Gemini Embeddings convert text chunks into numerical vectors.
5. **Vector Storage:** The embeddings are stored in an in-memory vector store.
6. **Retrieval:** When a user asks a question, the system retrieves the four most relevant chunks.
7. **Generation:** Gemini 2.5 Flash generates an answer using the retrieved context.
8. **Source Attribution:** Retrieved document names and page numbers are displayed alongside the response.

The assistant is instructed to answer only from the retrieved sources. If the information is unavailable, it returns a predefined fallback response.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Interactive web interface |
| LangChain | RAG pipeline and document processing |
| Google Gemini API | Embeddings and AI-generated responses |
| Gemini Embedding 001 | Text embeddings |
| Gemini 2.5 Flash | Language model |
| PyPDF | PDF text extraction |
| InMemoryVectorStore | Vector storage and similarity retrieval |
| Git & GitHub | Version control and project hosting |

## 📁 Project Structure

```text
closet-companion/
│
├── knowledge_base/
│   ├── Apparel_Management.pdf
│   ├── Clothing_Care.pdf
│   └── Wardrobe_Coordination.pdf
│
├── app.py
├── rag_core.py
├── requirements.txt
├── tests.md
├── .gitignore
└── README.md
```

## 📚 Knowledge Base

The application currently uses three fashion-related PDF resources:

- **Apparel Management:** Information about clothing choices and wardrobe management.
- **Clothing Care:** Guidance on garment care and maintenance.
- **Wardrobe Coordination:** Information about wardrobe essentials and coordinating clothing.

These documents form the knowledge base used to retrieve relevant information for user queries.

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/ainkay/closet-companion.git
cd closet-companion
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**Windows (Git Bash):**
```bash
source .venv/Scripts/activate
```

**Windows (Command Prompt):**
```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Get a Gemini API Key

Generate an API key through [Google AI Studio](https://aistudio.google.com/apikey).

The application accepts the API key through the Streamlit sidebar. It is not hardcoded into the source files.

### 5. Run the Application

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit, usually:

```text
http://localhost:8501
```

Enter your Gemini API key in the sidebar and wait for the documents to be indexed.

## 💬 Example Questions

Try asking Closet Companion:

- What are some neutral colours I should have in my wardrobe?
- What is the difference between wardrobe basics and wardrobe extenders?
- How can I coordinate black jeans with a white shirt and a colourful jacket?
- What should I check before washing delicate clothing?
- Why should I organise my wardrobe before buying new clothes?

## ⚙️ Configuration

The main RAG settings are defined in `rag_core.py`:

| Parameter | Value | Description |
|---|---|---|
| Embedding Model | `models/gemini-embedding-001` | Converts text into embeddings |
| Chat Model | `gemini-2.5-flash` | Generates responses |
| Chunk Size | 800 | Maximum characters per text chunk |
| Chunk Overlap | 100 | Overlapping characters between chunks |
| Top K | 4 | Number of relevant chunks retrieved |

## 🔒 Security and Privacy

- API keys are entered through the application interface.
- API keys should never be committed to GitHub.
- `.env` and Streamlit secrets files are excluded through `.gitignore`.
- The vector store is maintained in memory during the application session.

## 🔮 Future Improvements

- Personalised outfit recommendations based on individual wardrobe items.
- Image-based clothing recognition.
- Weather-aware outfit suggestions.
- Outfit recommendations based on occasions.
- Persistent vector storage for faster indexing.
- User profiles and saved outfit collections.

## 👩‍💻 Author

**Ain Kay**

B.Tech – Software Product Engineering

GitHub: [@ainkay](https://github.com/ainkay)

---

*Closet Companion — Making everyday outfit decisions a little easier, one question at a time. 👗*