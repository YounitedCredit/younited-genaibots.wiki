The config.yaml file is the central hub for customizing and controlling the GenaiBots framework. This file defines how your bot will behave, which plugins it will use, and how it will connect to external services like Slack, Azure OpenAI, or your custom API. This chapter will guide you through a comprehensive understanding of config.yaml, enabling you to fine-tune your GenaiBots applications for optimal performance and functionality.

## 10.1. The Structure of config.yaml
The config.yaml file is organized into three main sections:

- **BOT_CONFIG**: This section contains global bot settings and configurations related to overall bot behavior, logging, prompt management, and default plugin choices.
- **UTILS**: This section defines configurations for utility components like logging and other backend services.
- **PLUGINS**: This section is the heart of customization, defining available plugins and their specific settings. Each plugin family, such as User Interactions, Backend, or GenAI Interactions, is categorized within this section.

## 10.2. BOT_CONFIG: Global Bot Settings
This section defines general bot-level settings that affect its overall behavior and functionality:
```yaml
BOT_CONFIG:

  # DEBUG
  LOG_DEBUG_LEVEL: "$(LOG_DEBUG_LEVEL)"  # Sets the logging debug level. Options: debug, info, warning, error, critical

  # PROMPT
  PROMPTS_FOLDER: "$(PROMPTS_FOLDER)"  # Directory for prompt files.
  CORE_PROMPT: "$(CORE_PROMPT)"  # Core prompt file.
  MAIN_PROMPT: "$(MAIN_PROMPT)"  # Main prompt file.
  SUBPROMPTS_FOLDER: "$(SUBPROMPTS_FOLDER)"  # Directory for sub-prompt files.
  FEEDBACK_GENERAL_BEHAVIOR: "$(FEEDBACK_GENERAL_BEHAVIOR)"  # General feedback prompt file.

  # COSTS
  SHOW_COST_IN_THREAD: "$(SHOW_COST_IN_THREAD)"  # Display cost information in threads.

  # BOT BEHAVIOR
  REQUIRE_MENTION_NEW_MESSAGE: "$(REQUIRE_MENTION_NEW_MESSAGE)"  # Require mention for new messages.
  REQUIRE_MENTION_THREAD_MESSAGE: "$(REQUIRE_MENTION_THREAD_MESSAGE)"  # Require mention for thread messages.
  BEGIN_MARKER: "[BEGINIMDETECT]"  # Marker for the beginning of IM detection.
  END_MARKER: "[ENDIMDETECT]"  # Marker for the end of IM detection.
  ACKNOWLEDGE_NONPROCESSED_MESSAGE: "$(ACKNOWLEDGE_NONPROCESSED_MESSAGE)"  # Acknowledge non-processed messages.
  GET_URL_CONTENT: "$(GET_URL_CONTENT)"  # Enable URL content fetching.
  LLM_CONVERSION_FORMAT: "$(LLM_CONVERSION_FORMAT)"  # Format for LLM conversion.
  BREAK_KEYWORD: "!STOP"  # Keyword to break the conversation.
  START_KEYWORD: "!START"  # Keyword to start the conversation.

  # BOT DEFAULT PLUGINS
  ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME: "$(ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME)"  # Default plugin for action interactions.
  INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME: "$(INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME)"  # Default plugin for internal data processing.
  USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME: "$(USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME)"  # Default plugin for IM behavior.
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "$(GENAI_TEXT_DEFAULT_PLUGIN_NAME)"  # Default plugin for text generation.
  GENAI_IMAGE_DEFAULT_PLUGIN_NAME: "$(GENAI_IMAGE_DEFAULT_PLUGIN_NAME)"  # Default plugin for image generation.
  GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME: "$(GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME)"  # Default plugin for vector search.
```
**Key Parameters:**

