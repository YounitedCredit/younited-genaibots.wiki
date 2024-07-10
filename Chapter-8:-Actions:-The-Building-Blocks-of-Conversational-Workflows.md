This chapter delves into the heart of GenaiBots' behavior: actions. Actions are the executable commands that the bot executes based on user input and AI analysis. They allow the bot to perform specific tasks, interact with external systems, and adapt its responses based on context.

## 8.1. The Anatomy of an Action
Actions are represented as JSON or YAML objects within the bot's response. The structure of an action object is uniform across all action types, ensuring consistency and ease of parsing by the GenaiBots framework.
```json
{
  "Action": {
    "ActionName": "The Action Name",
    "Parameters": {
      "parameter1name": "value",
      "parameter2name": "value"
    }
  }
}
```
**Key Components:**

- **Action**: This is a reserved word indicating that the object represents an action.
- **ActionName**: A string representing the name of the action, which must exactly match the action name defined in the framework.
- **Parameters**: A dictionary containing the parameters required for the specific action.

## 8.2. Default Actions: The Building Blocks of Conversational Workflows
GenaiBots includes a set of pre-built actions that cover essential conversational functionalities. These actions are designed to be versatile and can be incorporated into diverse workflows.

### 8.2.1. ObservationThought:

**Purpose**: This action is a mandatory step in GenaiBots' defined input/output workflow. It captures the AI model's reasoning process, providing transparency and clarity for both developers and users.

**Required Parameters:**

- **observation**: A concise and clear interpretation of the user's input, providing the AI's initial understanding of the request.
- **thought**: The AI's reflection on the user input, outlining its analysis and considerations for formulating a response.
- **plan**: A step-by-step outline of the actions the AI intends to take to address the user's request.
- **next_step**: A prediction of the AI's future actions based on potential user responses or expected changes in the conversation's context.

Prompt Example:
This special action is used in the core_prompt.txt, and will always be triggered by any bot answer (except if you want to change that).

You can customize the verbosity / specificity of this output, keep in mind that this specific answer help the bot performing well.

```text
If the user asks for a complex explanation, generate an ObservationThought action outlining your understanding of the request, your plan to address it (including breaking down the explanation into multiple parts using LongText actions), and your anticipated next steps.
```
**Expected Output:**
```json
{
  "Action": {
    "ActionName": "ObservationThought",
    "Parameters": {
      "observation": "The user has requested a detailed explanation of [topic].",
      "thought": "I will provide a comprehensive explanation in multiple parts to ensure clarity and avoid overwhelming the user.",
      "plan": "1. Use a `UserInteraction` to confirm the user's request and outline the planned chapters.\n2. If the user agrees, create a `LongText` action for the first chapter.\n3. After delivering each chapter, wait for user confirmation before proceeding to the next.",
      "next_step": "Wait for user confirmation before generating the next chapter of the explanation using a `LongText` action."
    }
  }
}
```
### 8.2.2. UserInteraction:

**Purpose:** This action enables direct communication with the user, facilitating dialogue and information exchange.

**Required Parameter:**

- **value**: The message to be delivered to the user, formatted according to the platform's markdown guidelines (e.g., Slack markdown).

**Prompt Examples:**
```text
Whenever you need to directly communicate with the user, generate a UserInteraction action.
If you need to clarify the user's request, generate a UserInteraction action asking a relevant question.
```

**Expected Output:**
```json
{
  "Action": {
    "ActionName": "UserInteraction",
    "Parameters": {
      "value": "Can you please clarify what you mean by [specific term or phrase]?" 
    }
  }
}
```

### 8.2.3. LongText:

**Purpose:** This action is specifically designed for generating and delivering extended text content in a structured manner, overcoming limitations posed by token limits in single API calls.

**Required Parameters:**

- **value**: Contains the text content for the current segment of the extended text. This could be a chapter, section, or a significant portion of the full response.
- **is_finished**: A boolean value that indicates if this is the last part of the extended text. Set to false for all segments except the final one.

Prompt Examples:
```text
If the user requests detailed information that requires a lengthy response exceeding token limitations, generate a series of LongText actions, one for each logical section of the response. Ensure to set is_finished to false for each part except the last one.
If the user asks for a multi-chapter explanation, use a UserInteraction action to outline the chapters and obtain user confirmation before proceeding. If the user approves, generate a LongText action for each chapter, setting is_finished to true only for the final chapter.
```
**Expected Output (Multiple Actions):**
```json
{
  "Action": {
    "ActionName": "UserInteraction",
    "Parameters": {
      "value": "I can provide a detailed explanation divided into three chapters: Chapter 1: Introduction, Chapter 2: Core Concepts, and Chapter 3: Applications. Would you like me to proceed?"
    }
  }
},
{
  "Action": {
    "ActionName": "LongText",
    "Parameters": {
      "value": "[Chapter 1 Content]",
      "is_finished": false 
    }
  }
},
{
  "Action": {
    "ActionName": "LongText",
    "Parameters": {
      "value": "[Chapter 2 Content]",
      "is_finished": false
    }
  }
},
{
  "Action": {
    "ActionName": "LongText",
    "Parameters": {
      "value": "[Chapter 3 Content]",
      "is_finished": true
    }
  }
}
```json

