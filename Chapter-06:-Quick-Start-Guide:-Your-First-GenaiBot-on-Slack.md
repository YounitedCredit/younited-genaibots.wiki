This chapter provides a step-by-step guide to get you up and running with a basic GenaiBot on Slack, using Azure OpenAI for text generation and local file storage for backend data.

## 6.1. Prerequisites
- **Python 3.8 or later**: GenaiBots is built on Python. Ensure you have a compatible version installed on your system.
- **A Slack Workspace**: You'll need a Slack workspace where you can create a bot and obtain the necessary API credentials.
- **Azure OpenAI Account**: Sign up for an Azure OpenAI account to access GPT-4 or GPT-3.5 models.
- **Code Editor**: Choose your preferred code editor (VS Code, Atom, etc.) for working with the GenaiBots codebase.
- B**asic Familiarity with Python, YAML, and Slack APIs**: While not strictly required, a basic understanding of these technologies will be helpful in navigating the setup process and customizing your bot.

## 6.2. Installation and Setup

![genaibots-architecture](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/4ff11256-71a0-4584-a3d0-38baf0032255)


Clone the GenaiBots Repository:

```bash
git clone https://github.com/your-username/genaibots.git 
cd genaibots
```
Create a Virtual Environment (Recommended):
```bash
python -m venv venv 
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
```
Install Dependencies:
```bash
pip install -r requirements.txt 
```
## 6.3. Configuration: The config.yaml File
The config.yaml file serves as the central configuration point for your GenaiBots project. It defines the bot's behavior, specifies the plugins to use, and sets up the connections to various services.

For this Quick Start guide, we'll focus on a simplified configuration using local file storage and Azure OpenAI. The full config.yaml is extensive, but we'll break it down into manageable sections:

### 6.3.1. BOT_CONFIG Section
```yaml
BOT_CONFIG:

  # DEBUG
  LOG_DEBUG_LEVEL: "info"  # Set the logging level (debug, info, warning, error, critical)

  # PROMPT
  PROMPTS_FOLDER: "prompts"  # Folder where your prompt files are located
  CORE_PROMPT: "core_prompt"  # File name for the Core Prompt (without the .txt extension)
  MAIN_PROMPT: "main_prompt"  # File name for the Main Prompt 
  SUBPROMPTS_FOLDER: "subprompts" # Folder for subprompts
  FEEDBACK_GENERAL_BEHAVIOR: "General_Global.txt" # File for general feedback

  # COSTS
  SHOW_COST_IN_THREAD: False  # Show cost information directly in the Slack thread (True/False)

  # BOT BEHAVIOR
  REQUIRE_MENTION_NEW_MESSAGE: False  # The bot will only respond to new messages if directly mentioned (True/False)
  REQUIRE_MENTION_THREAD_MESSAGE: True  # The bot will respond to thread messages even if not directly mentioned (True/False)
  BEGIN_MARKER: "[BEGINIMDETECT]"  # Start marker for the bot's JSON/YAML response
  END_MARKER: "[ENDIMDETECT]" # End marker for the bot's JSON/YAML response
  ACKNOWLEDGE_NONPROCESSED_MESSAGE: False # Acknowledge messages that the bot couldn't process (True/False)
  GET_URL_CONTENT: True  # Fetch and analyze content from URLs in user messages (True/False)
  LLM_CONVERSION_FORMAT: "json"  # Format for the bot's response (json or yaml)
  BREAK_KEYWORD: "!STOP"  # Keyword to stop the bot from processing further in a thread
  START_KEYWORD: "!START"  # Keyword to resume the bot's processing in a thread

  # BOT DEFAULT PLUGINS
  ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME: "main_actions"  # Default plugin for actions
  INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME: "file_system"  # Default plugin for backend data management
  USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME: "im_default_behavior" # Default behavior plugin for instant messaging
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "azure_chatgpt"  # Default plugin for text generation
  GENAI_IMAGE_DEFAULT_PLUGIN_NAME: "azure_dalle"  # Default plugin for image generation
  GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME: "openai_file_search" # Default plugin for vector search
```
## 6.3.2. UTILS Section
```yaml
UTILS:
  LOGGING:
    FILE_SYSTEM:
      PLUGIN_NAME: 'file_system'
      FILE_PATH: 'C:\LOGS\GENAI_BOT.log'  # Path to the log file 
```
## 6.3.3. PLUGINS Section
```yaml
PLUGINS:
  # ... Other plugin categories ...

  BACKEND:
    INTERNAL_DATA_PROCESSING:
      FILE_SYSTEM:
        PLUGIN_NAME: "file_system"
        DIRECTORY: "C:\\GenAI"  # Root directory for storing backend data
        SESSIONS_CONTAINER: "sessions"  # Subdirectory for session data
        MESSAGES_CONTAINER: "messages"  # Subdirectory for message data
        # ... Other data containers ...

  USER_INTERACTIONS:
    # ... Other user interaction categories ...

    INSTANT_MESSAGING:
      SLACK:
        PLUGIN_NAME: "slack"
        BEHAVIOR_PLUGIN_NAME: "im_default_behavior"
        ROUTE_PATH: "/api/get_slacknotification"  # Endpoint for receiving Slack events
        ROUTE_METHODS: ["POST"]
        PLUGIN_DIRECTORY: "plugins.user_interactions.plugins"
        SLACK_MESSAGE_TTL: 3600  # Time (in seconds) after which a message is considered too old to process
        SLACK_SIGNING_SECRET: "your_slack_signing_secret"
        SLACK_BOT_TOKEN: "your_slack_bot_token"
        SLACK_BOT_USER_TOKEN: "your_slack_bot_user_token" 
        SLACK_BOT_USER_ID: "your_slack_bot_user_id"
        SLACK_API_URL: "https://slack.com/api/"
        SLACK_AUTHORIZED_CHANNELS: "your_authorized_channel_ids"  # Comma-separated list of channel IDs
        SLACK_FEEDBACK_CHANNEL: "your_feedback_channel_id"
        SLACK_FEEDBACK_BOT_ID: "your_feedback_bot_user_id"
        MAX_MESSAGE_LENGTH: 2900  # Maximum message length (in characters) before splitting
        INTERNAL_CHANNEL: "your_internal_channel_id" # Channel for internal logs
        WORKSPACE_NAME: "your_workspace_name"

  # ... Other plugin categories ... 

  GENAI_INTERACTIONS:
    # ... Other GenAI interaction categories ...

    TEXT:
      AZURE_CHATGPT:
        PLUGIN_NAME: "azure_chatgpt"
        AZURE_CHATGPT_INPUT_TOKEN_PRICE: "0.0015"  # Price per 1000 input tokens
        AZURE_CHATGPT_OUTPUT_TOKEN_PRICE: "0.002"  # Price per 1000 output tokens
        AZURE_OPENAI_KEY: "your_azure_openai_key"
        AZURE_OPENAI_ENDPOINT: "https://your-azure-openai-endpoint.openai.azure.com/"
        OPENAI_API_VERSION: "2023-07-01-preview"
        AZURE_CHATGPT_MODEL_NAME: "gpt-35-turbo"  # Or "gpt-4" if available
        AZURE_CHATGPT_VISION_MODEL_NAME: "gpt-4-vision"  # For multimodal processing
```
Note:

- **Sensitive Data**: For production deployments or when handling sensitive information like API keys, it's best practice to use environment variables. The config.yaml file supports the use of environment variables using the $(VARIABLE_NAME) syntax. This allows you to store sensitive data securely in environment variables or a key vault and reference them in the configuration file.
- **Quick Start Simplification**: For this quick start, you can directly replace the placeholder values in config.yaml with your actual settings.
- **Detailed Explanation**: A complete explanation of each configuration parameter is available in the [Configuration] chapter.

## 6.4. Creating a Basic Bot
**Set Up Slack App and Bot:**

1. Create a new Slack app in your workspace (https://api.slack.com/apps).
2. Add a bot user to your app.
3. Under "OAuth & Permissions," add the necessary scopes for your bot (see slack_settings_manifest.json in the templates\slack_bot\ directory for a reference).
4. Install your app to your workspace and copy the Bot User OAuth Token.
**Important**: Make sure to enable "Socket Mode" for your app.

**Configure config.yaml:**

1. **Replace Placeholders**: Replace the placeholder values in the PLUGINS.USER_INTERACTIONS.INSTANT_MESSAGING.SLACK section with your actual Slack API credentials and settings.
2. **Adjust Prompts**: Customize the core_prompt.txt (with care!) and main_prompt.txt files in the prompts folder to define the bot's initial behavior and personality. You can use the provided templates as starting points.

**Run Your Bot:**

From your terminal, navigate to your GenaiBots project directory and execute:
```bash
python app.py 
This will start your GenaiBots server.
```

**Test Your Bot:**

1. Go to your Slack workspace and send a direct message to your bot.
2. The bot should respond according to the instructions defined in your Core and Main prompts.
3. **Congratulations!** You've successfully set up and run a basic GenaiBot on Slack.

This Quick Start guide provides a streamlined approach to get started with GenaiBots. Subsequent chapters will dive deeper into the framework's architecture, plugin system, and customization options, enabling you to build more complex and sophisticated conversational agents.