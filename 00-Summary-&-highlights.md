# GenaiBots: Building Intelligent, Adaptable, and Observable Conversational Agents

Traditional chatbot frameworks often struggle with the dynamic and nuanced nature of real-world conversations.  Relying on predefined responses and rigid decision trees, they lack the adaptability to handle unforeseen inputs or engage in truly meaningful dialogues.  Furthermore, they often lack the tools for effectively monitoring bot performance and ensuring quality interactions.  This limitation hinders the creation of conversational agents that can effectively address user needs, perform complex tasks, and provide valuable insights into user behavior and bot effectiveness.

GenaiBots is a powerful, open-source framework designed to overcome these challenges.  Built in Python using the FastAPI web framework, GenaiBots leverages the power of generative AI and a sophisticated plugin architecture to create conversational agents that are not only intelligent but also highly adaptable, extensible, and *observable*.  This framework empowers you to build multi-platform agents capable of handling complex workflows, engaging multiple users simultaneously, and providing valuable data for monitoring and improving bot performance.

With GenaiBots, you can:

* **Build Multi-Platform Agents:** Deploy a single bot that interacts seamlessly across various platforms like Slack, Microsoft Teams, and custom web applications.
* **Manage Complex Workflows:** Automate intricate, multi-step processes, integrating with external systems and services through a flexible action-based framework.
* **Handle Multi-User Conversations:**  Effectively manage conversations involving multiple participants, ensuring context is maintained and each user is addressed appropriately.
* **Monitor and Improve Quality:** Track key performance indicators (KPIs) like user mood and bot self-evaluation through the integrated ObservationThought action, providing valuable insights for continuous improvement and adaptation.
* **Control Costs:** Track token usage and associated costs in real-time, optimizing your AI interactions for maximum efficiency.
* **Extend and Customize:**  Easily add custom actions and integrate new Generative AI clients through a powerful plugin system, tailoring the bot to your specific needs.

GenaiBots offers a fresh perspective on conversational AI, providing the tools and flexibility to build agents that are truly intelligent, adaptable, observable, and ready to tackle the complexities of real-world interactions.  By focusing not just on generating responses but also on understanding and adapting to user needs and providing data-driven insights, GenaiBots helps you build conversational agents that are both effective and insightful.

## Key Features and Differentiators

GenaiBots distinguishes itself from traditional chatbot frameworks through several key features designed to empower developers and create more intelligent and adaptable conversational agents.

### Multi-Platform Agent Capabilities

GenaiBots allows you to build a single conversational agent that can interact with users across multiple platforms simultaneously. Whether your users are on Slack, Microsoft Teams, or a custom web application, a single GenaiBot agent can seamlessly manage conversations across these different channels. This unified approach simplifies bot management and ensures a consistent user experience regardless of the platform.

### Multi-User Conversation Handling

Conversations often involve multiple participants, and GenaiBots is designed to handle these scenarios effectively.  By leveraging thread management and maintaining context across multiple user inputs, GenaiBots ensures that all participants are addressed appropriately and the conversation flows smoothly.  This is especially important in collaborative environments like Slack channels or team projects.

### Subprompt System: Contextual Instructions for Dynamic Behavior

Unlike traditional chatbots with static prompts, GenaiBots utilizes a subprompt system. This allows developers to provide the AI model with contextual instructions, guiding its behavior and responses based on the specific conversation flow. Subprompts enable more dynamic and nuanced interactions, enhancing the bot's ability to adapt to different situations and user needs.

### Action-Oriented Framework: Automating Workflows and Integrations

GenaiBots moves beyond simple text generation by incorporating an action-oriented framework. "Actions" are executable commands that the bot can perform, enabling workflow automation and integration with external systems. This allows your bot to perform tasks, retrieve information, and interact with other services, making it a powerful tool for automating complex processes.

### ALM (Action Output) Mode: Structured Responses for Extensibility

GenaiBots utilizes an Action Language Model (ALM) mode, where the bot's responses are structured as JSON or YAML objects containing a series of "actions."  This structured approach provides numerous advantages:

* **Easy Parsing and Execution:** The framework can readily parse and execute the actions defined in the bot's response.
* **Extensibility:**  The structured output allows for seamless integration of custom actions.
* **Improved Traceability:** The clear definition of actions makes it easier to track the bot's behavior and understand its decision-making process.

Here's an example of an action-based response in JSON format:

```json
{
  "response": [
    {
      "Action": {
        "ActionName": "UserInteraction",
        "Parameters": {
          "value": "Please provide your email address."
        }
      }
    },
    {
      "Action": {
        "ActionName": "StoreEmail",
        "Parameters": {
          "email": "{{user_input}}" 
        }
      }
    }
  ]
}
```

### Custom Action Creation: Extending the Bot's Capabilities with Python