### 8.2.4. Feedback:

**Purpose:** This action captures and stores user feedback, enabling continuous improvement and adaptation of the bot's responses and actions.

**Required Parameters:**

- **Category**: The general category of feedback, aligning with the DetectedMessageType or set to "General" if not specifically identified.
- **SubCategory**: A more specific classification of the feedback, often tailored to the category (e.g., "Global" if general to the category, or specific issues like "Accuracy" or "Relevance").
- **Summary**: A concise and contextualized summary of the user's feedback, capturing the essence of their input and any suggested improvements.

**Prompt Examples:**
```text
If the user provides feedback on the bot's response or a specific aspect of its functionality, generate a Feedback action to capture this feedback in the categoryt "Hello", subcategory "world"

```
Expected Output:
```json
{
  "Action": {
    "ActionName": "Feedback",
    "Parameters": {
      "Category": "Hello", 
      "SubCategory": "World",
      "Summary": "The user suggested that the search results were not relevant to their query about [topic]. They recommended including more results related to [specific aspect of the topic]."
    }
  }
}
```
**Note**: the main feedback is "General" "Global". This is the default feedback loop, and this feedback is always loaded at the beginning of any conversation. If you don't want to use this feedback, specify in your main_prompt that the bot must never use general global feedback.

### 8.2.5. GetPreviousFeedback:

**Purpose:** This action retrieves previously stored feedback based on specified categories and subcategories, allowing the bot to learn from past user interactions.

**Required Parameters:**

- **Category**: The general category of feedback to retrieve.
- **SubCategory**: The specific subcategory of feedback within the chosen category.

Prompt Examples:
```text
If the user asks a question that has received feedback in the past, generate a GetPreviousFeedback action to retrieve that feedback and inform your current response.
Before addressing a request related to a specific category, generate a GetPreviousFeedback action with the category and "Global" subcategory to retrieve general feedback on that category and potentially incorporate it into your response.
```

**Expected Output:** This action doesn't directly produce an output to the user. It is used internally to inform the bot's reasoning and response generation.

### 8.2.6. CallSubprompt:

**Purpose:** This action triggers the retrieval of a subprompt based on specific categories and subcategories, enabling the bot to access more contextually relevant instructions.

**Required Parameters:**

- **value**: The name of the subprompt to retrieve.
- **feedback_category (Optional)**: The general category of feedback associated with the subprompt, used for feedback coupling.
- **feedback_subcategory (Optional)**: The specific subcategory of feedback associated with the subprompt, used for feedback coupling.

Prompt Examples:
```text
If the conversation requires specialized instructions for handling a specific topic or workflow, generate a CallSubprompt action to retrieve the relevant subprompt.
When dealing with a user request related to a specific category, generate a CallSubprompt action with the relevant subprompt name and feedback category/subcategory. This will retrieve the subprompt and any associated feedback to guide the AI's response.
```
**Expected Output:** Like GetPreviousFeedback, this action doesn't directly produce an output to the user but is used internally to inform the bot's behavior and responses.

### 8.2.7. GenerateText:

**Purpose:** This action allows for dynamic selection of a generative AI model for text generation based on the context of the conversation.

**Required Parameters:**

- **model_name**: The name of the generative model to be used for the request (e.g., "azure_chatgpt," "azure_mistral," "vertexai_gemini").
- **input**: A detailed query or instruction formatted for the target generative AI model.

**Optional Parameters:**

- **main_prompt**: Specifies the name of a prompt file that should be used as system instructions for the target model. This parameter is used only if the user explicitly requests the use of a custom main prompt.
- **conversation**: A boolean value (default: False) indicating whether the conversation history should be sent to the target model.
- **context**: Additional custom context that can be used by the target model.

**Prompt Examples:**
```text
If the user explicitly requests a response from a specific model, like "Can you ask Bard to generate a poem?", create a GenerateText action with model_name set to "vertexai_gemini" and input containing the request for a poem.
If the user asks a question about a specific topic, and previous feedback suggests that a particular model performs better in that domain, generate a GenerateText action with the model_name of that model and input containing the user's question.
```

**Expected Output:** This action doesn't directly produce an output to the user but is used internally to route the request to the specified GenAI model. The output from the selected model will be handled by the framework and delivered to the user.

