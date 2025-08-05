🤖 Google Gemini Bot (n8n Workflow)
This project is an AI-powered WhatsApp chatbot that integrates Google Gemini (PaLM) via LangChain in n8n. The bot receives messages on WhatsApp, processes them using Gemini, maintains memory with MongoDB, and responds intelligently — all automated end-to-end.

📌 Features
🟢 WhatsApp Integration – Auto-receives and sends messages using WhatsApp API

🧠 LangChain Agent – Handles intelligent conversations and chains tools

💬 Google Gemini LLM – Uses Google's Gemini model for generating responses

🧾 Memory Support – Retains context using MongoDB chat memory

🧩 Chunk Handler – Automatically splits long Gemini responses to fit WhatsApp limits

🔄 Fully Automated Flow – No manual intervention needed

🛠️ Tech Stack
Component	Technology
Automation Engine	n8n
LLM	Google Gemini (via LangChain)
Messaging Platform	WhatsApp (via Meta API)
Memory Storage	MongoDB
Logic Scripting	JavaScript (n8n Code Node)

🔁 Workflow Structure
WhatsApp Trigger

Listens for incoming WhatsApp messages.

LangChain AI Agent

Parses message and invokes Gemini via LangChain.

Google Gemini Chat Model

Generates a context-aware response using Gemini LLM.

MongoDB Memory

Maintains chat history for better context retention.

Code Node

Splits long Gemini responses into 4096-character chunks for WhatsApp compatibility.

Send Message

Sends the response(s) back to the user via WhatsApp.

⚙️ Setup Instructions
Clone this project or import JSON into your n8n instance

Connect all necessary credentials:

WhatsApp API (Meta)

Google Gemini (PaLM) API

MongoDB

Configure WhatsApp webhook properly via Meta developer console.

Start the workflow in your n8n dashboard.

🔐 Required Credentials
WhatsApp OAuth – For trigger and sending messages

Google Gemini API Key – For LLM processing via LangChain

MongoDB – For persistent memory across sessions

🧪 Example Use Case
User: “What is Quantum Computing?”
Bot: (Uses Gemini to explain with context, and continues follow-up conversations maintaining memory)

📂 File Details
This repo contains:

Google Gemini Bot.json – Main n8n workflow definition to import

README.md – Project documentation (you're reading it!)

🙌 Credits
Built using:

n8n

LangChain

Google Gemini

MongoDB

Meta WhatsApp Cloud API
