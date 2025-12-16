# 🛍️ The Price is Right - Deal Hunting Agentic AI

An autonomous multi-agent AI framework that discovers online deals by leveraging a fine-tuned Llama LLM, Random Forest ensemble models, RAG pipeline with ChromaDB, and collaborative AI agents.

## 📋 Overview

This project implements an intelligent e-commerce deal hunting system that autonomously scans for products, estimates their market value, and identifies significant discounts. The system uses a sophisticated multi-agent architecture where specialized agents collaborate to discover and validate deals.

## ✨ Features

- **Multi-Agent Architecture**: Coordinated agents working together to scan, analyze, and communicate deals
- **Fine-tuned LLM**: Custom Llama model deployed on Modal for accurate price estimation
- **RAG Pipeline**: Retrieval-Augmented Generation using ChromaDB for product knowledge
- **Machine Learning Models**: Random Forest and Ensemble models for deal prediction
- **Real-time Monitoring**: Track discovered deals through an interactive Gradio interface
- **Persistent Memory**: Stores and recalls past deals for improved decision making
- **Automated Alerts**: Messaging agent notifies users of high-value opportunities

## 🏗️ Project Structure

```
E-commerce/
├── agents/                          # Agent implementations
│   ├── agent.py                     # Base agent class with logging
│   ├── planning_agent.py           # Orchestrates agent workflow
│   ├── scanner_agent.py            # Scans for products/deals
│   ├── messaging_agent.py          # Handles notifications
│   ├── specialist_agent.py         # Fine-tuned LLM wrapper
│   ├── random_forest_agent.py      # ML-based price prediction
│   ├── ensemble_agent.py           # Combines multiple models
│   ├── frontier_agent.py           # Uses frontier models (GPT)
│   ├── autonomous_planning_agent.py # Autonomous decision making
│   ├── deals.py                    # Deal data models
│   └── items.py                    # Product data models
│
├── notebooks/                       # Step-by-step tutorials
│   ├── 1_Modal_Setup_Llama.ipynb   # Modal deployment & LLM setup
│   ├── 2_ChromaDB_&_RAGwithGPT.ipynb # Vector DB and RAG
│   ├── 3_RandomForest_&_Ensemble_Model.ipynb # ML models
│   ├── 4_ScannerAgent_&_MessagingAgent.ipynb # Agent development
│   ├── 5_PlanningAgent.ipynb       # Agent orchestration
│   └── 6_User_Interface.ipynb      # Gradio UI development
│
├── deal_agent_framework.py          # Main framework orchestrator
├── price_is_right.py               # Main application entry point
├── llama.py                        # Llama model configuration
├── pricer_service.py               # Modal function-based service
├── pricer_service2.py              # Modal class-based service (optimized)
├── ensemble_model.pkl              # Trained ensemble model
├── random_forest_model.pkl         # Trained RF model
├── memory.json                     # Persistent agent memory
└── products_vectorstore/           # ChromaDB vector database
```

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Modal account (for LLM deployment)
- HuggingFace account (for model access)
- OpenAI API key (for RAG with GPT)
- Pushover account (for Push Notifications)

### Installation

> **Note**: Large model files (`*.pkl`, `train.pkl`, `test.pkl`) are not included in this repository due to GitHub size limits. You'll need to train the models by running the notebooks or download them separately.

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd E-commerce
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   
   Create a `.env` file with:
   ```
   OPENAI_API_KEY=your_openai_api_key
   HF_TOKEN=your_huggingface_token
   ```

4. **Configure Modal**
   ```bash
   modal setup
   ```

