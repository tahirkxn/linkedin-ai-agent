# Getting Started with LinkedIn AI Agent

## 🚀 Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/tahirkxn/linkedin-ai-agent.git
cd linkedin-ai-agent
```

### 2. Set Up Python Environment
```bash
# Create virtual environment
python -m venv venv

# Activate it
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure API Keys
```bash
# Copy the example env file
cp .env.example .env

# Edit .env and add your OpenAI API key
# OPENAI_API_KEY=sk-... (your actual key)
```

### 5. Test the Agent
```bash
python main.py
```

You should see examples of:
- Generated LinkedIn posts
- Post ideas for a niche
- Generated comments

## 📚 Key Features

### 1. Generate Posts
```python
from agent import LinkedInContentAgent

agent = LinkedInContentAgent()
post = agent.generate_post(
    topic="AI and automation",
    tone="professional"
)
print(post["post"])
```

### 2. Generate Post Ideas
```python
ideas = agent.generate_post_ideas(
    niche="Software Engineering",
    count=5
)
print(ideas["ideas"])
```

### 3. Generate Comments
```python
comment = agent.generate_comment(
    post_content="Your post here",
    tone="professional"
)
print(comment["comment"])
```

## 🔧 Configuration

Edit `.env` to customize:

```env
# Model to use
AGENT_MODEL=gpt-4

# Default writing tone
AGENT_TONE=professional

# Max posts per day
MAX_POSTS_PER_DAY=3

# LinkedIn credentials (for future integration)
LINKEDIN_ACCESS_TOKEN=...
```

## 📦 Available Tones

- `professional` - Formal, business-appropriate
- `casual` - Friendly, conversational
- `inspirational` - Motivational, thought-leadership
- `educational` - Informative, tutorial-style

## 🧪 Running Tests

```bash
python -m pytest tests/
```

Or with unittest:
```bash
python -m unittest discover tests/
```

## 🎯 Next Steps

1. **Generate your first post:**
   ```bash
   python main.py
   ```

2. **Customize topics:** Edit `main.py` to generate posts for your industry

3. **Integrate with LinkedIn:** Implement the LinkedIn API connector (placeholder ready in `agent/linkedin_connector.py`)

4. **Set up automation:** Use GitHub Actions to run the agent daily and post to LinkedIn

## 📝 Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `OPENAI_API_KEY` | Your OpenAI API key | Yes |
| `AGENT_MODEL` | GPT model to use (default: gpt-4) | No |
| `AGENT_TONE` | Default writing tone | No |
| `LINKEDIN_ACCESS_TOKEN` | LinkedIn API token (future) | No |

## 🐛 Troubleshooting

### "OPENAI_API_KEY environment variable is not set"
- Make sure `.env` file exists in the project root
- Verify you added your actual API key
- Run `source venv/bin/activate` to reload environment

### Import errors
- Reinstall dependencies: `pip install -r requirements.txt`
- Make sure you're in the virtual environment

### Rate limiting
- OpenAI has rate limits. Add delays between requests if needed:
  ```python
  import time
  time.sleep(2)  # Wait 2 seconds
  ```

## 📖 Learn More

- [OpenAI API Documentation](https://platform.openai.com/docs)
- [LinkedIn Developer Docs](https://learn.microsoft.com/en-us/linkedin/)
- [Python Best Practices](https://pep8.org/)

## 💡 Ideas for Enhancement

- [ ] Add scheduling functionality
- [ ] Connect to actual LinkedIn API
- [ ] Create a web dashboard
- [ ] Add sentiment analysis
- [ ] Build a content calendar
- [ ] Add image generation with DALL-E
- [ ] Create performance analytics

Happy automating! 🎉
