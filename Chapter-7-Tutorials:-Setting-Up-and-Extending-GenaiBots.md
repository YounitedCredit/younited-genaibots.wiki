This chapter provides practical guidance on getting started with GenaiBots. It covers the initial setup process, configuring the framework, and then explores how to extend its capabilities by creating custom actions and integrating new GenAI clients.

## 7.1. Setting Up GenaiBots
This tutorial walks you through the process of setting up GenaiBots for a basic implementation using Slack, Azure OpenAI with GPT-4 or GPT-3.5-Turbo, and local file storage for backend data management.

### 7.1.1. Installing Dependencies and Setting Up a Virtual Environment
**Clone the GenaiBots Repository:**
```bash
git clone https://github.com/Younited-Credit/genaibots.git
cd genaibots
```

**Create a Virtual Environment (Recommended):**
```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
Using a virtual environment helps manage dependencies and avoids conflicts with other Python projects.
```

**Install Dependencies:**
```bash
pip install -r requirements.txt
```

This will install all the necessary libraries listed in the requirements.txt file.

### 7.1.2. Understanding the config.yaml File
The config.yaml file acts as the central control panel for your GenaiBots project. It defines various aspects of the framework's behavior, plugin configurations, and connection details to external services. Let's break down the key sections:

**BOT_CONFIG:**

This section governs general bot behavior and settings.
```yaml
**1. BOT_CONFIG:**

  # DEBUG
  LOG_DEBUG_LEVEL: "info"  # Controls the verbosity of logging. Options: debug, info, warning, error, critical

  # PROMPT
  PROMPTS_FOLDER: "prompts"  # Path to the directory containing your prompt files
  CORE_PROMPT: "core_prompt"  # Filename of the core prompt (without .txt extension)
  MAIN_PROMPT: "main_prompt"  # Filename of the main prompt
  SUBPROMPTS_FOLDER: "subprompts"  # Path to the directory containing sub-prompt files
  FEEDBACK_GENERAL_BEHAVIOR: "General_Global.txt"  # Filename of general feedback prompt 

  # COSTS
  SHOW_COST_IN_THREAD: False  # If True, displays cost information in the Slack thread

  # BOT BEHAVIOR
  REQUIRE_MENTION_NEW_MESSAGE: False  # If True, the bot only responds to new messages if directly mentioned
  REQUIRE_MENTION_THREAD_MESSAGE: True  # If True, the bot requires a mention in thread replies
  BEGIN_MARKER: "[BEGINIMDETECT]"  # Marks the beginning of the bot's JSON/YAML response
  END_MARKER: "[ENDIMDETECT]"  # Marks the end of the bot's JSON/YAML response
  ACKNOWLEDGE_NONPROCESSED_MESSAGE: False  # If True, acknowledges messages that the bot couldn't process
  GET_URL_CONTENT: True  # If True, fetches and analyzes content from URLs in user messages
  LLM_CONVERSION_FORMAT: "json"  # Output format for the bot's response: "json" or "yaml"
  BREAK_KEYWORD: "!STOP"  # Keyword to stop the bot's processing in a thread
  START_KEYWORD: "!START"  # Keyword to resume the bot's processing in a thread

  # BOT DEFAULT PLUGINS
  ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME: "main_actions"  # Name of the default action plugin
  INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME: "file_system"  # Name of the default backend data plugin
  USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME: "im_default_behavior"  # Default behavior plugin for instant messaging
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "azure_chatgpt"  # Name of the default text generation plugin
  GENAI_IMAGE_DEFAULT_PLUGIN_NAME: "azure_dalle"  # Name of the default image generation plugin
  GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME: "openai_file_search"  # Name of the default vector search plugin 
```
**2. UTILS:**

This section configures utility functions, primarily logging in this case.
```yaml
UTILS:
  LOGGING:
    FILE_SYSTEM:
      PLUGIN_NAME: 'file_system'  # Name of the logging plugin
      FILE_PATH: 'C:\LOGS\GENAI_BOT.log'  # Path to the log file
```
**3. PLUGINS:**

