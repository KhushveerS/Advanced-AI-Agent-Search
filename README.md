# Advanced AI Agent Search

A sophisticated multi-source research agent that combines web search, social media analysis, and AI synthesis to provide comprehensive answers to user queries. Built with LangGraph and Google Gemini.

## 🚀 Features

- **Multi-Source Intelligence**: Searches Google, Bing, and Reddit simultaneously
- **AI-Powered Analysis**: Uses Google Gemini 1.5 Flash for intelligent content analysis
- **Social Media Insights**: Extracts community discussions and real user experiences from Reddit
- **Parallel Processing**: Efficient workflow orchestration with LangGraph
- **Comprehensive Synthesis**: Combines insights from all sources into coherent answers

## 🏗️ Architecture

The agent uses a sophisticated workflow that:
1. Launches parallel searches across multiple platforms
2. Analyzes and filters relevant content using AI
3. Retrieves detailed discussions from selected sources
4. Synthesizes all findings into comprehensive answers

## 📋 Prerequisites

- Python 3.13+
- Google Gemini API key
- Bright Data API key (for web scraping and Reddit data)

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd advanced-ai-agent-search
   ```

2. **Install dependencies**
   ```bash
   pip install -e .
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key_here
   BRIGHTDATA_API_KEY=your_brightdata_api_key_here
   ```

## 🚀 Usage

Run the interactive chatbot:
```bash
python main.py
```

Example interaction:
```
Ask me anything: What are the latest developments in AI language models?
```

The agent will:
- Search Google, Bing, and Reddit for relevant information
- Analyze and filter the most valuable content
- Retrieve detailed discussions from selected Reddit posts
- Synthesize all findings into a comprehensive answer

## 🔧 Configuration

### Bright Data Setup
The agent uses Bright Data for web scraping and Reddit data collection. You'll need:
- A Bright Data account
- API key configured
- Appropriate datasets enabled

### Google Gemini
- Get your API key from [Google AI Studio](https://makersuite.google.com/app/apikey)
- The agent uses Gemini 1.5 Flash for analysis and synthesis

## 📁 Project Structure

```
├── main.py                 # Main orchestration and chatbot interface
├── prompts.py             # AI prompt templates and management
├── web_operations.py      # Web scraping and Reddit operations
├── snapshot_operations.py # Bright Data snapshot management
├── pyproject.toml         # Project dependencies and metadata
└── README.md             # This file
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Important Notes

- **API Costs**: This agent uses multiple paid APIs. Monitor your usage to avoid unexpected charges.
- **Rate Limits**: Be aware of rate limits for both Google Gemini and Bright Data APIs.
- **Data Privacy**: The agent processes user queries and web content. Ensure compliance with relevant privacy regulations.

## 🐛 Troubleshooting

### Common Issues

1. **Missing API Keys**: Ensure both `GOOGLE_API_KEY` and `BRIGHTDATA_API_KEY` are set in your `.env` file
2. **Dependency Issues**: Make sure you're using Python 3.13+ and have all dependencies installed
3. **Bright Data Errors**: Verify your Bright Data account is active and has sufficient credits

### Getting Help

If you encounter issues:
1. Check the error messages for specific API or configuration problems
2. Verify your API keys are valid and have sufficient permissions
3. Ensure all dependencies are properly installed
