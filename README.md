🧠 Mini ChatGPT — DeepSeek R1 Thinking UI (Streamlit + Ollama)

A lightweight, real-time AI chat interface built with Streamlit, powered by DeepSeek-R1 running locally through Ollama.
This app includes a unique “thinking phase” UI, letting users see the model’s reasoning (inside <think> tags) before the final response appears — similar to DeepSeek on the web.

🚀 Features
✔️ Real-time Streaming

The model streams responses token-by-token for a smooth chat experience.

✔️ Thinking Mode (Chain-of-Thought UI)

Shows a "Thinking..." animation using Streamlit's status component

Displays reasoning in a collapsible section after completion

Strips <think> tags and shows the clean final answer

✔️ Chat History

All previous messages are stored using st.session_state.

✔️ Local LLM Support

Fully powered by Ollama + DeepSeek-R1, so no API keys required.

✔️ Clean UI

Simple chat layout with a small DeepSeek logo.

🛠️ Tech Stack
Technology	Purpose
Python	Core backend
Streamlit	Real-time UI & chat interface
Ollama	Local LLM runtime
DeepSeek-R1	AI reasoning + response model
Regex	Parsing <think> tags
Base64	Embedding images into UI
📦 Installation
1. Clone the repository
git clone https://github.com/YOUR_USERNAME/Deepseek-thinking-ui.git
cd Deepseek-thinking-ui

2. Create & activate virtual environment
python -m venv venv
source venv/bin/activate  # Linux / macOS
venv\Scripts\activate     # Windows

3. Install dependencies
pip install -r requirements.txt

4. Install DeepSeek-R1 model (Ollama)
ollama pull deepseek-r1

5. Run the app
streamlit run app.py

📁 Project Structure
deepseek-thinking-ui/
│── app.py
│── requirements.txt
│── .gitignore
│── README.md
└── assets/
    └── deep-seek.png

🖼️ Preview (UI Description)

Chat-like interface

“Thinking...” status box appears during the reasoning phase

A collapsible section reveals the model’s thought process

Final answer is displayed normally beneath it

🙌 Credits

This project uses:

DeepSeek-R1 (via Ollama)

Streamlit for the frontend

Python for backend processing

⭐ Support & Contribution

Feel free to fork the repo, submit PRs, or open issues.
If you like this project, please ⭐ star the repository!