5. **Set Modal secrets**
   - Go to [modal.com](https://modal.com) dashboard
   - Create a new secret called `hf-secret`
   - Add your HuggingFace token

6. **Deploy the pricing service**
   ```bash
   modal deploy -m pricer_service2
   ```

## 📚 Learning Path

Follow the numbered notebooks in order to understand the system:

1. **Modal Setup & Llama** - Deploy fine-tuned LLM to Modal cloud
2. **ChromaDB & RAG** - Set up vector database and retrieval system
3. **Random Forest & Ensemble** - Train ML models for price prediction
4. **Scanner & Messaging Agents** - Build agents for discovery and alerts
5. **Planning Agent** - Orchestrate multi-agent collaboration
6. **User Interface** - Create interactive Gradio dashboard

## 🎯 Usage

### Running the Application

```bash
python price_is_right.py
```

Or using uv:
```bash
uv run price_is_right.py
```

### Using the Framework Programmatically

```python
from deal_agent_framework import DealAgentFramework

# Initialize framework
framework = DealAgentFramework()

# Run the agent system
opportunities = framework.run()

# View discovered deals
for opp in opportunities:
    print(f"Product: {opp.deal.product_description}")
    print(f"Price: ${opp.deal.price}")
    print(f"Estimated Value: ${opp.estimate}")
    print(f"Discount: ${opp.discount}")
    print(f"URL: {opp.deal.url}\n")
```

### Price Estimation with Specialist Agent

```python
from agents.specialist_agent import SpecialistAgent

agent = SpecialistAgent()
estimated_price = agent.price("iPad Pro 2nd generation")
print(f"Estimated price: ${estimated_price}")
```

## 🤖 Agent Architecture

### Agent Types

1. **Planning Agent**: Orchestrates the workflow, coordinates other agents
2. **Scanner Agent**: Searches for products and deals across sources
3. **Specialist Agent**: Uses fine-tuned Llama model for price estimation
4. **Random Forest Agent**: ML-based price prediction
5. **Ensemble Agent**: Combines predictions from multiple models
6. **Frontier Agent**: Leverages GPT models with RAG for context
7. **Messaging Agent**: Sends notifications for high-value deals
8. **Autonomous Planning Agent**: Makes independent decisions

### Agent Communication

All agents inherit from the base `Agent` class which provides:
- Color-coded logging for easy identification
- Standardized message passing
- Memory persistence

## 🧠 ML Models

### Random Forest Model
- Trained on historical product data
- Features: product attributes, category, description embeddings
- Predicts market price for products

### Ensemble Model
- Combines Random Forest, Specialist Agent, and Frontier Agent
- Weighted voting for robust predictions
- Reduces individual model bias

## 💾 Data Storage

### ChromaDB Vector Store
- Stores product embeddings
- Enables semantic search
- Powers RAG pipeline for context-aware responses

### Memory System
- Persists discovered opportunities in `memory.json`
- Prevents duplicate alerts
- Tracks agent performance over time

## 🎨 User Interface

Built with Gradio, the UI provides:
- Real-time deal monitoring
- Interactive table of opportunities
- Click-to-alert functionality
- Automatic refresh on new discoveries

## 🔧 Configuration

### Modal Services

**pricer_service.py** - Function Pattern
- Simple function-based approach
- Loads model on each call
- ~30-60s per request
- Best for: Testing

**pricer_service2.py** - Class Pattern (Recommended)
- Loads model once, keeps in memory
- Uses HuggingFace cache volume
- ~2s per request (after warm-up)
- Keep-warm configuration available
- Best for: Production

### Agent Framework Settings

Edit `deal_agent_framework.py`:
- `DB`: ChromaDB database path
- `MEMORY_FILENAME`: Persistent memory file
- `CATEGORIES`: Product categories to monitor

## 📊 Performance

- **Cold Start**: 30-60 seconds (first request)
- **Warm Requests**: 2-5 seconds
- **Deal Discovery Rate**: Varies by product availability
- **Accuracy**: Ensemble model provides 85%+ price estimation accuracy

## 🔐 Security

- All API keys stored in `.env` file (not committed)
- Modal secrets for cloud deployment
- No hardcoded credentials

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Additional e-commerce sources for scanner agent
- Enhanced ML models with more features
- Mobile-responsive UI
- REST API endpoints
- Multi-language support


## 🙏 Acknowledgments

- Modal for serverless infrastructure
- HuggingFace for model hosting
- ChromaDB for vector storage
- OpenAI for frontier model access
- Gradio for UI framework

## 📧 Contact

For questions or issues, please open an issue in the repository.

---

**Note**: This is an AI research project demonstrating multi-agent collaboration and LLM deployment. Ensure compliance with website terms of service when scraping product data.