This section defines all available plugins and their specific settings.
```yaml
PLUGINS:
  ACTION_INTERACTIONS:
    DEFAULT:
      MAIN_ACTIONS:
        PLUGIN_NAME: "main_actions"  # Name of the main actions plugin
    CUSTOM: {}  # Placeholder for adding custom action plugins

  BACKEND:
    INTERNAL_DATA_PROCESSING:
      FILE_SYSTEM:
        PLUGIN_NAME: "file_system"
        DIRECTORY: "C:\\GenAI"  # Base directory for storing backend data
        SESSIONS_CONTAINER: "sessions"  # Directory for session data
        MESSAGES_CONTAINER: "messages"  # Directory for message data
        FEEDBACKS_CONTAINER: "feedbacks"  # Directory for feedback data
        CONCATENATE_CONTAINER: "concatenate"  # Directory for temporary data used during long text generation
        PROMPTS_CONTAINER: "prompts"  # Directory for prompt files
        COSTS_CONTAINER: "costs"  # Directory for cost tracking data
        PROCESSING_CONTAINER: "processing"  # Directory to track currently processing requests
        ABORT_CONTAINER: "abort"  # Directory to store flags for aborted threads
        VECTORS_CONTAINER: "vectors"  # Directory for vector data

  USER_INTERACTIONS:
    CUSTOM_API: {}  # Placeholder for custom API interaction plugins

    INSTANT_MESSAGING:
      SLACK:
        PLUGIN_NAME: "slack" 
        BEHAVIOR_PLUGIN_NAME: "im_default_behavior"  # Name of the behavior plugin for Slack
        ROUTE_PATH: "/api/get_slacknotification"  # API endpoint for receiving Slack events
        ROUTE_METHODS: ["POST"]
        PLUGIN_DIRECTORY: "plugins.user_interactions.plugins"
        SLACK_MESSAGE_TTL: 3600  # Time (in seconds) after which a message is considered too old to process
        SLACK_SIGNING_SECRET: "your_slack_signing_secret"
        SLACK_BOT_TOKEN: "your_slack_bot_token"
        SLACK_BOT_USER_TOKEN: "your_slack_bot_user_token"  # Token for performing actions as the bot user 
        SLACK_BOT_USER_ID: "your_slack_bot_user_id"
        SLACK_API_URL: "https://slack.com/api/"
        SLACK_AUTHORIZED_CHANNELS: "your_authorized_channel_ids"  # Comma-separated list of channel IDs
        SLACK_FEEDBACK_CHANNEL: "your_feedback_channel_id"
        SLACK_FEEDBACK_BOT_ID: "your_feedback_bot_user_id"
        MAX_MESSAGE_LENGTH: 2900  # Maximum message length before splitting 
        INTERNAL_CHANNEL: "your_internal_channel_id"  # Channel for internal bot logs 
        WORKSPACE_NAME: "your_workspace_name"

  USER_INTERACTIONS_BEHAVIORS:
    INSTANT_MESSAGING:
      IM_DEFAULT_BEHAVIOR:
        PLUGIN_NAME: "im_default_behavior"

    CUSTOM_API:
      CA_DEFAULT_BEHAVIOR:
        PLUGIN_NAME: "ca_default_behavior"      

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

    IMAGE:
      AZURE_DALLE:
        PLUGIN_NAME: "azure_dalle"
        INPUT_TOKEN_PRICE: "0.1"
        OUTPUT_TOKEN_PRICE: "0.3"
        AZURE_OPENAI_KEY: "your_azure_openai_key"
        AZURE_OPENAI_ENDPOINT: "https://your-azure-openai-endpoint.openai.azure.com/"
        OPENAI_API_VERSION: "2023-12-01-preview"
        IMAGE_GENERATOR_MODEL_NAME: "dall-e-3"

    VECTOR_SEARCH:
      OPENAI_FILE_SEARCH:
        PLUGIN_NAME: "openai_file_search"
        OPENAI_SEARCH_OPENAI_KEY: "your_openai_api_key"
        OPENAI_SEARCH_OPENAI_ENDPOINT: "https://api.openai.com/v1"  # Use the OpenAI API endpoint 
        OPENAI_SEARCH_OPENAI_API_VERSION: "v1"
        OPENAI_SEARCH_MODEL_HOST: "openai"  # Specify the model host: "openai" for OpenAI, "azure" for Azure OpenAI
        OPENAI_SEARCH__MODEL_NAME: "text-embedding-ada-002" # Model for embedding generation
        OPENAI_SEARCH_INPUT_TOKEN_PRICE: "0.0001"  # Price per 1000 input tokens (adjust based on OpenAI pricing)
        OPENAI_SEARCH_OUTPUT_TOKEN_PRICE: "0.0001"  # Price per 1000 output tokens (adjust based on OpenAI pricing)
        OPENAI_SEARCH_CONTEXT_EXTRACTION: "True"  # Whether to extract context around the matching passage
        OPENAI_SEARCH_CONTEXT_EXTRACTION_BEFORE_RATIO: "0.2"  # Ratio of context to extract before the passage
        OPENAI_SEARCH_CONTEXT_EXTRACTION_AFTER_RATIO: "0.2"  # Ratio of context to extract after the passage
        OPENAI_SEARCH_TEXT_WEIGHT: "0.7"  # Weight of text similarity in ranking
        OPENAI_SEARCH_TITLE_WEIGHT: "0.3"  # Weight of title similarity in ranking
        OPENAI_SEARCH_USE_TITLE_IN_SEARCH: "False"  # Whether to include the title in the search 
        OPENAI_SEARCH_RESULT_COUNT: "5"  # Number of search results to return
```

