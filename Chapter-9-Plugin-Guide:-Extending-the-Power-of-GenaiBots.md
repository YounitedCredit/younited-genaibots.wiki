GenaiBots' plugin architecture is the key to its flexibility and adaptability. Plugins allow you to seamlessly extend the framework's functionality, connect with new platforms, integrate different AI models, and customize user interactions. This chapter provides a comprehensive guide to understanding, creating, and utilizing plugins in GenaiBots.

## 9.1 Types of Plugins: Building Blocks of Versatility
GenaiBots categorizes plugins into distinct families, each with a specific role in the framework:

### **User Interactions Plugins:**

- **Purpose**: These plugins handle communication with users across various platforms.
- **Responsibilities**:
  - **Receiving user inputs**: Listening for messages, events, or commands from the platform.
  - **Validating requests**: Verifying the authenticity and validity of incoming requests.
  - **Preprocessing user input**: Extracting text, URLs, attachments, and other relevant information.
  - **Sending messages**: Delivering responses, asking questions, or providing feedback to users.
  - **Managing platform-specific interactions**: Handling threading, reactions, mentions, etc.

**Examples:**
- **SlackPlugin**: Handles interactions with Slack users.
- **TeamsPlugin**: Manages communication with users on Microsoft Teams.
- **GenericRestPlugin**: Provides a generic REST API for integration with custom applications.

### **Backend Plugins:**

- **Purpose**: These plugins handle data storage and retrieval for the GenaiBots framework.
- **Responsibilities**:
  - **Storing session information**: Persisting data about ongoing conversations, including user inputs, bot responses, and context.
  - **Managing messages**: Storing user messages and bot responses for analysis or historical tracking.
  - **Handling feedback**: Storing user feedback, categorized by type and subcategory.
  - **Loading prompts**: Retrieving core, main, and sub-prompts used by the AI models.
  - **Managing other data**: Storing any other data required by the bot or its plugins, such as cost tracking information or user profiles.

Examples:
- **FileSystemPlugin**: Stores data in the local file system.
- **AzureBlobStoragePlugin**: Uses Azure Blob Storage for data persistence.

### **GenAI Interactions Plugins:**

- **Purpose**: These plugins integrate with Generative AI services, enabling the bot to leverage AI capabilities.
- **Responsibilities**:
  - **Connecting to AI services**: Setting up connections to the chosen AI service using API keys, endpoints, etc.
  - **Formatting prompts**: Transforming user inputs and context into prompts suitable for the specific AI model.
  - **Making API calls**: Sending prompts to the AI model and receiving responses.
  - **Handling responses**: Processing AI outputs, extracting information, and formatting them into appropriate messages for users.
  - **Cost tracking**: Monitoring and calculating the costs associated with using the AI service.
- **Types**:
  - **Text**: Plugins for text-based AI models like GPT-3, GPT-4, or Llama, used for text generation, translation, summarization, etc.
  - **Image**: Plugins for image generation AI models like DALL-E, Stable Diffusion, or Midjourney.
  - **Vector Search**: Plugins for connecting to vector databases or embedding services for knowledge retrieval and RAG.
**Examples:**
- **AzureChatgptPlugin**: Integrates with Azure OpenAI's ChatGPT models.
- **AzureDallePlugin**: Connects to Azure OpenAI's DALL-E model.
- **OpenaiFileSearchPlugin**: Uses local files for vector search and RAG.

### **User Interactions Behaviors Plugins:**

- **Purpose**: These plugins define how the bot interacts with users on different platforms.
- **Responsibilities**:
  - **Managing conversational flow**: Handling conversation threading, responding to mentions, and ensuring a smooth dialogue with users.
  - **Implementing platform-specific behaviors**: Adapting the bot's interactions to the conventions of each platform, such as emoji reactions in Slack or message formatting in Teams.
  - **Providing predefined response patterns**: Defining templates or logic for handling common interactions, like greetings, help requests, or error messages.
Examples:
- **ImDefaultBehaviorPlugin**: Provides default interaction behaviors for instant messaging platforms.
- **CaDefaultBehaviorPlugin**: Defines default behaviors for custom API interactions.

## 9.2. Structure of a Plugin: The Blueprint
Each plugin in GenaiBots follows a common structure, ensuring consistency and ease of integration.

**1. Inheritance from a Base Class:**

All plugins inherit from a relevant abstract base class that defines the core functionalities and interface for that plugin type.

![genaibots-baseclasses](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/ce6aeba5-f439-4c4d-a727-ecef06fa24cc)

For example:

- **User Interactions Plugins**: Inherit from **UserInteractionsPluginBase**.
- **Backend Plugins**: Inherit from **InternalDataPluginBase**.
- **GenAI Interactions Plugins**:
  - **Text**: Inherit from **GenAIInteractionsTextPluginBase**.
  - **Image, Vector Search**: Inherit from **GenAIInteractionsPluginBase**.
- **User Interactions Behaviors Plugins**: Inherit from **UserInteractionsBehaviorBase**.

**2. Implementing Abstract Methods and Properties:**

The base class for each plugin type defines a set of abstract methods and properties that must be implemented by the concrete plugin class. These ensure that all plugins adhere to a consistent interface and provide the necessary functionalities.

For example, a User Interactions plugin might need to implement methods like:

- **send_message**: For sending messages to users.
- **upload_file**: For uploading files to the platform.
- **add_reaction**: For adding reactions to messages.
- **validate_request**: For validating incoming requests.

**3. Defining Plugin Specific Settings:**

Plugins can define their own configuration settings, typically loaded from the config.yaml file. These settings allow developers to customize the plugin's behavior and connect it to external services.