### 8.2.8. BingSearch:

**Purpose:** This action allows the bot to leverage web search capabilities to retrieve information beyond its internal knowledge base.

**Required Parameters:**

- **query**: A search query formulated based on the user's request, following best practices for web search engines.
- **result_number**: The number of search results to retrieve and process.
- **user_input**: The original user input that triggered the search.

**Optional Parameter:**

- **from_snippet**: A boolean value (default: False) indicating whether the bot should select relevant URLs based on search result snippets or fetch and process the content of the top search results directly.

**Prompt Examples:**
```text
If the user asks a question that you don't have enough information to answer, generate a BingSearch action with a query based on the user's request, from_snippet set to False, a result_number of 2 or 3, and include the original user_input.
If the user explicitly asks you to search the web, generate a BingSearch action with a query reflecting their request, from_snippet set to True, a result_number of 5, and include the original user_input.
```

**Expected Output:** This action doesn't directly produce an output to the user. It triggers a web search, and the results are then processed and incorporated into the bot's subsequent responses.

### 8.2.9. VectorSearch:

**Purpose:** This action enables the bot to perform semantic search within a vector database, allowing it to access and utilize a knowledge base of embeddings.

**Required Parameters:**

- **query**: The user's query, potentially translated into English and adapted for optimal vector search retrieval.
- **index_name**: The name of the index or vector database to be searched.

**Optional Parameter:**

- **result_count**: The number of search results to retrieve (default: 3).

**Prompt Examples:**
```text
If the user asks a question and you have access to a vector database containing relevant information, generate a VectorSearch action with the user's query and the appropriate index_name.
If the user explicitly mentions a specific document or knowledge base, create a VectorSearch action with the user's query and the index_name representing that document or knowledge base.
```

**Expected Output:** This action retrieves the most relevant passages from the vector database based on the user's query. This information is then processed and incorporated into the bot's subsequent responses.

### 8.2.10. GenerateImage:

**Purpose:** This action triggers the generation of an image using a generative AI model (dalle-3 in the current version) based on a user's description.

**Required Parameters:**

- **prompt**: A text prompt describing the desired image.
- **size**: The desired dimensions of the image. Common options include "1024x1024," "1024x1792" (portrait), and "1792x1024" (landscape).

**Prompt Examples:**
```text
If the user requests an image, generate a GenerateImage action with a prompt based on the user's description. If they don't specify a size, use "1024x1024" as the default. If they mention wanting a portrait or landscape orientation, use the corresponding sizes.
```

**Expected Output:** This action returns a URL pointing to the generated image.

### 8.2.11. FetchWebContent:

**Purpose:** This action fetches the content of one or multiple web pages, allowing the bot to access and utilize online information.

**Required Parameter:**

- **url**: One or more URLs separated by commas.

**Prompt Examples:**
```text
If the user provides a URL and asks for information from it, create a FetchWebContent action with the provided URL.
If the user's request involves retrieving information from specific web pages, generate a FetchWebContent action with the corresponding URLs.
```

**Expected Output**: This action returns the content of the specified web pages, which can then be processed and incorporated into the bot's subsequent responses.

### 8.2.12. NoAction:

**Purpose:** This action is used when the AI determines that no specific action is required.

**Parameters:** This action does not require any parameters.

**Prompt Examples:**
```text
If you understand the user's message but don't need to perform any specific action, generate a NoAction action.
```
**Expected Output:** This action doesn't produce any output or trigger any functionality. It serves as a placeholder in the bot's response, indicating that no further action is needed.

## 8.3. Action Execution: Turning Intent into Action

Actions are triggered and executed by the **ActionInteractionsHandler** within the GenaiBots framework. The handler:

1. Parses the bot's response: It reads the bot's response in JSON or YAML format.
2. Identifies action objects: It extracts all action objects from the response.
3. Looks up the corresponding action class: It finds the Python class implementing the specific action based on the ActionName.
4. Instantiates the action class: It creates an instance of the action class.
5. Calls the execute method: It calls the execute method of the action instance, passing the action parameters and relevant context from the conversation.
6. The execute method of each action class contains the logic for performing the action.

## 8.4. Conclusion: The Power of Actionable AI
This chapter has provided a deep dive into the world of actions within GenaiBots, highlighting their importance in driving the bot's intelligence and adaptability. By understanding the various default actions and the structure of action objects, you can leverage the framework's capabilities to build sophisticated conversational workflows. The ability to create custom actions further empowers you to tailor GenaiBots to address your specific needs, creating conversational agents that can perform a wide range of tasks, interact with external systems, and provide a seamless and engaging user experience.

Remember, actions are the key to unlocking the true potential of GenaiBots. By carefully designing and implementing your actions, you can craft conversational experiences that are both intelligent and actionable.