- **LOG_DEBUG_LEVEL**: Controls the level of detail in the logs. Choose from 'DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'.
- **PROMPTS_FOLDER**: Specifies the folder where your prompt files (core_prompt.txt, main_prompt.txt) are located.
- **CORE_PROMPT**: The name of the core prompt file (without the .txt extension). The Core Prompt defines the general behavior and workflow of the AI.
- **MAIN_PROMPT**: The name of the main prompt file. This prompt further defines the bot's specialization and domain knowledge.
- **SUBPROMPTS_FOLDER**: Specifies the folder for sub-prompt files. Sub Prompts provide contextual instructions.
- **FEEDBACK_GENERAL_BEHAVIOR**: The filename of the prompt file for storing general feedback across categories.
- **SHOW_COST_IN_THREAD**: Determines whether cost information will be shown in the Slack thread (True) or only in the internal bot logs (False).
- **REQUIRE_MENTION_NEW_MESSAGE**: If True, the bot will only respond to new messages if directly mentioned. Set to False to respond to all new messages.
- **REQUIRE_MENTION_THREAD_MESSAGE**: If True, the bot will only respond to new messages within a thread if directly mentioned. Set to False to respond to all thread messages.
- **BEGIN_MARKER, END_MARKER**: These markers are used to identify the beginning and end of the bot's JSON or YAML response.
- **ACKNOWLEDGE_NONPROCESSED_MESSAGE**: If True, the bot will acknowledge messages it couldn't process with a message to the user.
- **GET_URL_CONTENT**: If True, the bot will extract URLs from messages and automatically fetch and analyze the content from those URLs.
- **LLM_CONVERSION_FORMAT**: Specifies the format of the bot's response. Options include "json" and "yaml".
- **BREAK_KEYWORD**: This keyword is used to stop the bot from further processing within a thread.
- **START_KEYWORD**: This keyword is used to resume the bot's processing in a thread.
- **DEFAULT PLUGINS**: These settings define the default plugins for each category, which are used if no specific plugin is specified.

## 10.3. UTILS: Configuring Utilities
This section configures settings for utility components, such as logging:
```yaml
UTILS:
  LOGGING:
    FILE_SYSTEM:
      PLUGIN_NAME: 'file_system'
      FILE_PATH: 'C:\LOGS\GENAI_BOT.log'  # File path for the log file.
```

**Key Parameters:**

- **LOGGING**: This subcategory defines the configuration for logging.
- **FILE_SYSTEM**: Configures logging to a local file using the FileSystem plugin.
- **FILE_PATH**: Specifies the full path to the log file.

## 10.4. PLUGINS: The Core of Customization
The PLUGINS section is where you define which plugins GenaiBots will use and their specific configurations. This section is categorized by plugin family:

- **ACTION_INTERACTIONS**: Defines the plugins that handle actions triggered by the bot based on user input and AI analysis.
- **BACKEND**: Defines the plugins that handle data persistence and retrieval (sessions, messages, feedback, prompts, costs, etc.).
- **USER_INTERACTIONS**: Defines the plugins that handle communication with users across various platforms.
- **GENAI_INTERACTIONS**: Defines the plugins that integrate with Generative AI models for text generation, image generation, and vector search.
- **USER_INTERACTIONS_BEHAVIORS**: Defines the plugins that determine the bot's interaction patterns on different platforms.

### 10.4.1. ACTION_INTERACTIONS: Defining Actions
This section defines the plugins that handle actions triggered by the bot based on user input and AI analysis.
```yaml
PLUGINS:
  ACTION_INTERACTIONS:
    DEFAULT:
      MAIN_ACTIONS:
        PLUGIN_NAME: "main_actions"
    CUSTOM: {}
```

- **DEFAULT**: This subcategory defines the default action plugin to use when no specific action plugin is specified.
- **MAIN_ACTIONS**: The default plugin for basic actions. This plugin typically contains actions like UserInteraction, ObservationThought, LongText, Feedback, GetPreviousFeedback, CallSubprompt, BingSearch, and VectorSearch.
- **CUSTOM**: This subcategory allows you to add custom actions that you define. You'll create a new Python file for each custom action and then register it here, specifying the plugin name and its path in your project.

### 10.4.2. BACKEND: Data Management
This section defines the plugins that handle data persistence and retrieval for the GenaiBots framework.
```yaml
  BACKEND:
    INTERNAL_DATA_PROCESSING:
      AZURE_BLOB_STORAGE:
        PLUGIN_NAME: "azure_blob_storage"
        CONNECTION_STRING: "$(AZURE_STORAGE_CONNECTION_STRING)"
        SESSIONS_CONTAINER: "sessions"
        MESSAGES_CONTAINER: "messages"
        FEEDBACKS_CONTAINER: "feedbacks"
        CONCATENATE_CONTAINER: "concatenate"
        PROMPTS_CONTAINER: "prompts"
        COSTS_CONTAINER: "costs"
        PROCESSING_CONTAINER: "processing"
        ABORT_CONTAINER: "abort"
        VECTORS_CONTAINER: "vectors"

      FILE_SYSTEM:
        PLUGIN_NAME: "file_system"
        DIRECTORY: "C:\\GenAI"
        SESSIONS_CONTAINER: "sessions"
        MESSAGES_CONTAINER: "messages"
        FEEDBACKS_CONTAINER: "feedbacks"
        CONCATENATE_CONTAINER: "concatenate"
        PROMPTS_CONTAINER: "prompts"
        COSTS_CONTAINER: "costs"
        PROCESSING_CONTAINER: "processing"
        ABORT_CONTAINER: "abort"
        VECTORS_CONTAINER: "vectors"
```

