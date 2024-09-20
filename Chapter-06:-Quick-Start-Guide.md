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

The config.yaml file centralizes the configuration for your GenaiBots project, where you control the bot's behavior, enabled plugins, and service connections. In this section, additional settings have been introduced to fine-tune the bot’s functionality.

```yaml
BOT_CONFIG:
  # DEBUG
  LOG_DEBUG_LEVEL: "$(LOG_DEBUG_LEVEL)"  # Dynamic log level for easier configuration via environment variables.

  # PROMPT
  PROMPTS_FOLDER: "$(PROMPTS_FOLDER)"  # Prompts location
  CORE_PROMPT: "$(CORE_PROMPT)"
  MAIN_PROMPT: "$(MAIN_PROMPT)"
  SUBPROMPTS_FOLDER: "$(SUBPROMPTS_FOLDER)"  # For additional prompts.
  FEEDBACK_GENERAL_BEHAVIOR: "$(FEEDBACK_GENERAL_BEHAVIOR)"  # File for general feedback.

  # COSTS
  SHOW_COST_IN_THREAD: False  # Disable cost visibility in the Slack thread for a cleaner interface.

  # BOT BEHAVIOR
  REQUIRE_MENTION_NEW_MESSAGE: $(REQUIRE_MENTION_NEW_MESSAGE)  # Requires mention in new message.
  REQUIRE_MENTION_THREAD_MESSAGE: $(REQUIRE_MENTION_THREAD_MESSAGE)
  RECORD_NONPROCESSED_MESSAGES: $(RECORD_NONPROCESSED_MESSAGES)  # Record unprocessed messages.
  ACKNOWLEDGE_NONPROCESSED_MESSAGE: $(ACKNOWLEDGE_NONPROCESSED_MESSAGE)
  GET_ALL_THREAD_FROM_MESSAGE_LINKS: $(GET_ALL_THREAD_FROM_MESSAGE_LINKS)

  BEGIN_MARKER: "[BEGINIMDETECT]"  # Marker for message beginning.
  END_MARKER: "[ENDIMDETECT]"      # Marker for message end.
  GET_URL_CONTENT: True  # Enable content fetching from URLs.
  LLM_CONVERSION_FORMAT: "json"  # Response format.
  BREAK_KEYWORD: "!STOP"  # Stop keyword for conversation.
  START_KEYWORD: "!START"  # Start keyword.

  # BOT DEFAULT PLUGINS
  ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME: "$(ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME)"
  INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME: "$(INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME)"
  USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME: "$(USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME)"
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "$(GENAI_TEXT_DEFAULT_PLUGIN_NAME)"
  GENAI_IMAGE_DEFAULT_PLUGIN_NAME: "$(GENAI_IMAGE_DEFAULT_PLUGIN_NAME)"
  GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME: "$(GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME)"
```

## 6.3.2. UTILS Section

