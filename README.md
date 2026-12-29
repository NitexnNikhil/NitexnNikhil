# Nikhil Pathrabe

**AI Engineer at Bootcoding** · Voice AI & backend systems  
[Portfolio](https://nikhil-pathrabe-portfolio.vercel.app/) · [Email](mailto:pathrabenikhil23@gmail.com) · [All repositories](https://github.com/NitexnNikhil?tab=repositories)

I build voice agents and the backend services that support them. At Bootcoding, I work on real-time AI interviews, retrieval-augmented generation (RAG), and CI/CD for cloud deployments.

## Featured build

### [Streaming voice assistant](https://github.com/NitexnNikhil/ollama-phanon-pocs)

How soon can a voice assistant start speaking? In this prototype, Gemini streams its answer into a Streamlit chat. As the text arrives, I group it into short batches and send them to Phonon for speech synthesis. The browser starts playing audio over a WebSocket while Gemini is still writing.

[Python orchestration](https://github.com/NitexnNikhil/ollama-phanon-pocs/blob/master/app.py) · [Browser audio player](https://github.com/NitexnNikhil/ollama-phanon-pocs/blob/master/voice_component.html)

## More projects

| Project | What it does |
| --- | --- |
| [Readiness Report API](https://github.com/NitexnNikhil/readiness-api) | Turns candidate assessment JSON into HTML and PDF reports with FastAPI. A local renderer handles PDF generation when the browser renderer is unavailable. |
| [Speech-to-text service](https://github.com/NitexnNikhil/stt_service) | Sends audio files to Deepgram, parses the JSON response in Go, and saves each transcript as a text file. |
| [Voice tour guide](https://github.com/NitexnNikhil/Tour-Guide-Agent) | Records a spoken question, selects a response language, and speaks the answer while retaining context for follow-up questions. |
| [LiveKit RPC demo](https://github.com/NitexnNikhil/RPC-Calling) | Registers a remote procedure on a LiveKit agent so a participant can call `greet` and receive a greeting using their room identity. |
| [City tour optimizer](https://github.com/NitexnNikhil/Travelling-Salesman-City-Tour-Optimizer) | Calculates distances between coordinates with the Haversine formula, builds a route using a greedy algorithm, and exports it as GeoJSON. |

## Tools I use

- **Voice & AI** — LiveKit, Deepgram, Gemini, Ollama, LangChain
- **Backend** — Python, FastAPI, Go, Java, Spring Boot
- **Data & deployment** — PostgreSQL, Redis, Google Cloud, AWS, GitHub Actions
