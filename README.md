# Mind-or-Heart: AI Message Classifier

An intelligent AI system that automatically classifies user messages and routes them to either a logical ("mind") or emotional ("heart") response agent using LangGraph and Claude AI.

## 🧠💝 What It Does

This project creates a conversational AI that can:
- **Automatically classify** incoming messages as requiring either logical analysis or emotional support
- **Route messages** to specialized AI agents based on the classification
- **Provide appropriate responses** - either factual/logical or empathetic/emotional
- **Maintain conversation context** throughout the interaction

## 🏗️ Architecture

The system uses a **LangGraph workflow** with three main components:

1. **Message Classifier** - Analyzes user input and determines if it needs a "mind" or "heart" response
2. **Router** - Directs the message to the appropriate agent
3. **Specialized Agents**:
   - **Mind Agent**: Provides logical, factual, and analytical responses
   - **Heart Agent**: Offers emotional support and empathetic guidance

## 🚀 Features

- **Intelligent Classification**: Uses Claude AI to automatically categorize messages
- **Dual-Personality Responses**: Tailored responses based on message type
- **Conversation Memory**: Maintains context across multiple exchanges
- **Interactive Chat Interface**: Simple command-line chat experience
- **Visual Graph Representation**: Optional Mermaid diagram visualization

## 📋 Prerequisites

- Python 3.8+
- Anthropic API key (Claude AI)
- Required Python packages (see Installation)

## 🛠️ Installation

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd mind-or-heart
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables:**
   Create a `.env` file in the project root:
   ```env
   ANTHROPIC_API_KEY=your_api_key_here
   ```

## 🎯 Usage

### Basic Usage

Run the chat interface:
```bash
python main.py
```

### How It Works

1. **Send a message** - Type your question or statement
2. **Automatic classification** - The system determines if you need logical help or emotional support
3. **Specialized response** - Get a response from either the logical or emotional AI agent
4. **Continue chatting** - The system remembers your conversation context

### Example Interactions

**Logical/Informational Query:**
```
You: What are the benefits of exercise?
Assistant: Exercise provides numerous physical and mental health benefits including...
```

**Emotional Support Request:**
```
You: I'm feeling overwhelmed with work
Assistant: I understand that feeling overwhelmed can be really challenging...
```

## 🔧 Configuration

### Customizing Agents

You can modify the system prompts in the `mind_agent()` and `heart_agent()` functions to change how each agent responds.

### Changing the LLM

Update the `llm` initialization to use different models:
```python
llm = init_chat_model("your-preferred-model")
```

## 📁 Project Structure

```
mind-or-heart/
├── main.py          # Main application and graph definition
├── requirements.txt # Python dependencies
├── .env            # Environment variables (create this)
└── README.md       # This file
```

## 🧪 How the Classification Works

The system uses a structured output classifier that analyzes your message and determines:

- **"Mind" responses** for:
  - Factual questions
  - Information requests
  - Logical analysis needs
  - Practical problem-solving

- **"Heart" responses** for:
  - Emotional support requests
  - Personal problems
  - Feelings and emotions
  - Therapeutic conversations

## 🤝 Contributing

Feel free to submit issues, feature requests, or pull requests to improve the project!


## 🙏 Acknowledgments

- Built with [LangGraph](https://github.com/langchain-ai/langgraph) for workflow orchestration
- Powered by [Claude AI](https://www.anthropic.com/) for intelligent responses
- Uses [LangChain](https://github.com/langchain-ai/langchain) for AI model integration

---