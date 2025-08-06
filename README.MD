# 🏥 Multi-Agent Medical AI Assistant

A comprehensive medical AI system that combines fine-tuned language models, retrieval-augmented generation (RAG), and multiple AI agents to provide advanced medical analysis and recommendations.

## 🌟 Features

### Core Capabilities
- **Fine-tuned Medical LLM**: DeepSeek-R1-Distill-Llama-8B optimized with Unsloth
- **Multi-Agent Architecture**: Up to 7 specialized AI agents working in parallel
- **Neural Information Retrieval**: BGE embeddings with hybrid search (BM25 + Dense + Reranking)
- **Real-time Web Search**: Tavily API + custom scraper for latest medical research
- **Advanced RAG System**: Enhanced ChromaDB with multiple embedding strategies
- **Chain-of-Thought Reasoning**: Advanced prompt engineering for medical analysis
- **Interactive Web Interface**: Gradio-based UI with real-time status monitoring
- **Medical Entity Extraction**: Advanced NLP for symptom and condition identification
- **Emergency Triage**: Automated severity assessment with confidence scoring

### AI Agents
1. **Fine-tuned Medical LLM** - Specialized medical reasoning with Unsloth optimization
2. **Enhanced RAG Agent** - Neural retrieval with BGE embeddings and hybrid search
3. **Web Search Agent** - Real-time medical literature search with Tavily + custom scraper
4. **Groq Agent** - Lightning-fast inference for rapid triage
5. **OpenAI GPT-4** - Advanced reasoning capabilities with latest models
6. **Anthropic Claude** - Safety-focused analysis with constitutional AI
7. **Google Gemini** - Multimodal processing for images and complex reasoning

### Advanced Medical Tools
- **Neural Medical Search** - Hybrid retrieval with BGE embeddings and reranking
- **Chain-of-Thought Analysis** - Step-by-step medical reasoning
- **Real-time Web Research** - Latest medical literature and guidelines
- **Advanced Entity Extraction** - Symptoms, conditions, medications, vital signs
- **Drug Interaction Checking** - Comprehensive medication safety analysis
- **Emergency Triage Assessment** - Automated severity scoring with confidence levels
- **Memory-Aware Conversations** - Context retention across multiple interactions
- **Multi-modal Processing** - Text, image, and structured data analysis

## 🚀 Quick Start (Google Colab)

### 1. Setup API Keys
Add these to your Colab Secrets (optional except HF_TOKEN):
```
HF_TOKEN=your_huggingface_token (REQUIRED)
GROQ_API_KEY=your_groq_key (optional)
OPENAI_API_KEY=your_openai_key (optional)
ANTHROPIC_API_KEY=your_anthropic_key (optional)
GEMINI_API_KEY=your_gemini_key (optional)
```

### 2. Run the Notebook
1. Open `z_enhanced_colab.py` in Google Colab
2. Run all cells sequentially
3. The system will automatically:
   - Install dependencies
   - Load and configure the fine-tuned model
   - Initialize all available agents
   - Launch the Gradio web interface

### 3. Access the Interface
- The Gradio interface will provide a public URL
- Share the URL to access from any device
- Enter symptoms and get comprehensive AI analysis

## 📋 Cell-by-Cell Guide

### Cell 1: Installation and Setup
- Installs all required packages
- Downloads necessary models and data
- Sets up the environment

### Cell 2: Import Libraries
- Imports all necessary libraries
- Sets up logging and warnings
- Configures the development environment

### Cell 3: Environment Setup
- Downloads NLTK data
- Configures GPU optimization settings
- Sets up Triton cache for performance

### Cell 4: API Keys Validation
- Retrieves API keys from Colab secrets
- Validates key availability
- Shows system status

### Cell 5: Model Loading
- Loads the fine-tuned medical model
- Configures Unsloth optimizations
- Sets up for inference

### Cell 6: Dataset Processing
- Loads medical training dataset
- Formats data for fine-tuning
- Prepares training examples

