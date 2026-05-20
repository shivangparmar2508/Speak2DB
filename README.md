# Speak2DB – Voice to SQL using Gemini + Streamlit

**Speak2DB** lets you ask questions in plain English or voice and get real-time SQL results from an SQLite database — powered by **Google Gemini API** and displayed through a **Streamlit** interface.

---

## Tech Stack

- **Language:** Python
- **Database:** SQLite
- **AI Model:** Google Gemini 2.0 Flash
- **Frontend:** Streamlit
- **Voice Input:** `streamlit-webrtc` + `SpeechRecognition`
- **Text-to-Speech:** `gTTS`
- **Charts:** Plotly, Matplotlib

---

## Features

- Ask questions by voice or text
- Gemini generates accurate SQL queries from your schema
- Results displayed as tables and interactive charts (bar, line, pie, area, histogram)
- Spoken summary of query results via gTTS
- Conversation history (last 5 interactions)

---

## Dataset

Three pre-loaded tables in `sales_database.db`:

| Table | Columns |
|---|---|
| `CustomerTable` | Customer_ID, First_Name, Last_Name, Email, Phone, Address, City, State, Registration_Date |
| `SalesTable` | Sale_ID, Customer_ID, Product_ID, Product_Name, Category, Quantity, Unit_Price, Discount, Sale_Date |
| `TransactionLog` | Transaction_ID, Customer_ID, Transaction_Date, Transaction_Type, Amount, Payment_Mode, Status, Channel, Merchant_ID |

---

## Setup

```bash
git clone https://github.com/shivnagparmar2508/speak2db.git
cd speak2db

# Add your Gemini API key
cp .env.example .env
# Edit .env and set GOOGLE_API_KEY=your_key_here

# Create and activate virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# Install Python dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
```

> The SQLite database is already included (`sales_database.db`).  
> Optionally re-initialize it with `python sql.py` if you have the source CSVs.

---

## System Dependencies

For voice input/output features, install these system packages:

| OS | Command |
|---|---|
| Ubuntu/Debian | `sudo apt-get install portaudio19-dev ffmpeg espeak` |
| macOS | `brew install portaudio ffmpeg espeak` |
| Windows | Install [PortAudio](http://www.portaudio.com/), [FFmpeg](https://ffmpeg.org/download.html) manually |

---

## Environment Variables

Copy `.env.example` to `.env` and fill in:

```
GOOGLE_API_KEY=your_google_gemini_api_key_here
```

Get a free API key at [Google AI Studio](https://aistudio.google.com/app/apikey).