**Environment Variables and Sensitive Data:**

While you can directly input settings into config.yaml, using environment variables is highly recommended, especially for production deployments or when handling sensitive data like API keys.

**Benefits of Environment Variables:**

- **Security**: Avoid storing sensitive information directly in the configuration file, which could be compromised.
- **Flexibility**: Easily change settings without modifying the config.yaml file.
- **Integration with Deployment Systems**: Seamlessly integrate with deployment platforms like Kubernetes or Azure App Service that manage environment variables.

Using Environment Variables in config.yaml: GenaiBots supports using environment variables in your config.yaml file with the syntax $(VARIABLE_NAME). For example:
```yaml
SLACK_BOT_TOKEN: $(SLACK_BOT_TOKEN)
AZURE_OPENAI_KEY: $(AZURE_OPENAI_KEY)
```
Before running your bot, you need to set these environment variables in your terminal or use a tool like .env files to manage them.

### 7.1.3. Scenarios: Configuring for Different Use Cases
This section provides examples of how to configure config.yaml for different scenarios:

**1. Basic Slack Integration with Azure OpenAI:**

This is the most straightforward setup, and the config.yaml example provided earlier can be used as a starting point.

**Key Configuration:**
- BOT_CONFIG: Adjust settings like LOG_DEBUG_LEVEL, REQUIRE_MENTION_NEW_MESSAGE, and LLM_CONVERSION_FORMAT based on your preferences.
- UTILS.LOGGING: Set the log file path in FILE_SYSTEM.FILE_PATH.
- PLUGINS.USER_INTERACTIONS.INSTANT_MESSAGING.SLACK: Replace the placeholder values with your Slack credentials.
- PLUGINS.GENAI_INTERACTIONS.TEXT.AZURE_CHATGPT: Replace placeholders with your Azure OpenAI settings.

**2. Integrating with Teams:**

- **Enable Teams Plugin**: Uncomment the TEAMS section in PLUGINS.USER_INTERACTIONS.INSTANT_MESSAGING.
- **Configure Teams Settings**: Replace placeholders with your Microsoft Teams app ID, password, and bot details.
- **Adjust Default Plugins**: In BOT_CONFIG, set USER_INTERACTIONS_INSTANT_MESSAGING_DEFAULT_PLUGIN_NAME to "teams" and select the appropriate Teams behavior plugin.

**3. Using a Custom API:**

- **Enable the Generic REST Plugin**: Uncomment the GENERIC_REST section in PLUGINS.USER_INTERACTIONS.CUSTOM_API.
- Configure API Settings:
  - Set the endpoint for your custom API in MESSAGE_URL and REACTION_URL.
  - Choose the appropriate behavior plugin in BEHAVIOR_PLUGIN_NAME.
  - Adjust Default Plugins: In BOT_CONFIG, set USER_INTERACTIONS_INSTANT_MESSAGING_DEFAULT_PLUGIN_NAME to "generic_rest."

**4. Setting up Azure Blob Storage:**

Enable the Azure Blob Storage Plugin: Uncomment the AZURE_BLOB_STORAGE section in PLUGINS.BACKEND.INTERNAL_DATA_PROCESSING.

Configure Azure Storage Settings:

- Replace the placeholder in CONNECTION_STRING with your Azure Storage Connection String.
- Modify container names if desired.
- Adjust Default Plugin: In BOT_CONFIG, set INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME to "azure_blob_storage".

## 7.2. Extending GenaiBots
GenaiBots' plugin architecture allows for easy extension. This section covers how to create custom actions and add new GenAI clients.

### 7.2.1. Creating Custom Actions
Create a New Python File:

Navigate to the plugins/action_interactions/custom directory.
- Create a new Python file for your custom action (e.g., my_custom_action.py).
- Implement the ActionBase Class:

Define a class that inherits from core.action_interactions.action_base.ActionBase.
Implement the execute method, which will contain the logic for your custom action.
```python
from core.action_interactions.action_base import ActionBase
from core.user_interactions.incoming_notification_data_base import IncomingNotificationDataBase
from core.action_interactions.action_input import ActionInput

class MyCustomAction(ActionBase):
    def __init__(self, global_manager):
        super().__init__(global_manager)
        self.logger = self.global_manager.logger
        # Get access to dispatchers
        self.user_interactions_dispatcher = self.global_manager.user_interactions_dispatcher 

    async def execute(self, action_input: ActionInput, event: IncomingNotificationDataBase):
        # Access action parameters
        param1 = action_input.parameters.get('param1') 

        # Log information
        self.logger.info(f"Executing MyCustomAction with param1: {param1}")

        # Perform your custom logic here
        # ...

        # Example: Send a message back to the user
        await self.user_interactions_dispatcher.send_message(
            message=f"Custom action executed with parameter: {param1}", 
            event=event
        ) 
```
Define Required Parameters:

In your custom action class, specify the required parameters using the REQUIRED_PARAMETERS class variable.
```python
class MyCustomAction(ActionBase):
    REQUIRED_PARAMETERS = ['param1', 'param2']  
    # ... rest of your class definition ...
```
**Integrate with Bot Workflow:**

**Update Prompts:** Modify the Core Prompt, Main Prompt, or relevant Sub Prompts to instruct the AI model about your new custom action, its purpose, and how to use its parameters.

**Register the Action:** Update the config.yaml file to register your custom action. Add a new entry under PLUGINS.ACTION_INTERACTIONS.CUSTOM with the plugin name and path. For example:
```yaml
PLUGINS:
  ACTION_INTERACTIONS:
    CUSTOM:
      MY_CUSTOM_ACTION:
        PLUGIN_NAME: "my_custom_action"
```

Now your AI model can generate responses that include your MyCustomAction, and GenaiBots will execute it accordingly.

### 7.2.2. Adding GenAI Clients
Create a New Python File:

- Navigate to the plugins/genai_interactions/text or plugins/genai_interactions/image directory, depending on the type of AI model you are integrating.
- Create a new Python file (e.g., my_genai_client.py).
- Implement the Base Class:

Define a class that inherits from either core.genai_interactions.genai_interactions_text_plugin_base.GenAIInteractionsTextPluginBase (for text-based models) or core.genai_interactions.genai_interactions_plugin_base.GenAIInteractionsPluginBase (for other models).

**Key Methods to Implement:**

- **initialize**: Set up the connection to your AI service (API keys, endpoints, etc.) and load the necessary client libraries.
- **validate_request**: (Optional) Determine if the plugin can handle a given user request.
- **handle_request**: (Optional) Process the user request and potentially call trigger_genai to interact with the AI model.
- **trigger_genai**: Format the user input and context for your AI model, make the API call, and handle the response.
- **handle_action**: Process actions specific to your GenAI client (like image generation parameters for a DALL-E plugin).
- **generate_completion**: This method is crucial for text-based plugins. It sends the formatted prompt to your AI model, retrieves the response, and extracts token usage information for cost tracking.
```python
import asyncio

from core.action_interactions.action_input import ActionInput
from core.genai_interactions.genai_cost_base import GenAICostBase
from core.genai_interactions.genai_interactions_text_plugin_base import GenAIInteractionsTextPluginBase
from core.user_interactions.incoming_notification_data_base import IncomingNotificationDataBase

class MyGenAIClient(GenAIInteractionsTextPluginBase):
    def __init__(self, global_manager):
        super().__init__(global_manager)
        self.logger = self.global_manager.logger
        # ... other initialization ...

    def initialize(self):
        # ... set up your AI client here ... 

    async def generate_completion(self, messages, event_data: IncomingNotificationDataBase):
        # Format prompt for your AI model
        # ...

        try:
            # Make the API call to your AI model
            response = await self.ai_client.generate_text(formatted_prompt) 

            # Extract the response text and token usage details
            completion_text = response['text']
            total_tokens = response['usage']['total_tokens']
            prompt_tokens = response['usage']['prompt_tokens']
            completion_tokens = response['usage']['completion_tokens']

            # Create a GenAICostBase object to store the cost details
            genai_cost_base = GenAICostBase(
                total_tk=total_tokens,
                prompt_tk=prompt_tokens,
                completion_tk=completion_tokens,
                # ... Add your input and output token prices ...
            )

            return completion_text, genai_cost_base

        except Exception as e:
            self.logger.error(f"Error in generate_completion: {e}")
            raise
```
**Integrate with config.yaml:**

Add your plugin to the config.yaml file under the appropriate category in PLUGINS.GENAI_INTERACTIONS.
Set the GENAI_TEXT_DEFAULT_PLUGIN_NAME or GENAI_IMAGE_DEFAULT_PLUGIN_NAME in BOT_CONFIG to your new plugin name if you want it to be the default.
Update Prompts (If Necessary):

If your GenAI client has specific input requirements or output formats, you might need to adjust the prompts to ensure proper interaction.
Now, when your bot needs to interact with your new GenAI client, it will be available through the framework.

This chapter provides a practical introduction to configuring and extending GenaiBots. By following these steps, you can tailor the framework to your unique needs, integrating with various platforms, leveraging the power of different AI models, and implementing custom logic to build powerful and intelligent conversational agents.