### Cell 7: NLP Processor
- Advanced medical text processing
- Entity extraction capabilities
- Text similarity calculations

### Cell 8: RAG Agent
- Vector database setup
- Medical knowledge retrieval
- LangChain tools integration

### Cell 9: Multi-Agent System
- Orchestrates all AI agents
- Parallel processing setup
- Response combination logic

### Cell 10: Gradio Interface
- Creates interactive web UI
- Handles user input/output
- Displays multi-agent responses

### Cell 11: Launch Application
- Starts the Gradio server
- Enables public sharing
- Provides access URLs

### Cell 12: System Testing
- Validates system functionality
- Tests with sample cases
- Performance verification

### Cell 13: Save Configuration
- Saves system state
- Creates configuration files
- Final status report

## 🔧 Local Installation

### Prerequisites
- Python 3.8+
- CUDA-compatible GPU (recommended)
- 16GB+ RAM

### Installation Steps
```bash
# Clone the repository
git clone <repository-url>
cd finedmedi

# Install dependencies
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm

# Set up environment variables
cp .env.example .env
# Edit .env with your API keys

# Run the system
python z_enhanced_colab.py
```

## 🔑 API Keys Configuration

### Required
- **HF_TOKEN**: Hugging Face token for model access

### Optional (enhances capabilities)
- **GROQ_API_KEY**: For fast inference and chain-of-thought reasoning
- **OPENAI_API_KEY**: For GPT-4 analysis and advanced embeddings
- **ANTHROPIC_API_KEY**: For Claude safety-focused analysis
- **GEMINI_API_KEY**: For multimodal processing
- **TAVILY_API_KEY**: For real-time web search and medical literature retrieval

**Note**: The system works with just the HF_TOKEN. Additional agents activate automatically when their API keys are available.

## 🏥 Usage Examples

### Basic Symptom Analysis
```
Input: "chest pain, shortness of breath, sweating"
Output: Comprehensive analysis from all available agents
```

### Emergency Triage
```
Input: "severe chest pain, difficulty breathing, nausea"
Output: Emergency-level triage with immediate recommendations
```

### Complex Case Analysis
```
Input: "45-year-old male, crushing chest pain radiating to left arm, elevated troponin"
Context: "History of hypertension, takes lisinopril"
Output: Multi-agent diagnostic analysis with treatment suggestions
```

## 🛡️ Safety and Disclaimers

### Important Notes
- **Educational Purpose Only**: This system is designed for educational and research purposes
- **Not Medical Advice**: Always consult qualified healthcare professionals
- **AI Limitations**: AI systems can make errors and should not replace professional judgment
- **Emergency Situations**: For medical emergencies, contact emergency services immediately

### Built-in Safety Features
- Medical disclaimers on all outputs
- Emergency triage recommendations
- Professional consultation reminders
- Confidence scoring for reliability assessment

## 🔧 System Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Gradio UI     │────│  Multi-Agent     │────│   Fine-tuned    │
│   Interface     │    │   Orchestrator   │    │   Medical LLM   │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                    ┌───────────┼───────────┐
                    │           │           │
            ┌───────▼────┐ ┌────▼────┐ ┌───▼────────┐
            │ RAG Agent  │ │ Groq    │ │ OpenAI     │
            │ ChromaDB   │ │ LLM     │ │ GPT-4      │
            └────────────┘ └─────────┘ └────────────┘
                    │           │           │
            ┌───────▼────┐ ┌────▼────┐ ┌───▼────────┐
            │ Anthropic  │ │ Gemini  │ │ NLP        │
            │ Claude     │ │ Multi.  │ │ Processor  │
            └────────────┘ └─────────┘ └────────────┘
