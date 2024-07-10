GenaiBots' power and flexibility stem from its well-defined architecture, which seamlessly integrates various components to create intelligent and adaptable conversational agents. This page provides an overview of the architectural design, outlining the interactions between key modules and their roles in the framework.

![genaibots-architecture2](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/2aedc464-ae33-4cbd-b302-8227a5b1890e)

## 5.1 Architectural Overview

![genaibots-architecture](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/0df9f16c-902a-4df7-8196-20ed95603903)

- **User Interface**: This represents the various platforms through which users interact with the bot, such as Slack, Teams, or custom applications using the Generic API.
- **User Interactions Module**: This module receives and processes user inputs from the User Interface, extracting relevant information and routing it to the appropriate handlers.
- **User Interaction Behaviors Module**: This module defines and manages the bot's interaction patterns on different platforms, ensuring platform-specific conventions and a consistent user experience.
- **GenAI Interactions Module**: This module encapsulates the functionalities of Generative AI, integrating with various AI models for text generation, image creation, and vector search.
- **Actions Module**: This module defines and executes the specific tasks the bot can perform, both default actions and custom actions implemented by developers.
- **Prompt Manager**: This module loads and manages the bot's prompt structure (Core Prompt, Main Prompt, Subprompts), providing the AI models with clear instructions and context.
- **Backend Data Management**: This component handles the storage and retrieval of internal data, including session information, messages, feedback, and prompts.
- **Configuration Manager**: This module loads and manages the bot's configuration settings from the config.yaml file and environment variables.

  - User input is received from the User Interface.
  - The User Interactions Module processes the input and routes it to the User Interaction Behaviors Module.
  - The User Interaction Behaviors Module determines the appropriate interaction pattern and potentially triggers actions or responses.
  - User input and context are passed to the GenAI Interactions Module.
  - The GenAI Interactions Module selects the appropriate AI model based on the task and configuration.
  - The selected AI model processes the input and generates a response, potentially including action objects.
  - The Actions Module executes the generated actions or custom actions triggered by the User Interaction Behaviors Module.
  - The Prompt Manager provides prompts and contextual information to the AI models.
  - The Backend Data Management component handles data persistence and retrieval.
  - The Configuration Manager provides configuration settings to all modules.

# Main Modules: A Deep Dive
![genaibots-codeanalysis](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/28c6e9e5-e28f-471d-b2b0-24f0c73dc94c)


## 5.2 User Interactions Module: The Gateway to Conversation
The User Interactions Module serves as the entry point for all user interactions. Its primary functions include:

Receiving and Validating User Inputs: The module receives messages and events from the user interface, ensuring their authenticity and validity. It performs checks like signature validation for Slack requests or token authentication for Teams messages.

**Preprocessing User Inputs**: The module processes raw user inputs, extracting relevant information like:

- **Text extraction from complex structures**: It can parse and extract text from various message formats, including rich text, code blocks, and file attachments.
- **URL and Slack link analysis**: The module can extract URLs and Slack links from messages, and based on configuration, fetch and contextualize content from these links.
- **Image and file processing**: It handles image uploads and other file attachments, converting them into formats suitable for AI processing or storage.
- **Routing Inputs to Appropriate Handlers**: Based on the platform origin, the type of input, and the bot's configuration, the module routes user inputs to the relevant behavior handler within the User Interactions Behaviors module.

## 5.3 User Interaction Behaviors Module: Orchestrating Interaction Patterns
The User Interaction Behaviors module defines and manages how the bot interacts with users on different platforms. Its responsibilities include:

**Enforcing Platform-Specific Conventions**: This module ensures that the bot interacts with users according to the conventions of each platform. It handles aspects like:

- **Threading**: Correctly participating in existing threads or initiating new threads as needed to maintain a clear conversational flow.
- **Reactions**: Using platform-specific reactions (like emoji reactions in Slack) to provide real-time feedback on the bot's status or acknowledge user inputs.
- **Implementing Predefined Behaviors**: The module incorporates predefined logic for handling common interaction patterns, such as:
  - **Greeting new users**: Welcoming new users to the channel or conversation.
  - **Responding to help requests**: Providing information about the bot's capabilities and instructions on how to use its features.
  - **Handling invalid input or errors**: Guiding users on how to correct errors or rephrase their requests.
  - **Triggering Actions**: This module can trigger the execution of specific actions based on predefined conditions or triggers within the conversational flow. 

This allows the bot to proactively take actions or initiate workflows based on user inputs or detected patterns.

## 5.4 GenAI Interactions Module: The AI Powerhouse

The GenAI Interactions module harnesses the power of Generative AI models to enable intelligent responses and actions. Its key functions include:

Managing AI Model Integrations: It handles the integration and configuration of various Generative AI services, allowing developers to choose the best model for their needs.

**Processing User Inputs with AI Models**: This module receives preprocessed user inputs from the User Interactions Module and feeds them to the appropriate AI model for tasks like:

- **Text generation**: Generating responses to user queries, summaries of information, or creative content.
- **Image generation**: Creating images based on text prompts or descriptions.
- **Vector search**: Retrieving relevant information from knowledge bases using semantic search techniques.
- **Handling AI Model Outputs**: The module processes the outputs from AI models, performing tasks like:

  - **Formatting responses**: Transforming the raw AI output into platform-appropriate messages, including any necessary text formatting or attachments.
  - **Cost tracking**: Monitoring and calculating the costs associated with using the AI models.

## 5.5 Actions Module: Turning Understanding into Action
The Actions Module defines and executes the specific tasks that the bot can perform based on user input and AI outputs.

**Default Actions**: GenaiBots provides a set of pre-built actions for common conversational tasks, such as:

- **User Interaction**: Sending messages to the user, asking questions, or providing feedback.
- **Observation and Thought**: Allowing the bot to reflect on its understanding of the conversation and plan its next steps.
- **Long Text Generation**: Managing the generation and delivery of lengthy responses in a structured manner.
- **Feedback Handling**: Categorizing and storing user feedback for future analysis and improvement.
- **Subprompt Calling**: Accessing and utilizing additional prompts to refine the AI's responses or trigger specific actions.
- **Custom Actions**: The framework allows developers to create and integrate custom actions, extending the bot's capabilities to handle specialized tasks. Custom actions are defined as Python classes and can interact with any part of the GenaiBots framework or external systems through APIs.

By combining default actions and custom actions, developers can create complex and sophisticated workflows, enabling their conversational agents to perform a wide range of tasks beyond simple question-and-answer scenarios.

## 5.6 Conclusion: A Foundation for Building Intelligent Agents
This exploration of GenaiBots' architecture reveals a carefully designed system that promotes modularity, flexibility, and extensibility. By clearly defining the roles and interactions of its key components, GenaiBots empowers developers to build truly intelligent and adaptable conversational agents.

This understanding of the framework's architecture will be crucial as you dive deeper into setting up and customizing GenaiBots for your specific needs. The following chapters will guide you through the practical aspects of working with the framework, from configuring your bot to creating custom plugins and actions.