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
### 9.3.1. Custom Action Group Creation
This guide provides step-by-step instructions on creating a new custom action group and custom actions within PyCharm for Azure-based applications.

**Creating a New Custom Action Group**
1. Create the Directory Structure:

Under plugins/action_interactions/custom, create a new directory named after your custom action group (e.g., template_actiongroup).

![image](https://github.com/user-attachments/assets/37010757-7daf-4a2c-b4a1-fd7febe6fee9)

2.Add an empty __init__.py file to initialize the module.

3. Create Subdirectories:

Inside the template_actiongroup directory, create a subdirectory named actions and add another __init__.py file.

4. Create the Custom Action Group File:

Within the actions subdirectory, create a Python file with the same name as the custom directory (e.g., template_actiongroup.py).

5. Adapt the Template:
 
Adapt the provided template to match the name of the group:
Convert the group name to CamelCase followed by the word 'Plugin' (e.g., TemplateActiongroupPlugin).
In the plugin_name method, return the name of the group (e.g., 'template_actiongroup').

```python
from core.action_interactions.action_interactions_plugin_base import ActionInteractionsPluginBase
from utils.logging.logger_loader import logging
from pathlib import Path

class TemplateActiongroupPlugin(ActionInteractionsPluginBase):
    def initialize(self):
        # Create a collection of available actions
        base_directory = Path(__file__).parent
        actions_path = base_directory / 'actions'
        self.load_actions(str(actions_path))
        self.plugin_name = self.__class__.__name__.replace("Plugin", "")

    @property
    def plugin_name(self):
        return "template_actiongroup"

    @plugin_name.setter
    def plugin_name(self, value):
        self._plugin_name = value
```
5. Update the config.yaml:
Update the config.yaml to reference the new action group using the YAML syntax conventions:

```yaml
PLUGINS:
  ACTION_INTERACTIONS:
    DEFAULT:
      MAIN_ACTIONS:
        PLUGIN_NAME: "main_actions"
    CUSTOM:
      IMAGES:
        PLUGIN_NAME: "images"
      VECTOR_SEARCH:
        PLUGIN_NAME: "vector_search"
      INCIDENT_MANAGEMENT:
        PLUGIN_NAME: "incident_management"
      AZURE:
        PLUGIN_NAME: "azure"
      SLACK_ACTIONS:
        PLUGIN_NAME: "slack_actions"
      TEMPLATE_ACTIONGROUP:
        PLUGIN_NAME: "template_actiongroup"
```
### 9.3.2. Creating a Custom Action

1. Create a New Custom Action:

Within the actions subdirectory, create a new Python file for your custom action.

![image](https://github.com/user-attachments/assets/37091f4f-fadb-4353-9da3-dcb0ba65c148)

2. Base Your Custom Action on the Provided Template:

```python
from core.action_interactions.action_base import ActionBase
from core.user_interactions.incoming_notification_data_base import IncomingNotificationDataBase
from core.action_interactions.action_input import ActionInput
import copy

class MyactionCustom(ActionBase):
    def __init__(self, global_manager):
        from core.global_manager import GlobalManager
        self.global_manager : GlobalManager = global_manager
        self.user_interactions_text_plugin = None
        self.logger = self.global_manager.logger

        # Dispatchers
        self.instant_messaging_dispatcher = self.global_manager.user_interactions_instant_messaging_dispatcher
        self.genai_interactions_text_dispatcher = self.global_manager.genai_interactions_text_dispatcher
        self.backend_internal_data_processing_dispatcher = self.global_manager.backend_internal_data_processing_dispatcher

    async def execute(self, action_input: ActionInput , event: IncomingNotificationDataBase):

        # YOUR CODE HERE
        # HOW TO LOG
        self.logger.info("This is an info log")
        # HOW TO SEND A MESSAGE TO THE USER, BY DEFAULT IS_INTERNAL is False and send the message to the user
        await self.instant_messaging_dispatcher.send_message(event=event, message="This is a message", message_type="text")
        # HOW TO SEND A MESSAGE TO THE INTERNAL CHANNEL
        await self.instant_messaging_dispatcher.send_message(event=event, message="This is a message", message_type="text", is_internal=True)
        
        # YOU CAN SEND A MESSAGE AS A COMMENT IN THE THREAD FOR AUTOMATED RESPONSES FOR EXAMPLE
        await self.instant_messaging_dispatcher.send_message(event=event, message="This is a message", message_type="comment")
        
        # YOU CAN ALSO SEND A TEXT BLOCK
        await self.instant_messaging_dispatcher.send_message(event=event, message="This is a code block", message_type="codeblock", title="Code block title")
        
        # HERE IS AN EXAMPLE OF HOW TO USE THE GENAI DISPATCHER TO SEND A MESSAGE TO THE GENAI PLUGIN
        event_copy = copy.deepcopy(event)
        event_copy.text = "This is a message to the GenAI plugin"
        await self.genai_interactions_text_dispatcher.trigger_genai(event=event_copy)
```

### 9.3.3. Interacting with Users or the Language Model

**How to send a message to the user**

To send a message using the dispatcher, use the following code snippet:

```python
self.instant_messaging_dispatcher.send_message(
    event=event,
    message=message,
    message_type="comment",
    is_internal=True
)
```
**Parameters:**
- **event:**

**Purpose:** The event parameter is an object that contains metadata about the ongoing interaction. It includes information such as the user who triggered the event, the channel in which the interaction is occurring, and any additional context related to the conversation.
Usage: This object is crucial for ensuring that the message is sent to the correct location and maintains the context of the conversation.

- **message:**

**Purpose:** The message parameter is a string that represents the content of the message you want to send.
**Usage:** This is the actual text that will be delivered to the user or to the internal channel, depending on the is_internal setting.

- **message_type:**

**Purpose:** The message_type parameter defines how the message should be formatted or displayed. GenaiBots supports several types:
* text: The default message type, which sends plain text.
* comment: Displays the message in a comment-style block, often used for secondary or less prominent information.
* codeblock: Renders the message as a block of code. This is particularly useful for sharing code snippets or formatted text.
Usage: Choose the message type based on the content and context of the message. For example, use codeblock when sending a code snippet or structured text that needs clear formatting.

- **title (optional):**

**Purpose:** The title parameter is an optional string that provides a title for the codeblock message type.
**Usage:** When using message_type="codeblock", you can specify a title to give a brief description or label for the code block. This title will be displayed above the code block to give users context.

- **is_internal:**

**Purpose:** The is_internal parameter is a boolean that determines where the message will be sent.
* **False:** Sends the message to the current conversation thread with the user. This is the default setting and should be used for direct user communication.
* **True:** Sends the message to the "mind" channel, an internal channel where the bot's thought process or internal actions are logged. This is useful for logging actions or thoughts that do not need to be visible to the end user.
**Usage:** Use is_internal=True for internal logging and debugging, and is_internal=False when you want to communicate directly with the user.

**How to send a message to the Language Model (LLM):**

```python
import copy

event_copy = copy.deepcopy(event)
event_copy.text = "Hello LLM, here's some new data for you! XXXXXX"
await self.genai_interactions_text_dispatcher.trigger_genai(event=event_copy)
```

Make a copy of the event object, replace the text with the result of a script or command, and invoke the trigger_genai of the genai_interactions_text_dispatcher.

## 9.4. Conclusion: The Flexibility of Plugins
GenaiBots' plugin system allows for a high degree of customization and extensibility. You can create custom actions to perform specific tasks, integrate new GenAI models to leverage different AI capabilities, and even connect to new platforms to expand your bot's reach.

The well-defined plugin interfaces and base classes provide a structured approach to plugin development, ensuring consistency and ease of integration. By leveraging the power of plugins, you can tailor GenaiBots to suit your unique needs and build conversational agents that are truly intelligent, adaptable, and versatile.