One of the most powerful features of GenaiBots is the ability to create custom actions using Python.  This allows developers to extend the bot's functionality beyond the predefined actions, tailoring it to specific needs.  Creating a custom action is straightforward:  you define a new Python class that inherits from the `ActionBase` class and implement the `execute` method, defining the action's logic.

Here's a simple example of a custom action:

```python
from core.action_interactions.action_base import ActionBase
from core.action_interactions.action_input import ActionInput
from core.user_interactions.incoming_notification_data_base import IncomingNotificationDataBase

class GreetUser(ActionBase):
    async def execute(self, action_input: ActionInput, event: IncomingNotificationDataBase):
        name = action_input.parameters.get("name", "User") # Get the user's name from parameters, or default to "User"
        await self.global_manager.user_interactions_dispatcher.send_message(event=event, message=f"Hello, {name}!", message_type="text") # Send a greeting message
```

### Prompt Integration: Dynamically Invoking Custom Actions

Custom actions can be seamlessly integrated into prompts, enabling dynamic invocation based on context.  By including instructions and examples in your prompts, you can guide the AI model to generate responses that trigger your custom actions. This powerful feature allows you to create highly adaptable and context-aware conversational flows.


### Observability and Traceability:  Understanding the Bot's "Mind"

GenaiBots emphasizes transparency and observability by incorporating the `ObservationThought` action. This action captures the bot's reasoning process, including its observations about user input, its internal thoughts and plans, and its predictions for the next conversational step.  This provides valuable insights into the bot's decision-making, facilitating debugging, analysis, and continuous improvement.

## Architecture Overview

GenaiBots' power and flexibility stem from its modular and interconnected architecture.  This design promotes extensibility and allows for seamless integration with various platforms and services.  The framework comprises the following key modules:

**1. User Interactions Module:** This module acts as the gateway for all incoming user communications. It receives, validates, and preprocesses user inputs from various platforms (e.g., Slack, Teams, custom APIs).  Responsibilities include:

* **Input Validation:**  Verifying the authenticity and integrity of incoming requests (e.g., Slack signature verification).
* **Preprocessing:** Extracting relevant information from user messages, such as text, URLs, file attachments, and mentions.
* **Routing:** Directing the preprocessed input to the appropriate User Interaction Behaviors module based on the platform and context.

**2. User Interaction Behaviors Module:**  This module defines how the bot behaves on different platforms, ensuring platform-specific conventions are followed and providing a consistent user experience.  Key functions include:

* **Platform-Specific Logic:** Handling threading, reactions, mentions, and other platform-specific features.
* **Predefined Behaviors:** Implementing common interaction patterns like greetings, help requests, and error handling.
* **Triggering Actions:**  Initiating specific actions based on user input or predefined rules.

**3. GenAI Interactions Module:** This module is the core of the bot's intelligence, responsible for interacting with Generative AI models.  Its tasks include:

* **Model Integration:** Managing connections to various GenAI services (e.g., Azure OpenAI, Gemini).
* **Prompt Formatting:**  Transforming user inputs and context into prompts suitable for the chosen AI model.
* **API Calls and Response Handling:**  Sending prompts to the AI model, receiving responses, and processing the output.
* **Cost Tracking:** Monitoring token usage and calculating the associated costs.

**4. Actions Module:**  This module defines and executes the specific actions that the bot can perform. It includes:

* **Default Actions:** Pre-built actions for common tasks like sending messages, processing feedback, or calling subprompts.
* **Custom Actions:**  User-defined actions implemented in Python to extend the bot's capabilities.
* **Action Execution:**  The Actions module receives action objects from the GenAI Interactions module and executes them accordingly.

The following modules play a supporting role:

* **Prompt Manager:** Loads and manages the bot's prompts (Core, Main, and Sub Prompts), providing context and instructions to the GenAI models.
* **Backend Data Management:** Handles the storage and retrieval of data, such as conversation history, feedback, and prompts.
* **Configuration Manager:**  Loads and manages the bot's configuration settings from `config.yaml` and environment variables.


```
**(Include a diagram here visually depicting the interaction between these modules.  A simple flow chart or block diagram would suffice.)**
```


This architecture promotes modularity and extensibility, allowing developers to easily add new platforms, integrate different AI models, and create custom actions to tailor the bot to their specific needs.

## Plugin Ecosystem: Extending GenaiBots

GenaiBots' plugin architecture is fundamental to its flexibility and extensibility. Plugins enable seamless integration with new platforms, diverse AI models, custom behaviors, and user-defined actions. This modular approach allows developers to tailor the framework to their specific needs, creating highly specialized and adaptable conversational agents.

GenaiBots' plugins are categorized into the following families:

