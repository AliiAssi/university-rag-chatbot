# BONDO2: RAG university chatbot

A chatbot that answers questions about a university (faculty, publications, majors, credits) from the university's own files. It uses only open-source models, and it runs on a free Google Colab GPU.

<img src="docs/demo.gif" alt="The chatbot answering questions about a professor's publications and the credits in a major" width="360">

**Full demo videos:** [older version of this repo](https://github.com/AliiAssi/university-rag-chatbot/tree/7074b0fe8a4dbebf1d4c81e340a0a5367c73e1ad/chatbot-demo-videos) | **Slides:** [Chatbot.pptx](chatbot-powerpoint-presentation/Chatbot.pptx)

## How it works

1. **Load.** CSV, PDF, TXT and JSON files are read with LangChain loaders.
2. **Chunk.** Text is split into chunks of 260 characters with an overlap of 100. JSON is split by structure, so related fields stay together.
3. **Embed.** Each chunk is embedded with `BAAI/bge-m3` and stored in a FAISS index.
4. **Retrieve.** The closest chunks are fetched, filtered by score, and added to the prompt up to a context limit.
5. **Answer.** `Llama-2-13b-chat`, loaded in 4-bit so it fits on a T4 GPU, writes the answer from that context.

We also tried Mistral 7B, Qwen 2.5 14B and `bge-large-en-v1.5`. The pair above gave the best answers on our test questions.

## What's in the repo

| Folder | What it is |
|---|---|
| `chatbot-server-side` | Notebook with the RAG pipeline and a Flask API |
| `chatbot-client-side` | React (Vite) chat interface, with Markdown and math rendering, speech input and export to Word |
| `chatbot-scrapers-notebooks` | Notebooks that collect faculty data from Google Scholar and ResearchGate |
| `chatbot-data-used-in-the-demo` | Sample data |

## Run it

You need a Hugging Face account with access to Llama 2, and an ngrok account.

**Server**

1. Open `chatbot-server-side/Chatbot_Project_v1.ipynb` in Google Colab and set the runtime to **T4 GPU**.
2. Upload your data files, and list them under `doc_paths` in the `CONFIG` cell.
3. Add your Hugging Face and ngrok tokens. Keep them out of any copy you commit.
4. Run all the cells. The last one prints the public URL of the API.

**Client**

```bash
cd chatbot-client-side
npm install
npm run dev
```

Then point `src/api/llm.js` at the URL from the notebook. See the [client README](chatbot-client-side/README.md) for more.

## Authors

[Ali Assi](https://github.com/AliiAssi) and [Layal Saad](https://github.com/layalsaad).

## License

[MIT](LICENSE)