- **INTERNAL_DATA_PROCESSING**: This subcategory defines the plugins used for internal data management.
- **AZURE_BLOB_STORAGE**: This plugin uses Azure Blob Storage to store and retrieve session data, messages, feedback, prompts, and other information.
- **CONNECTION_STRING**: The connection string for your Azure Storage account.
- **Container Names**: Specifies the names of the Azure Blob containers where different data types will be stored (e.g., "sessions," "messages," "feedbacks," "prompts," "costs").
- **FILE_SYSTEM**: This plugin uses the local file system for data management.
- **DIRECTORY**: The root directory for storing backend data.
- **Container Names**: Specifies the subdirectories within the root directory where different data types will be stored.

### 10.4.3. USER_INTERACTIONS: Communication with Users
This section defines the plugins that handle communication with users across various platforms.
```yaml
  USER_INTERACTIONS:

    CUSTOM_API: {}     

    INSTANT_MESSAGING:
      SLACK:
        PLUGIN_NAME: "slack"
        BEHAVIOR_PLUGIN_NAME: "im_default_behavior"
        ROUTE_PATH: "/api/get_slacknotification"
        ROUTE_METHODS: ["POST"]
        PLUGIN_DIRECTORY: "plugins.user_interactions.plugins"
        SLACK_MESSAGE_TTL: 3600
        SLACK_SIGNING_SECRET: "$(SLACK_SIGNING_SECRET)"
        SLACK_BOT_TOKEN: "$(SLACK_BOT_TOKEN)"
        SLACK_BOT_USER_TOKEN: "$(SLACK_BOT_USER_TOKEN)"
        SLACK_BOT_USER_ID: "$(SLACK_BOT_USER_ID)"
        SLACK_API_URL: "https://slack.com/api/"
        SLACK_AUTHORIZED_CHANNELS: "$(SLACK_AUTHORIZED_CHANNELS)"
        SLACK_AUTHORIZED_APPS: "$(SLACK_AUTHORIZED_APPS)"
        SLACK_AUTHORIZED_WEBHOOKS: "$(SLACK_AUTHORIZED_WEBHOOKS)"
        SLACK_FEEDBACK_CHANNEL: "$(SLACK_FEEDBACK_CHANNEL)"
        SLACK_FEEDBACK_BOT_ID: "$(SLACK_FEEDBACK_BOT_ID)"
        MAX_MESSAGE_LENGTH: 2900
        INTERNAL_CHANNEL: "$(SLACK_INTERNAL_CHANNEL)"
        WORKSPACE_NAME: "$(SLACK_WORKSPACE_NAME)"

      TEAMS:
        PLUGIN_NAME: "teams"
        BEHAVIOR_PLUGIN_NAME: "im_default_behavior"
        ROUTE_PATH: "/api/get_teamsnotification"
        ROUTE_METHODS: ["POST"]
        TEAMS_APP_ID: "$(TEAMS_APP_ID)"
        TEAMS_APP_PASSWORD: "$(TEAMS_APP_PASSWORD)"
        TEAMS_BOT_USER_ID: "$(TEAMS_BOT_USER_ID)"
        TEAMS_AUTHORIZED_CHANNELS: "$(TEAMS_AUTHORIZED_CHANNELS)"
        TEAMS_FEEDBACK_CHANNEL: "$(TEAMS_FEEDBACK_CHANNEL)"
        TEAMS_FEEDBACK_BOT_USER_ID:  "$(TEAMS_FEEDBACK_BOT_USER_ID)"
```

- **CUSTOM_API**: This subcategory defines plugins for interacting with custom APIs.

- **INSTANT_MESSAGING**: This subcategory defines plugins for integrating with instant messaging platforms.

- **SLACK**: This plugin handles interactions with Slack.

