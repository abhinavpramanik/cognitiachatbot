# AI Chatbot

A powerful and intelligent AI Chatbot application built with modern web technologies. This project leverages the latest AI models to provide interactive and context-aware conversational experiences.

> **🚀 Live Deployment:** [cognitiachatbot.vercel.app](https://cognitiachatbot.vercel.app/)

---

## 📖 Project Overview

This AI Chatbot is a full-stack web application designed to offer seamless conversations with advanced AI models. It features robust authentication, chat history persistence, and real-time streaming of AI responses. The interface is optimized for both user experience and performance, featuring markdown rendering and syntax highlighting for code snippets.

## ✨ Features

- **Advanced AI Integration:** Integrates with `@google/genai` (Google Gemini) and `openai` (OpenAI) to deliver high-quality, intelligent responses.
- **Authentication & Security:** Secure user authentication managed by **Clerk**, including webhook synchronization (`svix`).
- **Chat Persistence:** Chat sessions and message history are securely stored in a MongoDB database using **Mongoose**.
- **Rich Text & Code Support:** Renders AI responses in markdown format using `react-markdown` and provides syntax highlighting for code blocks via `prismjs`.
- **Modern UI/UX:** A clean, responsive design built with **Tailwind CSS v4**, featuring specialized components like `Sidebar`, `Message`, `Promtbox`, and `ChatLabel`.
- **Toast Notifications:** Real-time feedback and notifications using `react-hot-toast`.

## 🛠 Tech Stack

- **Framework:** Next.js 15 (App Router)
- **Library:** React 19
- **Styling:** Tailwind CSS v4
- **Authentication:** Clerk
- **Database:** MongoDB & Mongoose
- **AI APIs:** Google Gemini API, OpenAI API
- **Markdown & Syntax:** `react-markdown`, `prismjs`
- **HTTP Client:** Axios
- **Notifications:** React Hot Toast
- **Webhooks:** Svix

---

## 🏗 Implementation Details

The project relies on a modular, component-driven architecture using the Next.js App Router:

- **App Router (`app/`):** Utilizes the `app` directory for core routing (`page.jsx`, `layout.js`).
- **API Routes (`app/api/`):** 
  - `api/chat`: Handles requests to the AI models and manages the conversation flow.
  - `api/clerk`: A webhook endpoint (using `svix`) to sync Clerk user authentication events with the local database.
- **Components (`components/`):**
  - `Promtbox.jsx`: The input area where users type and submit their prompts.
  - `Message.jsx`: Renders individual chat messages, safely formatting markdown and code.
  - `Sidebar.jsx`: Manages navigation and displays past chat sessions.
  - `ChatLabel.jsx`: Displays the header or labeling for individual chat threads.
- **Data Modeling (`models/`):** Defines the Mongoose schemas used for storing users and chat records in MongoDB.

---

## 🚀 Getting Started

Follow these instructions to run the AI Chatbot locally on your machine.

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) (v18+) installed. You will also need accounts for Clerk, MongoDB, and your chosen AI providers (Google/OpenAI).

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/abhinavpramanik/cognitiachatbot.git
   cd cognitiachatbot
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root of the project and add the necessary API keys and URIs. You will likely need:
   ```env
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   CLERK_SECRET_KEY=your_clerk_secret_key
   CLERK_WEBHOOK_SECRET=your_clerk_webhook_secret
   MONGODB_URI=your_mongodb_connection_string
   OPENAI_API_KEY=your_openai_api_key
   GEMINI_API_KEY=your_gemini_api_key
   ```

4. Run the development server (uses Turbopack):
   ```bash
   npm run dev
   ```

5. Open your browser and navigate to [http://localhost:3000](http://localhost:3000) to start chatting!

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