```yaml
UTILS:
  LOGGING:
    LOCAL_LOGGING:
      PLUGIN_NAME: 'local_logging'  # Plugin for local logging.
      LOCAL_LOGGING_FILE_PATH: 'C:\LOGS\GENAI_BOT.log'  # Log location on the file system.

    AZURE_LOGGING:
      PLUGIN_NAME: 'azure_logging'
      AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING: <your_applicationinsights_connection_string>  # Azure App Insights for cloud logging.
```
## 6.3.3. PLUGINS Section
```yaml
  PLUGINS:
  ACTION_INTERACTIONS:
    DEFAULT:
      MAIN_ACTIONS:
        PLUGIN_NAME: "main_actions"  # Main action handler for bot actions.
    CUSTOM: {}  # Placeholder for future custom actions.

  BACKEND:
    INTERNAL_DATA_PROCESSING:
      FILE_SYSTEM:
        PLUGIN_NAME: "file_system"  # Filesystem-based data handling for session and message storage.
        FILE_SYSTEM_DIRECTORY: "$(FILE_SYSTEM_DIRECTORY)"
        FILE_SYSTEM_SESSIONS_CONTAINER: "$(FILE_SYSTEM_SESSIONS_CONTAINER)"
        FILE_SYSTEM_MESSAGES_CONTAINER: "$(FILE_SYSTEM_MESSAGES_CONTAINER)"
        # Additional containers for feedback, costs, etc., are similarly configured.

  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      SLACK:
        PLUGIN_NAME: "slack"  # Slack integration.
        SLACK_BEHAVIOR_PLUGIN_NAME: "im_default_behavior"
        SLACK_ROUTE_PATH: "/api/get_slacknotification"
        SLACK_PLUGIN_DIRECTORY: "plugins.user_interactions.plugins"
        SLACK_SIGNING_SECRET: "$(SLACK_SIGNING_SECRET)"  # Security secrets for Slack.
        SLACK_BOT_TOKEN: "$(SLACK_BOT_TOKEN)"
        # Other fields for user tokens, channels, etc.  

  GENAI_INTERACTIONS:  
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

### 6.3.4 Using Environment Variables and .env Configuration
In GenaiBots, certain configuration values are dynamic and should be securely managed through environment variables. These are indicated in the config.yaml file by the $(VARIABLE_NAME) notation. The bot will read these variables from the environment in which it's running, or you can define them in a .env file.

Creating a .env File
A .env file allows you to define environment variables locally. This file is automatically loaded by the framework at runtime and is a convenient way to manage configuration variables. To get started:

In your project directory, create a .env file.
Populate it with the necessary environment variables.
GenaiBots provides a template .env file in the /templates/config directory. You can use this template to quickly set up your environment configuration:
Here is the default structure of the .env template:

```ini
# ====================================================
# BOT CONFIGURATION
# ====================================================
LOG_DEBUG_LEVEL="info"  # Set the logging level (e.g., "info", "debug", "warning", "error")
LOAD_ACTIONS_FROM_BACKEND=False  # Whether to load actions from backend storage

# ====================================================
# PROMPT CONFIGURATION
# ====================================================
PROMPTS_FOLDER="prompts"  # Directory where prompt files are stored
CORE_PROMPT="core_prompt"  # Filename of the core prompt
MAIN_PROMPT="main_prompt"  # Filename of the main prompt
SUBPROMPTS_FOLDER="subprompts"  # Directory for subprompt files
FEEDBACK_GENERAL_BEHAVIOR="General_Global.txt"  # Filename for general feedback behavior

# ====================================================
# BOT BEHAVIOR CONFIGURATION
# ====================================================
REQUIRE_MENTION_NEW_MESSAGE=False  # Require bot mention in new messages to trigger response
REQUIRE_MENTION_THREAD_MESSAGE=True  # Require bot mention in thread messages to trigger response
ACKNOWLEDGE_NONPROCESSED_MESSAGE=False  # Acknowledge messages that are not processed
GET_ALL_THREAD_FROM_MESSAGE_LINKS=True  # Fetch all thread messages from message links
RECORD_NONPROCESSED_MESSAGE=False  # Record messages that are not processed

# ====================================================
# BOT DEFAULT PLUGINS
# ====================================================
ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME="main_actions"  # Default plugin for action interactions
USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME="im_default_behavior"  # Default plugin for instant messaging behavior
GENAI_TEXT_DEFAULT_PLUGIN_NAME="azure_chatgpt"  # Default plugin for text generation
GENAI_IMAGE_DEFAULT_PLUGIN_NAME="azure_dalle"  # Default plugin for image generation
GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME="azure_aisearch"  # Default plugin for vector search
INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME="file_system"  # Default plugin for internal data processing

# ====================================================
# LOGGING - LOCAL LOGGING
# ====================================================
LOCAL_LOGGING_FILE_PATH="C:\\LOGS\\GENAI_BOT.log"  # File path for storing local logs