* **User Interactions:** These plugins manage communication with users across various platforms.  Current options include:
    * **Slack:**  Connects to Slack workspaces, enabling interactions within channels, threads, and direct messages.
    * **Teams:** Integrates with Microsoft Teams for communication within channels and chats.
    * **Custom API (Generic REST):** Offers a RESTful API for connecting with custom web applications or services, providing flexibility for integration with a wide range of platforms.

* **Backend:**  Backend plugins handle data storage and retrieval.  Options include:
    * **File System:** Stores data locally in the file system, suitable for development and smaller-scale deployments.
    * **Azure Blob Storage:** Utilizes Azure Blob Storage for scalable and reliable data persistence in cloud environments.

* **GenAI Interactions:**  These plugins integrate with Generative AI services, providing the core intelligence for the bot.  GenaiBots supports:
    * **Text Generation:**  Plugins for text-based AI models, such as:
        * **Azure ChatGPT:** Connects to Azure OpenAI's ChatGPT models.
        * **OpenAI ChatGPT:**  Integrates directly with OpenAI's ChatGPT models.
        * **Azure Commandr:** Integrates with Azure's Commandr models.
        * **Azure Mistral:** Integrates with Azure's Mistral models.
        * **Azure Llama:** Integrates with Azure's Llama models.
        * **Vertex AI Gemini:** Connects to Google Cloud's Gemini models.
    * **Image Generation:**  Plugins for AI-powered image generation, including:
        * **Azure DALL-E:** Integrates with Azure OpenAI's DALL-E model.
        * **OpenAI DALL-E:** Connects directly with OpenAI's DALL-E model.
    * **Vector Search:** Plugins for semantic search using vector databases:
        * **Azure AI Search:**  Integrates with Azure Cognitive Search for scalable vector search.
        * **OpenAI File Search:**  Provides a basic implementation using local file storage.

* **User Interaction Behaviors:** These plugins define the bot's interaction patterns on different platforms:
    * **Instant Messaging (IM) Default Behavior:** Provides standard behaviors for platforms like Slack and Teams.
    * **Custom API Default Behavior:**  Defines default behaviors for custom API integrations.

* **Action Interactions:**  These plugins define the executable actions that the bot can perform.
    * **Main Actions:**  Provides a set of default actions like `UserInteraction`, `ObservationThought`, `LongText`, etc.
    * **Custom Actions:** Allows developers to create and register their own custom actions, extending the bot's capabilities.

This rich plugin ecosystem makes GenaiBots incredibly versatile.  Developers can choose the best combination of plugins to suit their specific needs, creating highly specialized and adaptable conversational agents for a wide range of applications.

## Getting Started and Next Steps

Ready to build your own intelligent conversational agent with GenaiBots?  Getting started is simple:

1. **Installation:** Clone the GenaiBots repository and install the required dependencies using `pip install -r requirements.txt`.
2. **Configuration:**  Configure your bot's behavior, plugins, and API keys in the `config.yaml` file.  Use environment variables (`.env` file) to securely manage sensitive information like API keys.  Refer to the Configuration chapter for detailed guidance and examples.
3. **Running the Bot:**  Start the GenaiBots server using `python app.py`.

For more in-depth information and advanced customization, explore the following resources:

* **Custom Action Development:** Learn how to create and integrate your own custom actions to extend the bot's capabilities. (Link to relevant documentation)
* **Plugin Creation:**  Extend GenaiBots by developing custom plugins for new platforms, AI models, or behaviors. (Link to plugin development guide)
* **Multi-Platform Configuration:**  Configure your bot to interact with users on multiple platforms simultaneously. (Link to multi-platform configuration guide)
* **Advanced Configuration:** Dive deeper into the `config.yaml` file and learn how to fine-tune your bot's behavior and performance. (Link to advanced configuration guide)
* **Community and Support:** Join the GenaiBots community for support, discussions, and collaboration. (Link to community forum or Slack channel)

GenaiBots is an open-source project and welcomes contributions from the community.  Whether you're building a simple chatbot or a complex, multi-platform conversational agent, GenaiBots provides the foundation for creating intelligent and adaptable solutions.

## Conclusion: Building the Future of Conversational AI

GenaiBots represents a significant step forward in the evolution of conversational AI. Its unique combination of a powerful plugin architecture, dynamic subprompt system, action-oriented framework, and focus on observability empowers developers to build conversational agents that are truly intelligent, adaptable, and extensible.

By moving beyond simple text generation and embracing a workflow-driven approach, GenaiBots allows for the creation of sophisticated conversational experiences that can automate tasks, integrate with external systems, and provide valuable insights into user behavior.  The ease of creating custom actions and integrating new AI models makes GenaiBots a highly versatile platform for building conversational agents that can adapt to evolving needs and leverage the latest advancements in AI.

GenaiBots is committed to open-source development and community collaboration. We encourage developers to explore the framework, contribute to its growth, and join us in shaping the future of conversational AI.