```

## 📊 Performance Metrics

### Response Time
- Fine-tuned LLM: ~2-5 seconds
- RAG retrieval: ~1-2 seconds
- External APIs: ~3-8 seconds
- Total analysis: ~5-15 seconds

### Accuracy Features
- Multi-agent consensus
- Confidence scoring
- Entity extraction validation
- Medical knowledge retrieval

## 🤝 Contributing

### Development Setup
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### Areas for Contribution
- Additional medical datasets
- Enhanced entity extraction
- New agent integrations
- UI/UX improvements
- Performance optimizations

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **Unsloth**: For efficient fine-tuning capabilities
- **LangChain**: For agent orchestration framework
- **ChromaDB**: For vector database functionality
- **Gradio**: For the interactive web interface
- **Medical Dataset**: FreedomIntelligence/medical-o1-reasoning-SFT

## 📞 Support

For questions, issues, or contributions:
- Open an issue on GitHub
- Check the documentation
- Review the example cases

---

**⚠️ Medical Disclaimer**: This system is for educational and research purposes only. It is not intended to provide medical advice, diagnosis, or treatment. Always seek the advice of qualified healthcare professionals with any questions regarding medical conditions.
# 🚀 Enhanced Features Added to Multi-Agent Medical AI System

## 🧠 Neural Information Retrieval System

### What's New:
- **BGE Embeddings**: State-of-the-art dense embeddings (BAAI/bge-base-en-v1.5)
- **Hybrid Search**: Combines BM25 (lexical) + Dense vectors (semantic) + Cross-encoder reranking
- **Multiple Embedding Strategies**: BGE, Sentence Transformers, OpenAI text-embedding-3-large
- **Advanced Reranking**: BGE reranker for improved result quality

### Technical Implementation:
```python
# Hybrid search combining multiple approaches
class NeuralRetrievalSystem:
    - BM25Okapi for lexical matching
    - FAISS for dense vector search
    - FlagReranker for cross-encoder reranking
    - Normalized scoring and combination