# ====================================================
# USER INTERACTIONS - INSTANT MESSAGING (SLACK) CONFIGURATION
# ====================================================
SLACK_SIGNING_SECRET="your_slack_signing_secret"  # Slack signing secret for verifying requests
SLACK_BOT_TOKEN="xoxb-your-bot-token"  # Bot user OAuth access token
SLACK_BOT_USER_TOKEN="xoxp-your-user-token"  # User OAuth access token
SLACK_BOT_USER_ID="U1234567890"  # Slack bot user ID
SLACK_AUTHORIZED_CHANNELS="C1234567890,C0987654321"  # Comma-separated list of authorized channel IDs
SLACK_FEEDBACK_CHANNEL=""  # Channel ID for feedback messages
SLACK_INTERNAL_CHANNEL="C1122334455"  # Internal channel ID for bot communications
SLACK_WORKSPACE_NAME="your_workspace_name"  # Name of the Slack workspace
SLACK_AUTHORIZE_DIRECT_MESSAGE=True  # Allow direct messages to the bot

# ====================================================
# GENAI INTERACTIONS - TEXT (Azure ChatGPT)
# ====================================================
AZURE_CHATGPT_INPUT_TOKEN_PRICE="0.0025"  # Cost per input token for Azure ChatGPT
AZURE_CHATGPT_OUTPUT_TOKEN_PRICE="0.01"  # Cost per output token for Azure ChatGPT
AZURE_CHATGPT_OPENAI_KEY="your_azure_openai_api_key"  # Azure OpenAI API key
AZURE_CHATGPT_OPENAI_ENDPOINT="https://your-openai-endpoint.openai.azure.com/"  # Azure OpenAI endpoint URL
AZURE_CHATGPT_OPENAI_API_VERSION="2023-06-01-preview"  # Azure OpenAI API version
AZURE_CHATGPT_MODEL_NAME="gpt-4-turbo-ga"  # Model name for Azure ChatGPT
AZURE_CHATGPT_VISION_MODEL_NAME="gpt-4-vision"  # Model name for vision capabilities in Azure ChatGPT

# ====================================================
# BACKEND - FILE SYSTEM CONFIGURATION
# ====================================================
FILE_SYSTEM_DIRECTORY="C:\\GenAI"  # Root directory for file system storage
FILE_SYSTEM_SESSIONS_CONTAINER="sessions"  # Directory for session data
FILE_SYSTEM_MESSAGES_CONTAINER="messages"  # Directory for message data
FILE_SYSTEM_FEEDBACKS_CONTAINER="feedbacks"  # Directory for feedback data
FILE_SYSTEM_CONCATENATE_CONTAINER="concatenate"  # Directory for concatenated data
FILE_SYSTEM_PROMPTS_CONTAINER="prompts"  # Directory for prompt files
FILE_SYSTEM_COSTS_CONTAINER="costs"  # Directory for cost data
FILE_SYSTEM_PROCESSING_CONTAINER="processing"  # Directory for processing data
FILE_SYSTEM_ABORT_CONTAINER="abort"  # Directory for aborted operations
FILE_SYSTEM_VECTORS_CONTAINER="vectors"  # Directory for vector data
FILE_SYSTEM_CUSTOM_ACTIONS_CONTAINER="custom_actions"  # Directory for custom action files

# GENAI INTERACTIONS - VECTORSEARCH (OpenAI File Search)
# ====================================================
OPENAI_FILE_SEARCH_OPENAI_KEY="your_openai_api_key"  # OpenAI API key for file search
OPENAI_FILE_SEARCH_OPENAI_ENDPOINT="https://your-openai-endpoint.openai.azure.com/"  # OpenAI endpoint URL for file search
OPENAI_FILE_SEARCH_OPENAI_API_VERSION="2023-06-01-preview"  # OpenAI API version for file search
OPENAI_FILE_SEARCH_MODEL_HOST="azure"  # Host for the model (e.g., "azure" or "openai")
OPENAI_FILE_SEARCH_MODEL_NAME="your_ada_deployment_name"  # Model name for embeddings (e.g., "text-embedding-ada-002")
OPENAI_FILE_SEARCH_RESULT_COUNT=5  # Number of search results to return
OPENAI_FILE_SEARCH_INDEX_NAME="your_index_name"  # Name of the search index
```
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