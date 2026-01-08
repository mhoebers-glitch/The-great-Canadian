
# 🍁 The Great Canadian Grammar Expedition

A collaborative, AI-powered board game designed for English as a Second Language (ESL) students at the A2 level (approximately 12 years old). Students work together as a team of explorers to travel from the Maritimes to the Arctic, solving grammar challenges and collecting Maple Leaves along the way.

![Game Preview](https://images.unsplash.com/photo-1506744038136-46273834b3fb?auto=format&fit=crop&q=80&w=1000)

## 🎮 Features

- **Collaborative Gameplay**: Supports 1-4 students working toward a shared team score.
- **Dynamic AI Content**: Uses the **Google Gemini API** to generate contextually relevant grammar questions and beautiful region-specific visual "postcards."
- **Canadian Geography**: Journey through 5 distinct regions:
  - The Maritimes 🌊
  - The Great Lakes 🚤
  - The Prairies 🌾
  - The Rockies 🏔️
  - The Arctic ❄️
- **Character Selection**: Choose from 6 unique Canadian animal avatars (Buddy the Beaver, Monty the Moose, etc.).
- **Interactive Board**: A responsive, visually attractive game board with smooth animations and hiking sound effects.
- **Grammar Topics**: Focuses on A2 essentials: Question Tags, Present Simple vs. Continuous, Quantifiers, and Comparisons.

## 🛠️ Tech Stack

- **Frontend**: React (v19)
- **Styling**: Tailwind CSS
- **AI Engine**: Google Gemini API (`@google/genai`)
- **Icons/Fonts**: Google Fonts (Outfit), Emojis
- **Runtime**: ES6 Modules via esm.sh

## 🚀 Getting Started

### Prerequisites

To run this application locally, you need a Google Gemini API Key.

1.  Obtain an API key from the [Google AI Studio](https://aistudio.google.com/).
2.  Set the key in your environment variables as `API_KEY`.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/canadian-grammar-expedition.git
    cd canadian-grammar-expedition
    ```

2.  Serve the files using a local development server (e.g., Live Server in VS Code or a simple Python server):
    ```bash
    python -m http.server 8000
    ```

3.  Open `http://localhost:8000` in your browser.

## 📝 Educational Goals

This game is designed to turn repetitive grammar practice into an exciting adventure. By providing immediate feedback and visual rewards (Maple Leaves), students are encouraged to learn from mistakes and celebrate progress together.

## 📜 License

This project is licensed under the MIT License.

---
*Created for the love of learning and the beauty of the Great North.*