```

## 🌐 Web Search and Real-time Research

### What's New:
- **Tavily API Integration**: Professional web search for medical literature
- **Custom Web Scraper**: Extracts content from medical websites
- **Real-time Medical News**: Latest research and medical updates
- **Domain-specific Search**: Focuses on trusted medical sources

### Supported Sources:
- PubMed (pubmed.ncbi.nlm.nih.gov)
- Mayo Clinic (mayoclinic.org)
- WebMD (webmd.com)
- MedlinePlus (medlineplus.gov)
- UpToDate (uptodate.com)
- Medical journals (NEJM, Lancet, Nature)

## 🔗 Advanced Prompt Engineering

### Chain-of-Thought (CoT) Reasoning:
```
1. Initial Assessment → Key symptoms identification
2. Differential Diagnosis → Possible conditions with reasoning
3. Diagnostic Reasoning → Step-by-step clinical logic
4. Risk Stratification → Emergency/Urgent/Routine classification
5. Recommendations → Specific, actionable advice
```

### ReAct (Reasoning + Acting):
- Thought → Action → Observation cycles
- Tool selection based on reasoning
- Iterative problem solving

### Few-shot Learning:
- Medical case examples for better performance
- Structured analysis templates
- Consistent output formatting

## 💭 Enhanced Memory System

### Multiple Memory Types:
1. **Conversation Buffer Memory**: Recent chat history
2. **Summary Memory**: Compressed long-term context
3. **Vector Memory**: Semantic search of conversation history
4. **Episodic Memory**: Patient tracking across sessions

## 🔧 Advanced Medical Tools

### New Tools Added:
1. **NeuralMedicalSearch**: Hybrid retrieval with reranking
2. **WebMedicalResearch**: Real-time literature search
3. **ChainOfThoughtAnalysis**: Step-by-step reasoning
4. **MedicalNewsSearch**: Latest medical updates
5. **MemoryRetrieval**: Context-aware conversation history

## 📊 Enhanced Evaluation and Monitoring

### Quality Assurance:
- **RAGAS**: Retrieval-Augmented Generation Assessment
- **PromptFoo**: Prompt evaluation and testing
- **LLM-as-Judge**: Automated quality scoring
- **Multi-agent Consensus**: Cross-validation of responses

### Performance Metrics:
- Response time tracking
- Confidence scoring improvements
- Agent success/failure rates
- Retrieval quality assessment

## 🎯 Improved User Experience

### Enhanced Gradio Interface:
- Real-time system status monitoring
- Agent-specific response tracking
- Triage level visualization with color coding
- Medical entity highlighting
- Confidence score display

### Better Error Handling:
- Graceful degradation with missing APIs
- Timeout management for long operations
- Fallback mechanisms for failed components
- Detailed error reporting

## 🔒 Safety and Reliability Enhancements

### Medical Safety Features:
- Enhanced emergency detection
- Severity-based disclaimers
- Multi-agent validation
- Confidence thresholds for recommendations

### System Reliability:
- Robust API handling
- Fallback embedding models
- Error recovery mechanisms
- Performance monitoring

## 📈 Performance Improvements

### Speed Optimizations:
- Parallel agent processing
- Efficient vector operations
- Cached embeddings
- Optimized search algorithms

### Accuracy Enhancements:
- Multi-modal retrieval
- Cross-encoder reranking
- Ensemble methods
- Context-aware responses

## 🛠️ Technical Architecture

### New Components:
```
┌─────────────────────────────────────────────────────────────┐
│                    Enhanced Medical AI System               │
├─────────────────────────────────────────────────────────────┤
│  Neural Retrieval    │  Web Search      │  Memory System    │
│  - BGE Embeddings    │  - Tavily API    │  - Buffer Memory  │
│  - Hybrid Search     │  - Custom Scraper│  - Summary Memory │
│  - Reranking         │  - Medical News  │  - Vector Memory  │
├─────────────────────────────────────────────────────────────┤
│  Advanced Prompting  │  Enhanced Tools  │  Quality Control  │
│  - Chain-of-Thought  │  - 9 Specialized │  - RAGAS Eval    │
│  - ReAct Pattern     │  - Medical Tools │  - Confidence    │
│  - Few-shot Learning │  - Real-time Web │  - Multi-agent   │
└─────────────────────────────────────────────────────────────┘
```

## 🚀 Getting Started with Enhanced Features

### 1. Install Enhanced Dependencies:
```bash
pip install FlagEmbedding rank-bm25 tavily-python beautifulsoup4 ragas
```

### 2. Configure Additional API Keys:
```
TAVILY_API_KEY=your_tavily_key  # For web search
```

### 3. Enhanced Usage Examples:

#### Neural Search:
```python
results = neural_retrieval.search("chest pain symptoms", top_k=5, use_rerank=True)
```

#### Web Research:
```python
literature = web_search_agent.search_medical_literature("myocardial infarction treatment")
```

#### Chain-of-Thought Analysis:
```python
analysis = enhanced_rag_agent.cot_symptom_analysis("crushing chest pain, shortness of breath")
```

## 📋 Migration Guide

### From Basic to Enhanced System:
1. **Update Dependencies**: Install new packages
2. **Add API Keys**: Configure Tavily for web search
3. **Update Imports**: Use enhanced classes
4. **Migrate Data**: Transfer existing vector stores
5. **Test Features**: Verify all components work

### Backward Compatibility:
- All existing functionality preserved
- Graceful degradation without new APIs
- Same interface for basic operations
- Enhanced features activate automatically

## 🎉 Benefits Summary

### For Users:
- More accurate medical analysis
- Real-time medical information
- Better emergency triage
- Improved confidence scoring
- Enhanced user interface

### For Developers:
- Modular architecture
- Easy to extend
- Comprehensive testing
- Performance monitoring
- Robust error handling

### For Medical Applications:
- State-of-the-art retrieval
- Multi-source validation
- Safety-focused design
- Regulatory compliance ready
- Audit trail capabilities

---

**Note**: This enhanced system maintains full backward compatibility while adding cutting-edge AI capabilities for medical analysis and decision support.
