This chapter explores the core mechanisms that drive GenaiBots' intelligence and adaptability. We'll delve into its unique prompt structure, designed for optimal token usage and clarity, and its dynamic feedback system, which enables continuous learning and refinement. This chapter will also shed light on how GenaiBots uses Large Language Models (LLMs) as uniform assistants, regardless of the specific implementation of functions or actions within them.

![DALL·E-2024-07-10-14 59](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/eca4ad69-24fb-4839-bbc4-943854c556cd)

## 3.1. Prompt Structure: Guiding the AI's Thought Process
GenaiBots employs a three-tiered prompt system to guide the behavior and responses of its integrated Generative AI models. This hierarchical structure ensures efficient token utilization, clear instructions, and a focused conversational flow.

![genaibots-promptsystem](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/5400f0b1-17e2-4741-b7a5-30ae90bf6f38)

### 3.1.1. Core Prompt: Defining the Foundation
The Core Prompt serves as the foundational layer of instructions for the AI model, establishing the bot's overall functionality and the expected workflow for interactions. It outlines:

- **General Interaction Behaviors**: The Core Prompt defines high-level guidelines for how the bot should interact with users. This includes aspects like:

  - **Response Format**: The Core Prompt instructs the model on the expected format for its responses, whether JSON or YAML. It specifies the structure of the response, ensuring consistent and predictable output that can be easily parsed by the framework.
  - **Response Pattern**: GenaiBots encourages a specific response pattern, typically involving an "Observation," "Thought," "UserInteraction," and "Actions" sequence. This structured approach helps the AI model organize its responses and maintain a logical flow within conversations.
  - **Language Guidelines**: The Core Prompt may specify language preferences for different parts of the bot's response. For example, it might instruct the model to use English for actions and the user's language for direct communication, ensuring clarity and ease of understanding.

- **Input Processing Instructions**: The Core Prompt guides the model on how to interpret and process user input, including:
  - **Input Format Recognition**: It instructs the AI on how to recognize and extract relevant information from different input formats, such as text, files, and images.
  - **Contextualization**: The Core Prompt can provide guidelines for understanding the context of user requests, considering factors like the conversation history, the user's profile, or the platform of origin.

- **Action Framework**: The Core Prompt introduces the concept of actions and their role in the framework, outlining the structure of action objects and their parameters. This ensures that the AI model understands how to generate actions that can be executed by GenaiBots.

![genaibots-coreprompt](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/92150bd7-dca2-4b57-a96c-6f732a8ac8cd)

The Core Prompt remains functionally unchanged, providing a consistent foundation for all interactions, regardless of the specific use case or context.

### 3.1.2. Main Prompt: Specifying the Bot's Purpose
The Main Prompt builds upon the Core Prompt, providing more specific instructions tailored to the bot's intended purpose and area of expertise. It outlines:

- **Bot Specialization**: The Main Prompt defines the bot's area of specialization, clarifying its role and capabilities. For example, it might specify that the bot is a customer support assistant, a code review bot, or a cybersecurity expert.

- **Domain-Specific Knowledge**: The Main Prompt can include information about the bot's domain of knowledge, providing the AI model with relevant context and background information. This can include definitions, facts, or guidelines related to the bot's area of expertise.

- **Workflow Guidance**: The Main Prompt can provide additional instructions about the specific workflow the bot should follow within its domain. This might include:

- **Specific Questions to Ask**: The prompt can suggest questions the bot should ask users to gather more information or clarify their needs.
- **Prioritization of Actions**: The prompt can indicate which actions the bot should prioritize based on user input or context.
- **Escalation Procedures**: For complex scenarios, the Main Prompt can guide the bot on when and how to escalate the conversation to a human agent.

The Main Prompt can be customized for different use cases, allowing developers to create bots with specific expertise and tailor their behavior to specific tasks or domains.

### 3.1.3. Sub Prompts: Adding Contextual Instructions
Sub Prompts are complementary prompts that can be invoked within specific workflows to provide more targeted instructions. They serve to:

Enhance Contextual Understanding: Sub Prompts add further layers of context-specific information to the AI model's instructions. This can help the bot better understand the nuances of the user's request within a specific workflow.

Trigger Specific Actions: Sub Prompts can be used to guide the AI model towards generating specific actions based on the current context. For example, a subprompt might be invoked when the user expresses a particular need or when the conversation reaches a certain stage in a workflow.

Refine Responses: Sub Prompts can be used to refine the bot's responses, adding specific details, providing more elaborate explanations, or adjusting the language style based on the context.

The flexibility of Sub Prompts allows developers to create highly dynamic and context-aware conversational flows, guiding the AI model's behavior and responses based on the specific needs of each interaction.

## 3.2. Feedback System: Continuous Learning and Improvement
GenaiBots features a categorized feedback system that allows for ongoing improvement and refinement of the bot's responses and actions. This feedback mechanism:

- **Captures User Feedback**: The bot can be programmed to actively solicit feedback from users, either periodically or at specific points within a conversation. This feedback can include ratings, suggestions, or more detailed explanations of what worked well and what could be improved.
- **Categorizes Feedback**: The feedback system categorizes user input based on:
  - **DetectedMessageType**: This indicates the general category of feedback, such as "General," "BingSearch," "LongText," or specific action names.
  - **SubCategory**: This provides a finer level of classification, further specifying the nature of the feedback. For example, feedback on "LongText" could have subcategories like "Too Short," "Too Long," "Not Relevant," etc.
  - **Stores Feedback for Analysis**: The categorized feedback is stored, allowing developers to analyze it and identify areas where the bot can be improved. This data can be used to:

- **Refine Prompts**: Feedback related to the bot's responses can be used to improve the Core Prompt, Main Prompt, or Sub Prompts, providing the AI model with clearer instructions and more relevant context.
- **Adjust Actions**: Feedback related to the bot's actions can help identify areas where actions need to be modified, added, or removed to better meet user needs.
- **Improve Accuracy**: By analyzing feedback patterns, developers can identify recurring issues or areas where the bot frequently misunderstands user intent, enabling targeted improvements to the bot's logic and AI models.
- **Enables Dynamic Prompt Adaptation**: In certain scenarios, GenaiBots can dynamically incorporate feedback into the prompts provided to the AI model. This allows the bot to adapt its responses and actions on-the-fly, incorporating user preferences or insights from previous interactions to improve the current conversation.

![genaibots-feedback1](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/77b40af0-bcec-44b6-b906-b52e147fea3b)

![genaibots-feedback2](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/e94212ba-5ad0-4e7a-87c8-9a826aaffe33)

The feedback system is a key element of GenaiBots' adaptability. It provides a mechanism for continuous learning and improvement, ensuring that the bot stays relevant, accurate, and responsive to user needs over time.

## 3.3. Integrating Custom Actions: Extending the Bot's Capabilities
One of GenaiBots' strengths lies in its ability to seamlessly integrate custom actions, expanding the bot's capabilities beyond the pre-built functionalities. The process of adding custom actions is straightforward:

- **Implement the ActionBase Class**: Developers create a new Python class that inherits from the ActionBase class. This class serves as the blueprint for the custom action.
- **Define Required Parameters**: Each custom action needs to define the parameters it expects. These parameters will be provided by the AI model when generating an action object. Clear parameter definitions ensure that the AI model can correctly instruct the bot to execute the custom action.
- **Implement the execute Method**: This method defines the logic of the custom action. It receives the action parameters and any relevant context from the conversation, and it executes the desired functionality. This could involve interacting with users, processing data, communicating with external systems, or any other task required by the use case.

Once the custom action is defined, it can be:

- **Made Available to the AI Model**: The custom action can be seamlessly integrated into the bot's prompt system. Developers can add instructions to the Core Prompt, Main Prompt, or Sub Prompts, informing the AI model about the new action, its purpose, and its parameters.

- **Invoked through AI-Generated Responses**: The AI model, guided by the prompt instructions, can then generate action objects that trigger the execution of the custom action.

This simple yet powerful mechanism allows developers to rapidly extend GenaiBots' functionalities, adapting it to a wide range of specific tasks and workflows. The uniformity of action structures, regardless of their implementation, ensures that LLMs can be used as consistent assistants, seamlessly orchestrating diverse functionalities within the GenaiBots framework.

## 3.4. Bot Response Structure: Uniformity and Actionable Outputs
GenaiBots promotes a structured approach to bot responses, ensuring consistent and actionable outputs. This structure typically involves:

**Observation and Thought**: The bot begins its response by sharing its observations about the user input and its thought process for determining the next steps. This provides transparency into the bot's reasoning, fostering trust with users.

**User Interaction**: The bot then engages in direct communication with the user, often using a UserInteraction action. This could involve providing feedback, asking clarifying questions, or delivering part of the requested information.

**Actions**: The bot's response includes a series of actions encoded in JSON or YAML format. Each action object specifies the action's name and its parameters. These actions are executed by the GenaiBots framework, triggering specific functionalities based on the AI's understanding of the user's needs.

![frameworkstructure](https://github.com/YounitedCredit/younited-genaibots/assets/3496647/85a512d4-4824-4bb1-9879-2fbb1ede6090)

This structured approach allows for:

- **Uniformity Across Implementations**: Regardless of the specific actions or functions implemented within the framework, the bot's responses follow a consistent pattern, facilitating easy parsing and action execution.

- **LLMs as Universal Assistants**: By abstracting the implementation details of actions, GenaiBots allows developers to treat LLMs as universal assistants. The AI model focuses on understanding user intent and generating a series of structured actions, while the framework handles the execution of those actions, regardless of their complexity or integration requirements.

This approach enhances the framework's flexibility, allowing developers to focus on building high-level conversational flows and leveraging the power of LLMs to drive intelligent and adaptable bot behavior.

This chapter delves into the inner workings of GenaiBots, highlighting the framework's unique prompt structure, its feedback system for continuous learning, and its mechanism for integrating custom actions. The structured response format and the use of LLMs as universal assistants further showcase GenaiBots' strength as a platform for building complex, intelligent, and adaptable conversational agents.