- **BEHAVIOR_PLUGIN_NAME**: Specifies the default behavior plugin to use for Slack.
- **ROUTE_PATH**: The API endpoint for receiving Slack events.
- **ROUTE_METHODS**: The HTTP methods used for the Slack API endpoint (typically "POST").
- **SLACK_MESSAGE_TTL**: The time (in seconds) after which a message is considered too old to process.
- **SLACK_SIGNING_SECRET**: Your Slack signing secret for verifying requests.
- **SLACK_BOT_TOKEN**: Your Slack bot token for sending messages and actions as the bot.
- **SLACK_BOT_USER_TOKEN**: Your Slack user token for performing actions as the bot user.
- **SLACK_BOT_USER_ID**: The user ID of your Slack bot.
- **SLACK_API_URL**: The base URL for the Slack API.
- **SLACK_AUTHORIZED_CHANNELS**: A comma-separated list of channel IDs where the bot is allowed to interact.
- **SLACK_AUTHORIZED_APPS**: A comma-separated list of apps IDs where the bot is allowed to interact (it's for an application external).
- **SLACK_AUTHORIZED_WEBHOOKS**: A comma-separated list of webhooks IDs where the bot is allowed to interact (slack - mandatory : add your bot id for this, go to the slack configuration in basic information, copy/paste app id).
- **SLACK_FEEDBACK_CHANNEL**: The channel ID where user feedback should be sent.
- **SLACK_FEEDBACK_BOT_ID**: The user ID of your feedback bot.
- **MAX_MESSAGE_LENGTH**: The maximum length of a message before it is split into multiple messages.
- **INTERNAL_CHANNEL**: The channel ID for internal bot logs.
- **WORKSPACE_NAME**: The name of your Slack workspace.
- **TEAMS**: This plugin handles interactions with Microsoft Teams.

- **BEHAVIOR_PLUGIN_NAME**: Specifies the default behavior plugin to use for Teams.
- **ROUTE_PATH**: The API endpoint for receiving Teams events.
- **ROUTE_METHODS**: The HTTP methods used for the Teams API endpoint.
- **TEAMS_APP_ID**: Your Teams app ID.
- **TEAMS_APP_PASSWORD**: Your Teams app password.
- **TEAMS_BOT_USER_ID**: The user ID of your Teams bot.
- **TEAMS_AUTHORIZED_CHANNELS**: A comma-separated list of channel IDs where the bot is allowed to interact.
- **TEAMS_FEEDBACK_CHANNEL**: The channel ID where user feedback should be sent.
- **TEAMS_FEEDBACK_BOT_USER_ID**: The user ID of your feedback bot for Teams.

### 10.4.4. GENAI_INTERACTIONS: Generative AI Models
This section defines the plugins that integrate with Generative AI models for text generation, image generation, and vector search.
```yaml
  GENAI_INTERACTIONS:
    TEXT:
      AZURE_CHATGPT:
        PLUGIN_NAME: "azure_chatgpt"
        AZURE_CHATGPT_INPUT_TOKEN_PRICE: "$(AZURE_CHATGPT_INPUT_TOKEN_PRICE)"
        AZURE_CHATGPT_OUTPUT_TOKEN_PRICE: "$(AZURE_CHATGPT_OUTPUT_TOKEN_PRICE)"
        AZURE_OPENAI_KEY: "$(AZURE_OPENAI_KEY)"
        AZURE_OPENAI_ENDPOINT: "$(AZURE_OPENAI_ENDPOINT)"
        OPENAI_API_VERSION: "2023-07-01-preview"
        AZURE_CHATGPT_MODEL_NAME: "$(AZURE_CHATGPT_MODEL_NAME)"
        AZURE_CHATGPT_VISION_MODEL_NAME: "$(AZURE_CHATGPT_VISION_MODEL_NAME)"
        AZURE_CHATGPT_IS_ASSISTANT: False/True
        AZURE_CHATGPT_ASSISTANT_ID : "$(AZURE_CHATGPT_ASSISTANT_ID)"

      AZURE_MISTRAL:
        PLUGIN_NAME: "azure_mistral"
        AZURE_MISTRAL_INPUT_TOKEN_PRICE: "0.08"
        AZURE_MISTRAL_OUTPUT_TOKEN_PRICE: "0.24"
        AZURE_MISTRAL_KEY: "$(AZURE_MISTRAL_KEY)"
        AZURE_MISTRAL_ENDPOINT: "$(AZURE_MISTRAL_ENDPOINT)"
        AZURE_MISTRAL_MODELNAME: "Mistral-large-bbnwu"

      VERTEXAI_GEMINI:
        PLUGIN_NAME: "vertexai_gemini"
        VERTEXAI_GEMINI_INPUT_TOKEN_PRICE: "0.07"
        VERTEXAI_GEMINI_OUTPUT_TOKEN_PRICE: "0.21"
        VERTEXAI_GEMINI_MODELNAME: "gemini-1.5-flash-preview-0514"
        VERTEXAI_GEMINI_PROJECTNAME: "ytd-pr-devops-automation"
        VERTEXAI_GEMINI_LOCATION : "europe-west9"
        VERTEXAI_GEMINI_KEY: "$(VERTEXAI_GEMINI_KEY)"
        VERTEXAI_GEMINI_MAX_OUTPUT_TOKENS: "$(VERTEXAI_GEMINI_MAX_OUTPUT_TOKENS)"
        VERTEXAI_GEMINI_TEMPERATURE: "$(VERTEXAI_GEMINI_TEMPERATURE)"
        VERTEXAI_GEMINI_TOP_P: "$(VERTEXAI_GEMINI_TOP_P)"

      AZURE_COMMANDR:
        PLUGIN_NAME: "azure_commandr"
        AZURE_COMMANDR_INPUT_TOKEN_PRICE: "0.003"
        AZURE_COMMANDR_OUTPUT_TOKEN_PRICE: "0.015"
        AZURE_COMMANDR_KEY: "$(AZURE_COMMANDR_KEY)"
        AZURE_COMMANDR_ENDPOINT: "$(AZURE_COMMANDR_ENDPOINT)"
        AZURE_COMMANDR_MODELNAME: "Cohere-command-r-plus-owxrx"

      AZURE_LLAMA370B:
        PLUGIN_NAME: "azure_llama370b"
        AZURE_LLAMA370B_INPUT_TOKEN_PRICE: "0.00378"
        AZURE_LLAMA370B_OUTPUT_TOKEN_PRICE: "0.011134"
        AZURE_LLAMA370B_KEY: "$(AZURE_LLAMA370B_KEY)"
        AZURE_LLAMA370B_ENDPOINT: "$(AZURE_LLAMA370B_ENDPOINT)"
        AZURE_LLAMA370B_MODELNAME: "Meta-Llama-3-70B-Instruct-sumtm"

    IMAGE:
      AZURE_DALLE:
        PLUGIN_NAME: "azure_dalle"
        INPUT_TOKEN_PRICE: "0.1"
        OUTPUT_TOKEN_PRICE: "0.3"
        AZURE_OPENAI_KEY: "$(AZURE_OPENAI_KEY)"
        AZURE_OPENAI_ENDPOINT: "$(AZURE_OPENAI_ENDPOINT)"
        OPENAI_API_VERSION: "2023-12-01-preview"
        IMAGE_GENERATOR_MODEL_NAME: "dall-e-3"

    VECTOR_SEARCH:
      AZURE_AISEARCH:
        PLUGIN_NAME: "azure_aisearch"
        AZURE_AISEARCH_INPUT_TOKEN_PRICE: "0.1"
        AZURE_AISEARCH_OUTPUT_TOKEN_PRICE: "0.3"
        AZURE_AISEARCH_AZURE_OPENAI_KEY: "$(AZURE_OPENAI_KEY)"
        AZURE_AISEARCH_AZURE_OPENAI_ENDPOINT: "$(AZURE_OPENAI_ENDPOINT)"
        AZURE_AISEARCH_OPENAI_API_VERSION: "2023-06-01-preview"
        AZURE_AISEARCH_MODEL_NAME: "text-embedding-ada-002"
        AZURE_AISEARCH_SEARCH_ENDPOINT: "https://ais-pg-jamesbot.search.windows.net"
        AZURE_AISEARCH_KEY: "$(AZURE_AISEARCH_KEY)"
        AZURE_AISEARCH_INDEX_NAME: "$(SEARCH_INDEX_NAME)"
        AZURE_AISEARCH_TOPN_DOCUMENT: 3
        AZURE_AISEARCH_TEXT_COMPLETION_MODEL_NAME: "gpt-4-turbo"
        AZURE_AISEARCH_PROMPT: "you are an AI specialized in [set your speciality here]"

      OPENAI_FILE_SEARCH:
        PLUGIN_NAME: "openai_file_search"
        OPENAI_SEARCH_OPENAI_KEY: "$(OPENAI_SEARCH_OPENAI_KEY)"
        OPENAI_SEARCH_OPENAI_ENDPOINT: "$(OPENAI_SEARCH_OPENAI_ENDPOINT)"
        OPENAI_SEARCH_OPENAI_API_VERSION: "$(OPENAI_SEARCH_OPENAI_API_VERSION)"
        OPENAI_SEARCH_MODEL_HOST: "$(OPENAI_SEARCH_MODEL_HOST)"
        OPENAI_SEARCH__MODEL_NAME: "$(OPENAI_SEARCH__MODEL_NAME)"
        OPENAI_SEARCH_INPUT_TOKEN_PRICE: "$(OPENAI_SEARCH_INPUT_TOKEN_PRICE)"
        OPENAI_SEARCH_OUTPUT_TOKEN_PRICE: "$(OPENAI_SEARCH_OUTPUT_TOKEN_PRICE)"
        OPENAI_SEARCH_CONTEXT_EXTRACTION: "$(OPENAI_SEARCH_CONTEXT_EXTRACTION)"
        OPENAI_SEARCH_CONTEXT_EXTRACTION_BEFORE_RATIO: "$(OPENAI_SEARCH_CONTEXT_EXTRACTION_BEFORE_RATIO)"
        OPENAI_SEARCH_CONTEXT_EXTRACTION_AFTER_RATIO: "$(OPENAI_SEARCH_CONTEXT_EXTRACTION_AFTER_RATIO)"
        OPENAI_SEARCH_TEXT_WEIGHT: "$(OPENAI_SEARCH_TEXT_WEIGHT)"
        OPENAI_SEARCH_TITLE_WEIGHT: "$(OPENAI_SEARCH_TITLE_WEIGHT)"
        OPENAI_SEARCH_USE_TITLE_IN_SEARCH: "$(OPENAI_SEARCH_USE_TITLE_IN_SEARCH)"
        OPENAI_SEARCH_RESULT_COUNT: "$(OPENAI_SEARCH_RESULT_COUNT)"
```

- **TEXT**: This subcategory defines plugins for text-based generative AI models.

- **AZURE_CHATGPT**: This plugin integrates with Azure OpenAI's ChatGPT models.

- **AZURE_CHATGPT_INPUT_TOKEN_PRICE, AZURE_CHATGPT_OUTPUT_TOKEN_PRICE**: The prices per 1000 tokens for input and output, respectively.
- **AZURE_OPENAI_KEY**: Your Azure OpenAI API key.
- **AZURE_OPENAI_ENDPOINT**: The endpoint for your Azure OpenAI deployment.
- **OPENAI_API_VERSION**: The API version to use for Azure OpenAI.
- **AZURE_CHATGPT_MODEL_NAME**: The name of the Azure ChatGPT model to use (e.g., "gpt-35-turbo," "gpt-4").
- **AZURE_CHATGPT_VISION_MODEL_NAME**: The name of the Azure ChatGPT model to use for multimodal processing (e.g., "gpt-4-vision").
- **AZURE_CHATGPT_IS_ASSISTANT**: Set False by default, True if you use GPT Assistant feature. MODEL_NAME/VISION_MODEL are not used if assistant is set
- **AZURE_CHATGPT_ASSISTANT_ID** : the ID of the GPT Assistant if used

- **AZURE_MISTRAL**: This plugin integrates with Azure Mistral models.
- **AZURE_MISTRAL_INPUT_TOKEN_PRICE, AZURE_MISTRAL_OUTPUT_TOKEN_PRICE**: Prices per 1000 tokens.
- **AZURE_MISTRAL_KEY**: Your Azure Mistral API key.
- **AZURE_MISTRAL_ENDPOINT**: The endpoint for your Azure Mistral deployment.
- **AZURE_MISTRAL_MODELNAME**: The name of the Azure Mistral model.
- **VERTEXAI_GEMINI**: This plugin integrates with Google Vertex AI's Gemini models.

- **VERTEXAI_GEMINI_INPUT_TOKEN_PRICE, VERTEXAI_GEMINI_OUTPUT_TOKEN_PRICE**: Prices per 1000 tokens.
- **VERTEXAI_GEMINI_MODELNAME**: The name of the Gemini model (e.g., "gemini-1.5-flash-preview-0514").
- **VERTEXAI_GEMINI_PROJECTNAME**: The ID of your Google Cloud project.
- **VERTEXAI_GEMINI_LOCATION**: The location of your Vertex AI deployment.
- **VERTEXAI_GEMINI_KEY**: Your Google Cloud service account JSON key, encoded as a string (use a tool to escape the newlines if needed: json_str = your_key.replace("\n", "\\n")).
- **VERTEXAI_GEMINI_MAX_OUTPUT_TOKENS**: The maximum number of tokens the model should generate in a single response.
- **VERTEXAI_GEMINI_TEMPERATURE**: Controls the randomness of the AI's responses.
- **VERTEXAI_GEMINI_TOP_P**: A probability threshold for sampling words.
- **IMAGE**: This subcategory defines plugins for image-based generative AI models.

- **AZURE_DALLE**: This plugin integrates with Azure OpenAI's DALL-E 3 model for image generation.
- **INPUT_TOKEN_PRICE, OUTPUT_TOKEN_PRICE**: Prices per 1000 tokens.
- **AZURE_OPENAI_KEY**: Your Azure OpenAI API key.
- **AZURE_OPENAI_ENDPOINT**: The endpoint for your Azure OpenAI deployment.
- **OPENAI_API_VERSION**: The API version for Azure OpenAI.
- **IMAGE_GENERATOR_MODEL_NAME**: The name of the image generation model (e.g., "dall-e-3").
- **VECTOR_SEARCH**: This subcategory defines plugins for vector search, enabling the bot to access and utilize external knowledge bases.

- **AZURE_AISEARCH**: This plugin integrates with Azure Cognitive Search for vector-based information retrieval.

- **AZURE_AISEARCH_INPUT_TOKEN_PRICE, AZURE_AISEARCH_OUTPUT_TOKEN_PRICE**: Prices per 1000 tokens.
- **AZURE_AISEARCH_AZURE_OPENAI_KEY**: Your Azure OpenAI API key for embedding generation.
- **AZURE_AISEARCH_AZURE_OPENAI_ENDPOINT**: The endpoint for your Azure OpenAI deployment.
- **AZURE_AISEARCH_OPENAI_API_VERSION**: The API version for Azure OpenAI.
- **AZURE_AISEARCH_MODEL_NAME**: The name of the embedding model (e.g., "text-embedding-ada-002").
- **AZURE_AISEARCH_SEARCH_ENDPOINT**: The endpoint for your Azure Cognitive Search service.
- **AZURE_AISEARCH_KEY**: Your Azure Cognitive Search API key.
- **AZURE_AISEARCH_INDEX_NAME**: The name of your Azure Cognitive Search index.
- **AZURE_AISEARCH_TOPN_DOCUMENT**: The number of top documents to retrieve from the search.
- **AZURE_AISEARCH_TEXT_COMPLETION_MODEL_NAME**: The name of the text completion model used for generating responses after retrieval (e.g., "gpt-4-turbo").
- **AZURE_AISEARCH_PROMPT**: A custom prompt defining the role of the AI for text completion after retrieval (e.g., "you are an AI specialized in [set your speciality here]").
- **OPENAI_FILE_SEARCH**: This plugin uses local files for vector search and Retrieval Augmented Generation (RAG).

- **OPENAI_SEARCH_OPENAI_KEY**: Your OpenAI API key for embedding generation.
- **OPENAI_SEARCH_OPENAI_ENDPOINT**: The endpoint for the OpenAI API (e.g., "https://api.openai.com/v1").
- **OPENAI_SEARCH_OPENAI_API_VERSION**: The OpenAI API version to use.
- **OPENAI_SEARCH_MODEL_HOST**: Specifies the model host. Options include "openai" (for OpenAI) and "azure" (for Azure OpenAI).
- **OPENAI_SEARCH__MODEL_NAME**: The name of the embedding model.
- **OPENAI_SEARCH_INPUT_TOKEN_PRICE, OPENAI_SEARCH_OUTPUT_TOKEN_PRICE**: Prices per 1000 tokens.
- **OPENAI_SEARCH_CONTEXT_EXTRACTION**: Whether to extract context around the matching passage.
- **OPENAI_SEARCH_CONTEXT_EXTRACTION_BEFORE_RATIO**: The ratio of context to extract before the matching passage.
- **OPENAI_SEARCH_CONTEXT_EXTRACTION_AFTER_RATIO**: The ratio of context to extract after the matching passage.
- **OPENAI_SEARCH_TEXT_WEIGHT**: The weight given to text similarity in ranking search results.
- **OPENAI_SEARCH_TITLE_WEIGHT**: The weight given to title similarity in ranking search results.
- **OPENAI_SEARCH_USE_TITLE_IN_SEARCH**: Whether to use the title in the search query.
- **OPENAI_SEARCH_RESULT_COUNT**: The number of search results to retrieve.

### 10.4.5. USER_INTERACTIONS_BEHAVIORS: Defining Interaction Patterns
This section defines the plugins that determine the bot's interaction patterns on different platforms.
```yaml
  USER_INTERACTIONS_BEHAVIORS:
    INSTANT_MESSAGING:
      IM_DEFAULT_BEHAVIOR:
        PLUGIN_NAME: "im_default_behavior"

    CUSTOM_API:
      CA_DEFAULT_BEHAVIOR:
        PLUGIN_NAME: "ca_default_behavior"
```    
- **INSTANT_MESSAGING**: This subcategory defines behavior plugins for instant messaging platforms.

- **IM_DEFAULT_BEHAVIOR**: This plugin provides default behavior for instant messaging platforms.
- **CUSTOM_API**: This subcategory defines behavior plugins for custom API interactions.

- **CA_DEFAULT_BEHAVIOR**: This plugin provides default behavior for custom API interactions.

## 10.5. Environment Variables: Handling Sensitive Information
While you can directly input values into config.yaml, using environment variables is strongly recommended, especially for sensitive information like API keys. Environment variables offer greater security, flexibility, and integration with deployment systems.

### 10.5.1. Using Environment Variables in config.yaml
GenaiBots supports using environment variables in config.yaml using the syntax $(VARIABLE_NAME). For example:
```yaml
SLACK_SIGNING_SECRET: $(SLACK_SIGNING_SECRET)
AZURE_OPENAI_KEY: $(AZURE_OPENAI_KEY)
```
### 10.5.2. Setting Environment Variables
Before running your bot, you need to set these environment variables in your terminal. You can also use a tool like a .env file to manage them.

## 10.6. Examples and Best Practices:
Here are some scenarios where you'd configure config.yaml:
```yaml
Basic Setup for Slack with Azure OpenAI:
BOT_CONFIG:
  # ... other BOT_CONFIG settings ...
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "azure_chatgpt" 

PLUGINS:
  BACKEND:
    INTERNAL_DATA_PROCESSING:
      FILE_SYSTEM: 
        # ... file system settings ...
  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      SLACK:
        # ... slack settings ...
  GENAI_INTERACTIONS:
    TEXT:
      AZURE_CHATGPT:
        # ... azure openai settings ...
Integrating with Microsoft Teams:
BOT_CONFIG:
  # ... other BOT_CONFIG settings ...
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "azure_chatgpt" 
  USER_INTERACTIONS_INSTANT_MESSAGING_DEFAULT_PLUGIN_NAME: "teams" 

PLUGINS:
  BACKEND:
    INTERNAL_DATA_PROCESSING:
      FILE_SYSTEM: 
        # ... file system settings ...
  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      SLACK: 
        # ... slack settings ...
      TEAMS: 
        # ... teams settings ...
  GENAI_INTERACTIONS:
    TEXT:
      AZURE_CHATGPT: 
        # ... azure openai settings ...
Using a Custom API:
BOT_CONFIG:
  # ... other BOT_CONFIG settings ...
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "azure_chatgpt" 
  USER_INTERACTIONS_INSTANT_MESSAGING_DEFAULT_PLUGIN_NAME: "generic_rest" 

PLUGINS:
  BACKEND:
    INTERNAL_DATA_PROCESSING:
      FILE_SYSTEM: 
        # ... file system settings ...
  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      SLACK: 
        # ... slack settings ...
    CUSTOM_API:
      GENERIC_REST:
        # ... generic rest settings ...
  GENAI_INTERACTIONS:
    TEXT:
      AZURE_CHATGPT: 
        # ... azure openai settings ...
Using Azure Blob Storage:
BOT_CONFIG:
  # ... other BOT_CONFIG settings ...
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "azure_chatgpt" 
  INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME: "azure_blob_storage" 

PLUGINS:
  BACKEND:
    INTERNAL_DATA_PROCESSING:
      AZURE_BLOB_STORAGE:
        # ... azure blob storage settings ...
  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      SLACK: 
        # ... slack settings ...
  GENAI_INTERACTIONS:
    TEXT:
      AZURE_CHATGPT: 
        # ... azure openai settings ...
```
## 10.7. Important Considerations
**Data Privacy**: For production environments or when handling sensitive data, using environment variables to store API keys and other confidential information is crucial. Avoid storing sensitive data directly in config.yaml.

**Configuration Management Tools**: For larger projects or complex deployments, consider using configuration management tools like Ansible or Terraform to manage environment variables and other settings more efficiently.

**Version Control**: Store your config.yaml file in your project's version control system (e.g., Git) to track changes and ensure consistency across deployments.

This comprehensive guide to config.yaml empowers you to customize and tailor GenaiBots to your specific needs. With a deep understanding of the configuration options available, you can create powerful, versatile, and robust conversational agents.

Remember to adapt your configuration based on the specific platforms, AI models, and use cases you are targeting. As you delve into the framework's advanced features, you'll find that config.yaml plays a critical role in shaping the behavior and capabilities of your GenaiBots applications.

