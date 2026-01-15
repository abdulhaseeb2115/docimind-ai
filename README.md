# DocuMind AI

<div align="center">

**Intelligent PDF Document Interaction Platform**

Ask questions. Get answers. Powered by your PDFs.

[![Next.js](https://img.shields.io/badge/Next.js-15.4-black)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104-green)](https://fastapi.tiangolo.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-orange)](https://openai.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)](https://www.typescriptlang.org/)
[![Python](https://img.shields.io/badge/Python-3.8+-blue)](https://www.python.org/)

</div>

---

![DocuMind AI Hero](./hero-image.png)

## 📖 About DocuMind AI

DocuMind AI is an intelligent document interaction platform that transforms your PDFs into interactive knowledge bases. Built with cutting-edge Retrieval-Augmented Generation (RAG) technology, it enables users to ask natural language questions and receive accurate, context-aware answers instantly from their uploaded documents.

### What Makes DocuMind AI Special?

- **🤖 Advanced AI Technology**: Powered by OpenAI's GPT models and LangChain's RAG pipeline for intelligent document understanding
- **⚡ Lightning Fast**: Get instant responses with optimized vector search and efficient processing
- **🔒 Privacy First**: Session-based architecture ensures your data is temporary and never stored permanently
- **🎨 Modern UI/UX**: Beautiful, responsive interface with smooth animations and intuitive design
- **📄 Universal PDF Support**: Process any PDF document, from research papers to business reports
- **💬 Natural Conversations**: Ask questions in plain English and get contextual answers
- **🆓 No Account Required**: Start using immediately without any sign-ups or subscriptions

### How It Works

1. **Upload**: Simply drag and drop or select your PDF document
2. **Process**: Advanced AI extracts and indexes the content using vector embeddings
3. **Chat**: Ask questions and receive accurate answers based on your document's content
4. **Session-Based**: All data is temporary and automatically cleaned up after the session expires

## 🏗️ Architecture

DocuMind AI follows a modern microservices architecture with separate frontend and backend repositories:

### Frontend (Client)
- **Framework**: Next.js 15.4 with App Router
- **Language**: TypeScript
- **Styling**: Tailwind CSS 4
- **State Management**: React Hooks + Session Storage
- **HTTP Client**: Axios

### Backend (Server)
- **Framework**: FastAPI
- **Language**: Python 3.8+
- **AI/ML**: LangChain, OpenAI GPT-4, FAISS
- **PDF Processing**: PyPDF2
- **Server**: Uvicorn

## 🔗 Related Repositories

- **[Frontend Repository](https://github.com/abdulhaseeb2115/documind-ai-client)** - Next.js frontend application
- **[Backend Repository](https://github.com/abdulhaseeb2115/documind-ai-api)** - FastAPI backend server

## 📚 Detailed Documentation

- **[Backend Documentation](https://github.com/abdulhaseeb2115/documind-ai-api/blob/main/README.md)** - Complete server setup, API documentation, and configuration guide
- **[Frontend Documentation](https://github.com/abdulhaseeb2115/documind-ai-client/blob/main/README.md)** - Frontend setup, components, and development guide

## 🛠️ Tech Stack

### Frontend Technologies
- **Next.js 15.4** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS 4** - Utility-first CSS framework
- **Axios** - HTTP client
- **Inter & Space Grotesk** - Modern typography

### Backend Technologies
- **FastAPI** - High-performance Python web framework
- **LangChain** - LLM application framework
- **OpenAI GPT-4** - Language model for Q&A
- **FAISS** - Vector similarity search
- **PyPDF2** - PDF text extraction
- **Uvicorn** - ASGI server

## 🎨 Features

### Core Features

- ✅ PDF document upload with drag & drop
- ✅ Intelligent text extraction and processing
- ✅ Vector-based semantic search
- ✅ Natural language question answering
- ✅ Session-based chat interface
- ✅ Real-time message streaming
- ✅ User avatar generation
- ✅ Responsive design for all devices

### UI/UX Features

- ✅ Modern, colorful design with tech-inspired palette
- ✅ Smooth animations and transitions
- ✅ Animated particle backgrounds
- ✅ Gradient color effects
- ✅ Dark/light theme support
- ✅ Intuitive navigation
- ✅ Loading states and error handling

## 📁 Project Structure

```
documind-ai/
├── client/                 # Next.js frontend application
│   ├── public/            # Static assets (images, logos)
│   ├── src/
│   │   ├── app/          # Next.js app router pages
│   │   └── components/   # React components
│   ├── package.json
│   └── README.md         # Frontend documentation
│
├── server/               # FastAPI backend application
│   ├── app/
│   │   ├── main.py      # FastAPI app entry point
│   │   ├── routes/      # API routes
│   │   ├── services/    # Business logic
│   │   ├── models/      # Data models
│   │   ├── store/       # Session storage
│   │   └── utils/       # Utility functions
│   ├── requirements.txt
│   └── README.md        # Backend documentation
│
└── README.md            # This file
```

## 🔒 Security

- ✅ API keys stored in environment variables
- ✅ `.env` files excluded from version control
- ✅ Session-based temporary data storage
- ✅ CORS configured for security
- ✅ No permanent user data storage

See individual README files for detailed instructions.

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/) and [FastAPI](https://fastapi.tiangolo.com/)
- Powered by [OpenAI](https://openai.com/) GPT-4
- UI inspired by modern AI SaaS products
- Vector search powered by [FAISS](https://github.com/facebookresearch/faiss)

## 📧 Support

For questions or support:
- Open an issue on GitHub
- Check the detailed documentation in [Server README](https://github.com/abdulhaseeb2115/documind-ai-api/blob/main/README.md) and [Client README](https://github.com/abdulhaseeb2115/documind-ai-client/blob/main/README.md)

## 🌟 Star History

If you find this project useful, please consider giving it a star ⭐

---

<div align="center">

**Made with ❤️ by Abdul Haseeb**

</div>