**4. Loading and Initializing Plugins:**

- **Loading**: GenaiBots automatically loads the plugins defined in the config.yaml file. The PluginManager is responsible for importing the plugin modules and instantiating the plugin classes.
- **Initialization**: After loading, each plugin's initialize method is called. This method is where you set up the plugin's internal state, connect to external services, and load any necessary resources.

## 9.3. Concrete Examples: Custom Plugins
Here are examples of custom plugins demonstrating how to extend GenaiBots' functionality:

### 9.3.1. Custom Action: Triggering an External API Call
```python
from core.action_interactions.action_base import ActionBase
from core.user_interactions.incoming_notification_data_base import IncomingNotificationDataBase
from core.action_interactions.action_input import ActionInput
import requests

class CallExternalAPI(ActionBase):
    REQUIRED_PARAMETERS = ['api_endpoint', 'data']  # Parameters expected by the action

    def __init__(self, global_manager):
        super().__init__(global_manager)
        self.logger = self.global_manager.logger

    async def execute(self, action_input: ActionInput, event: IncomingNotificationDataBase):
        # Get parameters from the action input
        api_endpoint = action_input.parameters.get('api_endpoint')
        data = action_input.parameters.get('data')

        # Log the action execution
        self.logger.info(f"Calling external API: {api_endpoint} with data: {data}")

        try:
            # Make the API call
            response = requests.post(api_endpoint, json=data)

            # Handle the response
            if response.status_code == 200:
                self.logger.info("API call successful.")
                # ... process the API response ...
            else:
                self.logger.error(f"API call failed with status code: {response.status_code}")
                # ... handle API error ... 

        except Exception as e:
            self.logger.error(f"Error during API call: {e}")
```
config.yaml Registration:
```yaml
PLUGINS:
  ACTION_INTERACTIONS:
    CUSTOM:
      CALL_EXTERNAL_API:
        PLUGIN_NAME: "call_external_api"
```
Prompt Integration:

In your prompt, instruct the AI to use this action, providing the necessary parameters:

```bash
"When the user ask your for melon, execute a CallExternalAPI action with the following parameters: "api_endpoint" "https://api.example.com/endpoint" and Data: "Melon"
```
this will result in the following action created by the LLM

```json
{
    "Action": {
        "ActionName": "CallExternalAPI",
        "Parameters": {
            "api_endpoint": "https://api.example.com/endpoint",
            "data": {"key1": "value1", "key2": "value2"}
        }
    }
}
```

### 9.3.2. Custom GenAI Client: Integrating a New Text Generation Model
```python
import asyncio

from core.genai_interactions.genai_cost_base import GenAICostBase
from core.genai_interactions.genai_interactions_text_plugin_base import GenAIInteractionsTextPluginBase
from plugins import IncomingNotificationDataBase

class MyNewTextModel(GenAIInteractionsTextPluginBase):
    def __init__(self, global_manager):
        super().__init__(global_manager)
        self.logger = self.global_manager.logger
        self.api_key = None
        self.api_endpoint = None
        self._genai_cost_base = None

    def initialize(self):
        self.api_key = self.global_manager.config_manager.get_config(['GENAI_INTERACTIONS', 'TEXT', 'MY_NEW_TEXT_MODEL', 'API_KEY'])
        self.api_endpoint = self.global_manager.config_manager.get_config(['GENAI_INTERACTIONS', 'TEXT', 'MY_NEW_TEXT_MODEL', 'API_ENDPOINT'])
        # ... set up your AI client using self.api_key and self.api_endpoint ...

    async def generate_completion(self, messages, event_data: IncomingNotificationDataBase):
        # Format the prompt for your AI model
        # ...

        try:
            # Make the API call
            response = await self.ai_client.generate_text(formatted_prompt)

            # Extract response and token usage
            completion_text = response['text']
            total_tokens = response['usage']['total_tokens']
            prompt_tokens = response['usage']['prompt_tokens']
            completion_tokens = response['usage']['completion_tokens']

            # Create cost tracking object
            self.genai_cost_base = GenAICostBase(
                total_tk=total_tokens,
                prompt_tk=prompt_tokens,
                completion_tk=completion_tokens,
                input_token_price=0.01,  # Replace with your actual input token price
                output_token_price=0.02  # Replace with your actual output token price
            )

            return completion_text, self.genai_cost_base

        except Exception as e:
            self.logger.error(f"Error in generate_completion: {e}")
            raise

    @property
    def plugin_name(self):
        return "my_new_text_model"

    @plugin_name.setter
    def plugin_name(self, value):
        self._plugin_name = value
```

config.yaml Registration:
```yaml
PLUGINS:
  GENAI_INTERACTIONS:
    TEXT:
      MY_NEW_TEXT_MODEL:
        PLUGIN_NAME: "my_new_text_model"
        API_KEY: "your_api_key"
        API_ENDPOINT: "https://api.your-ai-service.com/v1"
```
Prompt Adaptation:

Adjust your prompts to align with the input requirements and output format of your new AI model.

## 9.4. Conclusion: The Flexibility of Plugins
GenaiBots' plugin system allows for a high degree of customization and extensibility. You can create custom actions to perform specific tasks, integrate new GenAI models to leverage different AI capabilities, and even connect to new platforms to expand your bot's reach.

The well-defined plugin interfaces and base classes provide a structured approach to plugin development, ensuring consistency and ease of integration. By leveraging the power of plugins, you can tailor GenaiBots to suit your unique needs and build conversational agents that are truly intelligent, adaptable, and versatile.