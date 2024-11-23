# GenaiBots Configuration Guide

## Overview

GenaiBots is configured through two main files:
- `config.yaml`: Main configuration file
- `.env`: Environment variables file containing sensitive information

## Configuration Templates

To help you get started quickly, the framework provides several templates in the `templates/config/` directory:

### YAML Configuration Templates
- `config_basic_generic_rest_slack_azure_openai.yaml`: Minimal configuration using Slack with Azure OpenAI
- `config_basic_generic_rest_slack_client_openai.yaml`: Minimal configuration using Slack with OpenAI directly

### Environment Variables Template
The framework includes a comprehensive `.env.template` file that lists all possible environment variables with detailed descriptions and explanations.

This template-based approach enables you to:
1. Get started quickly with a minimal working configuration
2. Have a complete reference of all available options
3. Properly separate configuration from secrets

## Configuration Structure

GenaiBots configuration is organized into three main sections in `config.yaml`:

1. **BOT_CONFIG**: Global bot configurations
   - Basic parameters
   - General behavior
   - Default plugins

2. **UTILS**: Utility configurations
   - Logging
   - Backend services

3. **PLUGINS**: Plugin configurations
   - User interactions (Slack, Teams, Custom APIs)
   - Backend (Data storage)
   - GenAI interactions (Language and image models)
   - Behaviors
   - Action interactions

# BOT_CONFIG Section

## Overview

The `BOT_CONFIG` section defines the core behavior and settings of your bot. It controls everything from basic identity to complex behavioral patterns.

## Basic Configuration and Debug Settings

```yaml
BOT_CONFIG:
  # Bot Identification
  BOT_UNIQUE_ID: "$(BOT_UNIQUE_ID)"  

  # Debug Settings
  LOG_DEBUG_LEVEL: "$(LOG_DEBUG_LEVEL)"
```

Required environment variables:
```env
BOT_UNIQUE_ID="my-awesome-bot"       # Choose a meaningful name, especially if running multiple bots
LOG_DEBUG_LEVEL="info"               # Development: "debug", Production: "info" or higher
```

Key Points:
- BOT_UNIQUE_ID must be unique if running multiple bot instances
- LOG_DEBUG_LEVEL affects performance and should be set appropriately:
  - `debug`: Detailed information, typically of interest only when diagnosing problems
  - `info`: Confirmation that things are working as expected
  - `warning`: Indication that something unexpected happened
  - `error`: More serious problem
  - `critical`: Program may not be able to continue running

## Prompt Management

```yaml
BOT_CONFIG:
  CORE_PROMPT: "$(CORE_PROMPT)"                    
  MAIN_PROMPT: "$(MAIN_PROMPT)"                     
  LOAD_PROMPTS_FROM_BACKEND: "$(LOAD_PROMPTS_FROM_BACKEND)"  
  LOCAL_PROMPTS_PATH: "$(LOCAL_PROMPTS_PATH)"       
  LOCAL_SUBPROMPTS_PATH: "$(LOCAL_SUBPROMPTS_PATH)" 
  FEEDBACK_GENERAL_BEHAVIOR: "$(FEEDBACK_GENERAL_BEHAVIOR)"  
```

Required environment variables:
```env
CORE_PROMPT="core_prompt"                # Core behavior file name (without .txt)
MAIN_PROMPT="main_prompt"                # Main prompt file name (without .txt)
LOAD_PROMPTS_FROM_BACKEND="False"        # True for production with cloud storage
LOCAL_PROMPTS_PATH="./prompts"           # Local directory for prompt files
LOCAL_SUBPROMPTS_PATH="./subprompts"     # Local directory for subprompt files
FEEDBACK_GENERAL_BEHAVIOR="General_Global.txt"  # Feedback behavior configuration file
```

Important Considerations:
- CORE_PROMPT:
  - Defines the fundamental behavior and capabilities
  - Should remain consistent across similar bot deployments
  - Changes here affect the bot's core personality and abilities

- MAIN_PROMPT:
  - Adds domain-specific knowledge and specialization
  - Can be customized per deployment
  - Use this to specialize your bot for different use cases

- LOAD_PROMPTS_FROM_BACKEND:
  - `False`: Prompts loaded from local filesystem (good for development)
  - `True`: Prompts loaded from backend storage (recommended for production)
  - Affects how the bot retrieves its prompt files

## Bot Behavior Settings

### Message Processing Configuration
```yaml
BOT_CONFIG:
  # Message Handling
  REQUIRE_MENTION_NEW_MESSAGE: "$(REQUIRE_MENTION_NEW_MESSAGE)"       
  REQUIRE_MENTION_THREAD_MESSAGE: "$(REQUIRE_MENTION_THREAD_MESSAGE)" 
  GET_ALL_THREAD_FROM_MESSAGE_LINKS: "$(GET_ALL_THREAD_FROM_MESSAGE_LINKS)"  
```

Required environment variables:
```env
REQUIRE_MENTION_NEW_MESSAGE="False"    # Control if bot responds to all messages or only mentions
REQUIRE_MENTION_THREAD_MESSAGE="True"  # Control bot responses in threads
GET_ALL_THREAD_FROM_MESSAGE_LINKS="False"  # Process entire thread history when linked
```

Important Considerations:
- REQUIRE_MENTION_NEW_MESSAGE:
  - `True`: Bot only responds when explicitly mentioned in new messages (recommended for busy channels)
  - `False`: Bot responds to all messages (suitable for dedicated bot channels)
  - Affects bot's chattiness in main channels

- REQUIRE_MENTION_THREAD_MESSAGE:
  - `True`: Bot only responds when mentioned in thread replies (recommended default)
  - `False`: Bot responds to all thread messages
  - Critical for managing bot's participation in threaded discussions

- GET_ALL_THREAD_FROM_MESSAGE_LINKS:
  - `True`: Bot processes entire thread history when a message links to it
  - `False`: Bot only processes the specific linked message
  - Impacts context gathering and response relevance

### Queue Management
```yaml
BOT_CONFIG:
  # Queue Settings
  ACTIVATE_MESSAGE_QUEUING: "$(ACTIVATE_MESSAGE_QUEUING)"  
  ACTIVATE_USER_INTERACTION_EVENTS_QUEUING: "$(ACTIVATE_USER_INTERACTION_EVENTS_QUEUING)"
```

Required environment variables:
```env
ACTIVATE_MESSAGE_QUEUING="True"        # Enable/disable message queuing system
ACTIVATE_USER_INTERACTION_EVENTS_QUEUING="True"  # Enable/disable events queuing
```

Key Features:
- ACTIVATE_MESSAGE_QUEUING:
  - `True`: Messages are queued when bot is busy (good for high traffic)
  - `False`: New messages are ignored while bot is processing (simpler operation)
  - Affects how bot handles concurrent requests
  - Recommended `True` for production environments

- ACTIVATE_USER_INTERACTION_EVENTS_QUEUING:
  - `True`: User interaction events are queued and processed sequentially
  - `False`: Events are processed immediately
  - Critical for maintaining conversation coherence
  - Recommended to keep `True` in most cases

### Processing Controls
```yaml
BOT_CONFIG:
  # Control Markers and Settings
  BEGIN_MARKER: "[BEGINIMDETECT]"   
  END_MARKER: "[ENDIMDETECT]"       
  GET_URL_CONTENT: True             
  LLM_CONVERSION_FORMAT: "json"      
  BREAK_KEYWORD: "!STOP"            
  START_KEYWORD: "!START"           
  CLEARQUEUE_KEYWORD: "!CLEARQUEUE" 
```

Note: These settings are hardcoded in the config.yaml and don't require environment variables.

Important Features:
- Markers:
  - BEGIN_MARKER and END_MARKER: Define boundaries of bot's JSON/YAML responses
  - Critical for parsing bot outputs correctly
  - Don't modify unless you're also updating the parsing logic

- Content Processing:
  - GET_URL_CONTENT: Enables automatic URL content fetching and analysis
  - Security Consideration: Ensure proper validation if enabled

- Control Keywords:
  - BREAK_KEYWORD: Stops bot processing in current thread
  - START_KEYWORD: Resumes bot processing
  - CLEARQUEUE_KEYWORD: Clears message queue
  - Can be used by users to control bot behavior
  - Case-sensitive and should be documented for users

- Format Settings:
  - LLM_CONVERSION_FORMAT: Defines response format ("json" recommended)
  - Affects how bot structures its responses
  - Must match your processing logic

Best Practices:
1. Document control keywords for your users
2. Consider security implications of URL processing
3. Use queue management in production environments
4. Enable mentions requirement in busy channels
5. Keep thread mentions required unless specifically needed otherwise

## Default Plugins Configuration

### Core Plugin Selection
```yaml
BOT_CONFIG:
  # Default Plugins
  ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME: "$(ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME)"
  INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME: "$(INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME)"
  USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME: "$(USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME)"
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "$(GENAI_TEXT_DEFAULT_PLUGIN_NAME)"
  GENAI_IMAGE_DEFAULT_PLUGIN_NAME: "$(GENAI_IMAGE_DEFAULT_PLUGIN_NAME)"
  GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME: "$(GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME)"
  INTERNAL_QUEUE_PROCESSING_DEFAULT_PLUGIN_NAME: "$(INTERNAL_QUEUE_PROCESSING_DEFAULT_PLUGIN_NAME)"
  SESSION_MANAGER_DEFAULT_PLUGIN_NAME: "$(SESSION_MANAGER_DEFAULT_PLUGIN_NAME)"
```

Required environment variables:
```env
# Core Action and Processing
ACTION_INTERACTIONS_DEFAULT_PLUGIN_NAME="main_actions"  # Handles bot's actions and responses
INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME="file_system"  # Or "azure_blob_storage" for cloud

# Messaging and Session Management
USER_INTERACTIONS_INSTANT_MESSAGING_BEHAVIOR_DEFAULT_PLUGIN_NAME="im_default_behavior"
INTERNAL_QUEUE_PROCESSING_DEFAULT_PLUGIN_NAME="file_system_queue"
SESSION_MANAGER_DEFAULT_PLUGIN_NAME="default_session_manager"

# AI Service Selection
GENAI_TEXT_DEFAULT_PLUGIN_NAME="azure_chatgpt"  # Options: "azure_chatgpt" or "openai_chatgpt"
GENAI_IMAGE_DEFAULT_PLUGIN_NAME="azure_dalle"    # Options: "azure_dalle" or "openai_dalle"
GENAI_VECTOR_SEARCH_DEFAULT_PLUGIN_NAME="openai_file_search"
```

### Plugin Selection Guide

#### Text Generation (GENAI_TEXT_DEFAULT_PLUGIN_NAME)
- **azure_chatgpt**:
  - Use when working with Azure OpenAI Services
  - Provides enterprise-grade security and compliance
  - Better for organizations with existing Azure infrastructure
  - Required for certain compliance requirements

- **openai_chatgpt**:
  - Direct integration with OpenAI
  - Simpler setup for small projects
  - Latest model updates available immediately
  - Better for individual developers or small teams

#### Image Generation (GENAI_IMAGE_DEFAULT_PLUGIN_NAME)
- **azure_dalle**:
  - Enterprise-grade DALL-E integration
  - Consistent with Azure infrastructure
  - Better for corporate environments

- **openai_dalle**:
  - Direct DALL-E access
  - Faster access to new features
  - Simpler configuration

#### Data Processing (INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME)
- **file_system**:
  - Local storage of data
  - Perfect for development and testing
  - Simple setup and debugging
  - No cloud costs

- **azure_blob_storage**:
  - Cloud-based storage
  - Better for production environments
  - Scalable and reliable
  - Required for distributed deployments

#### Queue Processing (INTERNAL_QUEUE_PROCESSING_DEFAULT_PLUGIN_NAME)
- **file_system_queue**:
  - Local queue management
  - Good for single-instance deployments
  - Simple debugging and monitoring

### Best Practices

1. **Development Environment**:
```env
INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME="file_system"
GENAI_TEXT_DEFAULT_PLUGIN_NAME="openai_chatgpt"
INTERNAL_QUEUE_PROCESSING_DEFAULT_PLUGIN_NAME="file_system_queue"
```

2. **Production Environment**:
```env
INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME="azure_blob_storage"
GENAI_TEXT_DEFAULT_PLUGIN_NAME="azure_chatgpt"
INTERNAL_QUEUE_PROCESSING_DEFAULT_PLUGIN_NAME="file_system_queue"  # Or cloud-based queue for distributed systems
```

3. **Enterprise Environment**:
```env
INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME="azure_blob_storage"
GENAI_TEXT_DEFAULT_PLUGIN_NAME="azure_chatgpt"
GENAI_IMAGE_DEFAULT_PLUGIN_NAME="azure_dalle"
INTERNAL_QUEUE_PROCESSING_DEFAULT_PLUGIN_NAME="azure_service_bus"  # If available
```

### Important Considerations

1. **Consistency**:
   - Keep AI services consistent (all Azure or all OpenAI when possible)
   - Match storage and queue systems to your scale needs

2. **Security**:
   - Use appropriate storage plugins for sensitive data
   - Consider compliance requirements when selecting services

3. **Scalability**:
   - File system plugins are suitable for single instances
   - Cloud storage needed for distributed deployments

4. **Cost Management**:
   - Local storage is free but limited
   - Cloud services incur costs but provide scalability
   - Balance features vs. budget

# UTILS Section

## Overview

The UTILS section configures utility services like logging. It supports both local file system logging and cloud-based logging through Azure Application Insights.

## Logging Configuration

```yaml
UTILS:
  LOGGING:
    LOCAL_LOGGING:
      PLUGIN_NAME: "local_logging"
      LOCAL_LOGGING_FILE_PATH: "$(LOCAL_LOGGING_FILE_PATH)"

    AZURE_LOGGING:
      PLUGIN_NAME: "azure_logging"
      AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING: "$(AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING)"
```

Required environment variables:
```env
# Local Logging Configuration
LOCAL_LOGGING_FILE_PATH="C:\\LOGS\\GENAI_BOT.log"  # Windows path (use forward slashes for Linux)

# Azure Application Insights (if used)
AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING="InstrumentationKey=your-key;IngestionEndpoint=your-endpoint"
```

### Local Logging Configuration

Key Features:
- **LOCAL_LOGGING_FILE_PATH**:
  - Specifies where log files are stored
  - Must have write permissions for the specified directory
  - Recommended to use absolute paths
  - Consider log rotation for production use

Best Practices for Local Logging:
1. **Path Structure**:
   - Windows: `C:\\LOGS\\GENAI_BOT.log`
   - Linux: `/var/log/genaibot/bot.log`
   - Development: `./logs/bot.log`

2. **Directory Permissions**:
   - Ensure the application has write access
   - Consider log rotation policies
   - Set up proper file ownership

3. **Log Management**:
   - Implement log rotation
   - Plan for disk space management
   - Consider backup strategies

### Azure Application Insights Configuration

Key Features:
- **AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING**:
  - Enables cloud-based logging and monitoring
  - Provides advanced analytics and insights
  - Supports distributed tracing
  - Enables real-time monitoring

Best Practices for Azure Logging:
1. **Connection String Security**:
   - Never commit connection strings to source control
   - Use environment variables or secure vaults
   - Different strings for dev/prod environments

2. **Monitoring Setup**:
   - Set up alerts for critical errors
   - Configure custom metrics
   - Use proper sampling rates

3. **Cost Management**:
   - Monitor data ingestion
   - Configure sampling appropriately
   - Set up data caps if needed

### Environment-Specific Examples

1. **Development Environment**:
```env
# Simple local logging for development
LOCAL_LOGGING_FILE_PATH="./logs/genaibot-dev.log"
# Optional: Azure Insights for development
AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING="InstrumentationKey=dev-key;..."
```

2. **Production Environment**:
```env
# Production logging with proper paths
LOCAL_LOGGING_FILE_PATH="/var/log/genaibot/production.log"
# Required: Production Azure Insights
AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING="InstrumentationKey=prod-key;..."
```

3. **Testing Environment**:
```env
# Separate test logs
LOCAL_LOGGING_FILE_PATH="./logs/genaibot-test.log"
# Optional: Test environment insights
AZURE_LOGGING_APPLICATIONINSIGHTS_CONNECTION_STRING="InstrumentationKey=test-key;..."
```

### Implementation Guidelines

1. **Log Level Usage**:
   - DEBUG: Detailed information for debugging
   - INFO: General operational events
   - WARNING: Unexpected but handled events
   - ERROR: Issues that need attention
   - CRITICAL: System-breaking issues

2. **Structured Logging**:
   - Include timestamp
   - Add correlation IDs
   - Log relevant context
   - Use appropriate log levels

3. **Security Considerations**:
   - Sanitize sensitive data
   - Rotate log files
   - Secure access to log files
   - Encrypt sensitive logs

4. **Performance Impact**:
   - Configure appropriate buffer sizes
   - Use async logging when possible
   - Monitor logging impact
   - Implement proper error handling

# PLUGINS - User Interactions Section

## Overview

The User Interactions section configures how your bot communicates with users through different platforms. It supports multiple communication channels including Slack, custom REST APIs, and Microsoft Teams.

## Custom API Configuration (Generic REST)

```yaml
PLUGINS:
  USER_INTERACTIONS:
    CUSTOM_API:
      GENERIC_REST:
        PLUGIN_NAME: "generic_rest"
        GENERIC_REST_ROUTE_PATH: "/api/get_generic_rest_notification"
        GENERIC_REST_ROUTE_METHODS: ["POST"]
        GENERIC_REST_BEHAVIOR_PLUGIN_NAME: "im_default_behavior"
        GENERIC_REST_MESSAGE_URL: "$(GENERIC_REST_MESSAGE_URL)"
        GENERIC_REST_REACTION_URL: "$(GENERIC_REST_REACTION_URL)"
        GENERIC_REST_BOT_ID: "$(GENERIC_REST_BOT_ID)"
```

Required environment variables:
```env
# Generic REST Configuration
GENERIC_REST_MESSAGE_URL="http://localhost:8000/api/receive_message"  # Endpoint for receiving messages
GENERIC_REST_REACTION_URL="http://localhost:8000/api/receive_message"  # Endpoint for receiving reactions
GENERIC_REST_BOT_ID="GenaiBotDebugger"  # Unique identifier for your bot
```

Key Features:
- **Route Configuration**:
  - Fixed endpoint for notifications (/api/get_generic_rest_notification)
  - POST method only for security
  - Compatible with [genaibot-basicweb-client](https://github.com/Pilosite/genaibot-basicweb-client)

- **Message Handling**:
  - Separate URLs for messages and reactions
  - Standard behavior plugin integration
  - Customizable bot identifier

## Slack Integration

```yaml
PLUGINS:
  USER_INTERACTIONS:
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
        SLACK_AUTHORIZE_DIRECT_MESSAGE: "$(SLACK_AUTHORIZE_DIRECT_MESSAGE)"
```

Required environment variables:
```env
# Slack Authentication
SLACK_SIGNING_SECRET="your_slack_signing_secret"  # From Slack App Configuration
SLACK_BOT_TOKEN="xoxb-your-bot-token"            # Bot User OAuth Token
SLACK_BOT_USER_TOKEN="xoxp-your-user-token"      # User OAuth Token
SLACK_BOT_USER_ID="U1234567890"                  # Bot's user ID in Slack

# Slack Channel Configuration
SLACK_AUTHORIZED_CHANNELS="C1234567890,C0987654321"  # Comma-separated channel IDs
SLACK_AUTHORIZED_APPS=""                             # Optional: Allowed external apps
SLACK_AUTHORIZED_WEBHOOKS=""                         # Must include your Slack app ID
SLACK_FEEDBACK_CHANNEL="C1234567890"                 # Channel for feedback
SLACK_INTERNAL_CHANNEL="C1122334455"                 # Channel for bot logs

# Workspace Settings
SLACK_WORKSPACE_NAME="your-workspace"                # Your Slack workspace name
SLACK_AUTHORIZE_DIRECT_MESSAGE="True"                # Allow DMs with bot
```

Important Setup Steps:
1. **Slack App Creation**:
   - Create app in Slack workspace
   - Enable necessary OAuth scopes:
     - `chat:write`
     - `channels:history`
     - `channels:join`
     - `groups:history`
     - `im:history`
     - `mpim:history`
     - `reactions:write`

2. **Security Configuration**:
   - Store signing secret securely
   - Keep tokens in environment variables
   - Validate channel IDs
   - Add app ID to SLACK_AUTHORIZED_WEBHOOKS

3. **Channel Management**:
   - List all authorized channels
   - Configure feedback channel
   - Set up internal logging channel
   - Consider DM permissions

4. **Message Handling**:
   - Respect MAX_MESSAGE_LENGTH
   - Configure TTL appropriately
   - Set up proper error handling

Best Practices:
1. **Security**:
   ```env
   # Production: Strict channel limitations
   SLACK_AUTHORIZED_CHANNELS="C1234,C5678"  # Only specific channels
   SLACK_AUTHORIZE_DIRECT_MESSAGE="False"   # Disable DMs if not needed
   ```

2. **Development**:
   ```env
   # Development: More permissive
   SLACK_AUTHORIZED_CHANNELS="C1234"        # Test channel only
   SLACK_AUTHORIZE_DIRECT_MESSAGE="True"    # Enable DMs for testing
   ```

3. **Monitoring**:
   ```env
   # Set up proper logging channels
   SLACK_INTERNAL_CHANNEL="C9876"          # Dedicated logging channel
   SLACK_FEEDBACK_CHANNEL="C5432"          # Separate feedback monitoring
   ```

# PLUGINS - User Interactions Section

## Custom API Configuration (Generic REST)

The Generic REST plugin enables web-based interactions with your bot. It's specifically designed to work with the official basic web client: [genaibot-basicweb-client](https://github.com/Pilosite/genaibot-basicweb-client), providing a ready-to-use web interface for your bot.

```yaml
PLUGINS:
  USER_INTERACTIONS:
    CUSTOM_API:
      GENERIC_REST:
        PLUGIN_NAME: "generic_rest"
        GENERIC_REST_ROUTE_PATH: "/api/get_generic_rest_notification"
        GENERIC_REST_ROUTE_METHODS: ["POST"]
        GENERIC_REST_BEHAVIOR_PLUGIN_NAME: "im_default_behavior"
        GENERIC_REST_MESSAGE_URL: "$(GENERIC_REST_MESSAGE_URL)"
        GENERIC_REST_REACTION_URL: "$(GENERIC_REST_REACTION_URL)"
        GENERIC_REST_BOT_ID: "$(GENERIC_REST_BOT_ID)"
```

Required environment variables:
```env
# Generic REST Configuration for Web Client
GENERIC_REST_MESSAGE_URL="http://localhost:8000/api/receive_message"  # Web client message endpoint
GENERIC_REST_REACTION_URL="http://localhost:8000/api/receive_message"  # Web client reaction endpoint
GENERIC_REST_BOT_ID="GenaiBotDebugger"  # Unique identifier for your bot instance
```

Key Features:
- **Web Client Compatibility**:
  - Fully compatible with genaibot-basicweb-client
  - Ready-to-use web interface
  - Real-time message updates
  - User-friendly interaction

- **Route Configuration**:
  - Standard endpoint for notifications
  - Secure POST-only methods
  - Configurable message and reaction URLs
  - Simple integration with web client

- **Message Handling**:
  - Bidirectional communication
  - Support for reactions
  - Standard behavior plugin integration
  - Customizable bot identification

Setup Steps:
1. **Basic Configuration**:
   - Deploy the genaibot-basicweb-client
   - Configure matching endpoints
   - Set unique bot identifier

2. **Development Setup**:
   ```env
   # Local development
   GENERIC_REST_MESSAGE_URL="http://localhost:8000/api/receive_message"
   GENERIC_REST_REACTION_URL="http://localhost:8000/api/receive_message"
   GENERIC_REST_BOT_ID="dev-bot"
   ```

3. **Production Setup**:
   ```env
   # Production environment
   GENERIC_REST_MESSAGE_URL="https://your-domain.com/api/receive_message"
   GENERIC_REST_REACTION_URL="https://your-domain.com/api/receive_message"
   GENERIC_REST_BOT_ID="prod-bot"
   ```

Best Practices:
1. **Security**:
   - Use HTTPS in production
   - Implement proper authentication
   - Validate all incoming requests

2. **Integration**:
   - Test with web client in development
   - Monitor message delivery
   - Handle connection errors gracefully

## Slack Integration

Slack integration provides a robust way to interact with your bot through Slack channels, threads, and direct messages.

```yaml
PLUGINS:
  USER_INTERACTIONS:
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
        SLACK_AUTHORIZE_DIRECT_MESSAGE: "$(SLACK_AUTHORIZE_DIRECT_MESSAGE)"
```

Required environment variables:
```env
# Authentication and Security
SLACK_SIGNING_SECRET="your_slack_signing_secret"    # From your Slack App's Basic Information
SLACK_BOT_TOKEN="xoxb-your-bot-token"              # Bot User OAuth Token (starts with xoxb-)
SLACK_BOT_USER_TOKEN="xoxp-your-user-token"        # User OAuth Token (starts with xoxp-)
SLACK_BOT_USER_ID="U1234567890"                    # Bot's user ID in Slack

# Channel Configuration
SLACK_AUTHORIZED_CHANNELS="C1234567890,C0987654321"  # Channels where bot can operate
SLACK_AUTHORIZED_APPS=""                             # External app integration (if needed)
SLACK_AUTHORIZED_WEBHOOKS=""                         # Must include your Slack app ID
SLACK_FEEDBACK_CHANNEL="C1234567890"                 # Where feedback messages go
SLACK_INTERNAL_CHANNEL="C1122334455"                 # For bot logging and monitoring

# Workspace Settings
SLACK_WORKSPACE_NAME="your-workspace"                # Your workspace name
SLACK_AUTHORIZE_DIRECT_MESSAGE="True"                # Enable/disable DMs
```

### Setup Process

1. **Create Slack App**:
   - Go to [Slack API](https://api.slack.com/apps)
   - Click "Create New App"
   - Choose "From scratch"
   - Select your workspace

2. **Configure OAuth & Permissions**:
   Required Scopes:
   ```text
   app_mentions:read       # Read bot mentions
   channels:history        # Read channel messages
   chat:write             # Send messages
   groups:history         # Access private channels
   im:history            # Access direct messages
   reactions:write       # Add reactions
   ```

3. **Event Subscriptions**:
   - Enable Events API
   - Set Request URL to: `your-domain/api/get_slacknotification`
   - Subscribe to bot events:
     ```text
     message.channels
     message.groups
     message.im
     app_mention
     ```

4. **App Installation**:
   - Install to workspace
   - Save tokens and credentials
   - Note your bot's user ID

### Environment Configuration Examples

1. **Development Setup**:
```env
# Development configuration
SLACK_SIGNING_SECRET="dev_signing_secret"
SLACK_BOT_TOKEN="xoxb-dev-token"
SLACK_AUTHORIZED_CHANNELS="C123TEST"     # Single test channel
SLACK_INTERNAL_CHANNEL="C123TESTLOG"     # Test logging channel
SLACK_AUTHORIZE_DIRECT_MESSAGE="True"    # Enable DMs for testing
```

2. **Production Setup**:
```env
# Production configuration
SLACK_SIGNING_SECRET="prod_signing_secret"
SLACK_BOT_TOKEN="xoxb-prod-token"
SLACK_AUTHORIZED_CHANNELS="C123PROD,C456PROD"  # Limited to specific channels
SLACK_INTERNAL_CHANNEL="C789PRODLOG"           # Dedicated logging channel
SLACK_AUTHORIZE_DIRECT_MESSAGE="False"         # Disable DMs if not needed
```

3. **Enterprise Setup**:
```env
# Enterprise configuration
SLACK_SIGNING_SECRET="enterprise_signing_secret"
SLACK_BOT_TOKEN="xoxb-enterprise-token"
SLACK_AUTHORIZED_CHANNELS="C1TEAM,C2TEAM,C3TEAM"  # Multiple team channels
SLACK_AUTHORIZED_APPS="A123APP,A456APP"          # Authorized external apps
SLACK_AUTHORIZED_WEBHOOKS="A789WEBHOOK"          # Approved webhooks
SLACK_INTERNAL_CHANNEL="C999LOG"                 # Monitoring channel
```

### Best Practices

1. **Security**:
   - Never commit tokens or secrets to source control
   - Rotate secrets periodically
   - Use environment variables for sensitive data
   - Validate incoming requests with signing secret

2. **Channel Management**:
   - Start with limited channel access
   - Use separate channels for feedback and logging
   - Document channel IDs and purposes
   - Regular audit of authorized channels

3. **Message Handling**:
   - Respect MAX_MESSAGE_LENGTH (2900)
   - Implement proper error handling
   - Log important interactions
   - Monitor message TTL

4. **Performance**:
   - Use appropriate timeout values
   - Monitor rate limits
   - Implement retry mechanisms
   - Cache channel/user information
## Microsoft Teams Integration

Microsoft Teams integration enables your bot to interact through Teams channels and chats.

```yaml
PLUGINS:
  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      TEAMS:
        PLUGIN_NAME: "teams"
        BEHAVIOR_PLUGIN_NAME: "$(TEAMS_BEHAVIOR_PLUGIN_NAME)"
        ROUTE_PATH: "$(TEAMS_ROUTE_PATH)"
        ROUTE_METHODS: ["$(TEAMS_ROUTE_METHODS)"]
        PLUGIN_DIRECTORY: "$(TEAMS_PLUGIN_DIRECTORY)"
        TEAMS_MESSAGE_TTL: "$(TEAMS_MESSAGE_TTL)"
        TEAMS_SIGNING_SECRET: "$(TEAMS_SIGNING_SECRET)"
        TEAMS_BOT_TOKEN: "$(TEAMS_BOT_TOKEN)"
        TEAMS_BOT_USER_ID: "$(TEAMS_BOT_USER_ID)"
        TEAMS_API_URL: "$(TEAMS_API_URL)"
        TEAMS_AUTHORIZED_CHANNELS: "$(TEAMS_AUTHORIZED_CHANNELS)"
        TEAMS_AUTHORIZED_APPS: "$(TEAMS_AUTHORIZED_APPS)"
        TEAMS_FEEDBACK_CHANNEL: "$(TEAMS_FEEDBACK_CHANNEL)"
        TEAMS_FEEDBACK_BOT_ID: "$(TEAMS_FEEDBACK_BOT_ID)"
        TEAMS_INTERNAL_CHANNEL: "$(TEAMS_INTERNAL_CHANNEL)"
        TEAMS_WORKSPACE_NAME: "$(TEAMS_WORKSPACE_NAME)"
```

Required environment variables:
```env
# Teams App Configuration
TEAMS_BEHAVIOR_PLUGIN_NAME="im_default_behavior"
TEAMS_ROUTE_PATH="/api/get_teamsnotification"
TEAMS_ROUTE_METHODS="POST"
TEAMS_PLUGIN_DIRECTORY="plugins/teams"
TEAMS_MESSAGE_TTL="3600"

# Authentication and Security
TEAMS_SIGNING_SECRET="your-teams-signing-secret"    # From Teams App registration
TEAMS_BOT_TOKEN="your-bot-framework-token"         # Bot Framework token
TEAMS_BOT_USER_ID="your-teams-bot-id"             # Bot's Teams ID

# Teams API Configuration
TEAMS_API_URL="https://api.teams.microsoft.com/"   # Teams API endpoint

# Channel and Access Configuration
TEAMS_AUTHORIZED_CHANNELS="channel1,channel2"      # Allowed Teams channels
TEAMS_AUTHORIZED_APPS="app1,app2"                  # Allowed external apps
TEAMS_FEEDBACK_CHANNEL="feedback-channel-id"       # Feedback destination
TEAMS_INTERNAL_CHANNEL="internal-channel-id"       # Internal logging
TEAMS_WORKSPACE_NAME="your-org-name"               # Organization name
```

### Setup Process

1. **Register Teams App**:
   - Visit [Microsoft Teams Developer Portal](https://dev.teams.microsoft.com/)
   - Create a new app registration
   - Enable bot capabilities
   - Configure OAuth settings

2. **Bot Framework Configuration**:
   ```text
   - Register bot with Bot Framework
   - Enable Teams channel
   - Configure messaging endpoint
   - Set up authentication
   ```

3. **Permission Scopes**:
   Required permissions:
   ```text
   Botchannel.Create               # Create bot channels
   Botchannel.ReadWrite.All       # Manage bot channels
   Channel.ReadWrite.All          # Access channels
   Chat.ReadWrite                 # Access chats
   Team.ReadBasic.All            # Read team info
   ```

### Environment Configuration Examples

1. **Development Setup**:
```env
# Development environment
TEAMS_SIGNING_SECRET="dev_signing_secret"
TEAMS_BOT_TOKEN="dev_bot_token"
TEAMS_AUTHORIZED_CHANNELS="test_channel_id"
TEAMS_MESSAGE_TTL="7200"         # Longer TTL for testing
TEAMS_INTERNAL_CHANNEL="dev_log_channel"
```

2. **Production Setup**:
```env
# Production environment
TEAMS_SIGNING_SECRET="prod_signing_secret"
TEAMS_BOT_TOKEN="prod_bot_token"
TEAMS_AUTHORIZED_CHANNELS="channel1,channel2,channel3"
TEAMS_MESSAGE_TTL="3600"
TEAMS_INTERNAL_CHANNEL="prod_log_channel"
```

### Best Practices

1. **Security Configuration**:
   - Secure storage of credentials:
     ```env
     TEAMS_SIGNING_SECRET="secret"        # Store securely
     TEAMS_BOT_TOKEN="token"             # Use key vault in production
     ```
   - Channel restrictions:
     ```env
     TEAMS_AUTHORIZED_CHANNELS="limited,channels,only"
     ```

2. **Message Handling**:
   ```yaml
   # In your config:
   TEAMS_MESSAGE_TTL: "3600"  # 1 hour message lifetime
   ```
   - Implement proper message tracking
   - Handle message threading
   - Manage conversation context

3. **Error Handling**:
   - Monitor API responses
   - Implement retry logic
   - Log authentication issues
   - Track rate limits

4. **Performance Optimization**:
   ```env
   # Optimal settings for production
   TEAMS_MESSAGE_TTL="3600"
   TEAMS_PLUGIN_DIRECTORY="optimized/path"
   ```
   - Cache channel information
   - Optimize message processing
   - Monitor response times

### Common Issues and Solutions

1. **Authentication**:
   - Symptom: 401 Unauthorized
   - Check: Token expiration and permissions
   - Solution: Refresh tokens, verify scopes

2. **Message Delivery**:
   - Symptom: Messages not sending
   - Check: Channel permissions and bot status
   - Solution: Verify channel IDs and bot access

3. **Rate Limiting**:
   - Symptom: 429 Too Many Requests
   - Solution: Implement exponential backoff
   - Prevention: Message queuing

# GenAI Interactions Configuration

## Text Generation Services

You can configure either OpenAI direct integration or Azure OpenAI Services. Choose based on your requirements for enterprise features, compliance, and scaling needs.

### OpenAI Direct Integration

```yaml
PLUGINS:
  GENAI_INTERACTIONS:
    TEXT:
      OPENAI_CHATGPT:
        PLUGIN_NAME: "openai_chatgpt"
        OPENAI_CHATGPT_INPUT_TOKEN_PRICE: "$(OPENAI_CHATGPT_INPUT_TOKEN_PRICE)"
        OPENAI_CHATGPT_OUTPUT_TOKEN_PRICE: "$(OPENAI_CHATGPT_OUTPUT_TOKEN_PRICE)"
        OPENAI_CHATGPT_API_KEY: "$(OPENAI_CHATGPT_API_KEY)"
        OPENAI_CHATGPT_MODEL_NAME: "$(OPENAI_CHATGPT_MODEL_NAME)"
        OPENAI_CHATGPT_VISION_MODEL_NAME: "$(OPENAI_CHATGPT_VISION_MODEL_NAME)"
        OPENAI_CHATGPT_IS_ASSISTANT: false
        OPENAI_CHATGPT_ASSISTANT_ID: ""
```

Required environment variables:
```env
# OpenAI Authentication
OPENAI_CHATGPT_API_KEY="your-openai-api-key"

# Model Configuration
OPENAI_CHATGPT_MODEL_NAME="gpt-4-turbo"              # Or gpt-3.5-turbo for lower cost
OPENAI_CHATGPT_VISION_MODEL_NAME="gpt-4-vision"      # For image understanding capabilities

# Cost Tracking (per 1K tokens)
OPENAI_CHATGPT_INPUT_TOKEN_PRICE="0.0025"            # Input token cost
OPENAI_CHATGPT_OUTPUT_TOKEN_PRICE="0.0075"           # Output token cost

# Optional Assistant Configuration
OPENAI_CHATGPT_IS_ASSISTANT="false"                  # Set to true to use GPT Assistant
OPENAI_CHATGPT_ASSISTANT_ID=""                       # Required if using Assistant
```

Key Features:
- Direct access to latest OpenAI models
- Simple setup process
- Pay-as-you-go pricing
- Quick access to new features

### Azure OpenAI Integration

```yaml
PLUGINS:
  GENAI_INTERACTIONS:
    TEXT:
      AZURE_CHATGPT:
        PLUGIN_NAME: "azure_chatgpt"
        AZURE_CHATGPT_INPUT_TOKEN_PRICE: "$(AZURE_CHATGPT_INPUT_TOKEN_PRICE)"
        AZURE_CHATGPT_OUTPUT_TOKEN_PRICE: "$(AZURE_CHATGPT_OUTPUT_TOKEN_PRICE)"
        AZURE_CHATGPT_OPENAI_KEY: "$(AZURE_CHATGPT_OPENAI_KEY)"
        AZURE_CHATGPT_OPENAI_ENDPOINT: "$(AZURE_CHATGPT_OPENAI_ENDPOINT)"
        AZURE_CHATGPT_OPENAI_API_VERSION: "2024-05-01-preview"
        AZURE_CHATGPT_MODEL_NAME: "$(AZURE_CHATGPT_MODEL_NAME)"
        AZURE_CHATGPT_VISION_MODEL_NAME: "$(AZURE_CHATGPT_VISION_MODEL_NAME)"
        AZURE_CHATGPT_IS_ASSISTANT: False
        AZURE_CHATGPT_ASSISTANT_ID: ""
```

Required environment variables:
```env
# Azure OpenAI Authentication
AZURE_CHATGPT_OPENAI_KEY="your-azure-openai-key"
AZURE_CHATGPT_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"

# Model Configuration (deployment names)
AZURE_CHATGPT_MODEL_NAME="gpt-4"                    # Your GPT-4 deployment name
AZURE_CHATGPT_VISION_MODEL_NAME="gpt-4-vision"      # Your vision model deployment name

# Cost Tracking (per 1K tokens)
AZURE_CHATGPT_INPUT_TOKEN_PRICE="0.0025"           # Input token cost
AZURE_CHATGPT_OUTPUT_TOKEN_PRICE="0.0075"          # Output token cost

# Optional Assistant Configuration
AZURE_CHATGPT_IS_ASSISTANT="False"                 # Set to True if using Azure OpenAI Assistant
AZURE_CHATGPT_ASSISTANT_ID=""                      # Required if using Assistant
```

Key Features:
- Enterprise-grade security
- Regional data residency
- Azure compliance features
- Private network support

### Setup Guidelines

1. **OpenAI Direct Setup**:
   ```env
   # Development
   OPENAI_CHATGPT_MODEL_NAME="gpt-3.5-turbo"        # Cost-effective for testing
   OPENAI_CHATGPT_IS_ASSISTANT="false"              # Simple integration

   # Production
   OPENAI_CHATGPT_MODEL_NAME="gpt-4-turbo"         # Better capabilities
   OPENAI_CHATGPT_VISION_MODEL_NAME="gpt-4-vision" # If image processing needed
   ```

2. **Azure OpenAI Setup**:
   ```env
   # Development
   AZURE_CHATGPT_MODEL_NAME="gpt-35-turbo"         # Development deployment
   AZURE_CHATGPT_IS_ASSISTANT="False"              # Simple setup

   # Production
   AZURE_CHATGPT_MODEL_NAME="gpt-4"                # Production deployment
   AZURE_CHATGPT_VISION_MODEL_NAME="gpt-4-vision"  # Vision capabilities
   ```

### Best Practices

1. **Model Selection**:
   - Development:
     ```env
     # Cost-effective development setup
     OPENAI_CHATGPT_MODEL_NAME="gpt-3.5-turbo"
     OPENAI_CHATGPT_INPUT_TOKEN_PRICE="0.0015"
     OPENAI_CHATGPT_OUTPUT_TOKEN_PRICE="0.002"
     ```
   - Production:
     ```env
     # Production-grade setup
     AZURE_CHATGPT_MODEL_NAME="gpt-4"
     AZURE_CHATGPT_INPUT_TOKEN_PRICE="0.0025"
     AZURE_CHATGPT_OUTPUT_TOKEN_PRICE="0.0075"
     ```

2. **Cost Management**:
   - Monitor token usage
   - Set up cost alerts
   - Use appropriate models
   - Track pricing changes

3. **Security**:
   - Secure API keys
   - Use Azure Key Vault
   - Regular key rotation
   - Access monitoring

## Image Generation Services

Similar to text generation, you can choose between OpenAI direct integration or Azure-hosted DALL-E services for image generation.

### OpenAI DALL-E Integration

```yaml
PLUGINS:
  GENAI_INTERACTIONS:
    IMAGE:
      OPENAI_DALLE:
        PLUGIN_NAME: "openai_dalle"
        OPENAI_DALLE_API_KEY: "$(OPENAI_DALLE_API_KEY)"
        OPENAI_DALLE_MODEL_NAME: "$(OPENAI_DALLE_MODEL_NAME)"
        OPENAI_DALLE_INPUT_TOKEN_PRICE: "$(OPENAI_DALLE_INPUT_TOKEN_PRICE)"
        OPENAI_DALLE_OUTPUT_TOKEN_PRICE: "$(OPENAI_DALLE_OUTPUT_TOKEN_PRICE)"
```

Required environment variables:
```env
# OpenAI DALL-E Authentication
OPENAI_DALLE_API_KEY="your-openai-api-key"        # Can be same as ChatGPT key

# Model Configuration
OPENAI_DALLE_MODEL_NAME="dall-e-3"                # Latest DALL-E model

# Cost Tracking
OPENAI_DALLE_INPUT_TOKEN_PRICE="0.01"             # Cost per image generation request
OPENAI_DALLE_OUTPUT_TOKEN_PRICE="0.02"            # Cost per image generated
```

Key Features:
- Latest DALL-E model access
- High-quality image generation
- Simple API integration
- Flexible image sizes and styles

### Azure DALL-E Integration

```yaml
PLUGINS:
  GENAI_INTERACTIONS:
    IMAGE:
      AZURE_DALLE:
        PLUGIN_NAME: "azure_dalle"
        AZURE_DALLE_INPUT_TOKEN_PRICE: "$(AZURE_DALLE_INPUT_TOKEN_PRICE)"
        AZURE_DALLE_OUTPUT_TOKEN_PRICE: "$(AZURE_DALLE_OUTPUT_TOKEN_PRICE)"
        AZURE_DALLE_OPENAI_KEY: "$(AZURE_DALLE_OPENAI_KEY)"
        AZURE_DALLE_OPENAI_ENDPOINT: "$(AZURE_DALLE_OPENAI_ENDPOINT)"
        AZURE_DALLE_OPENAI_API_VERSION: "2024-05-01-preview"
        AZURE_DALLE_IMAGE_GENERATOR_MODEL_NAME: "$(AZURE_DALLE_IMAGE_GENERATOR_MODEL_NAME)"
```

Required environment variables:
```env
# Azure DALL-E Authentication
AZURE_DALLE_OPENAI_KEY="your-azure-openai-key"
AZURE_DALLE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"

# Model Configuration
AZURE_DALLE_IMAGE_GENERATOR_MODEL_NAME="dall-e-3"  # Your DALL-E deployment name

# Cost Tracking
AZURE_DALLE_INPUT_TOKEN_PRICE="0.01"              # Cost per request
AZURE_DALLE_OUTPUT_TOKEN_PRICE="0.02"             # Cost per image
```

Key Features:
- Enterprise security
- Regional deployment
- Compliance features
- Private networking

### Setup Guidelines

1. **OpenAI DALL-E Setup**:
   ```env
   # Basic Configuration
   OPENAI_DALLE_MODEL_NAME="dall-e-3"
   OPENAI_DALLE_API_KEY="your-key"

   # Advanced Settings (if needed)
   OPENAI_DALLE_INPUT_TOKEN_PRICE="0.01"
   OPENAI_DALLE_OUTPUT_TOKEN_PRICE="0.02"
   ```

2. **Azure DALL-E Setup**:
   ```env
   # Required Settings
   AZURE_DALLE_OPENAI_KEY="your-azure-key"
   AZURE_DALLE_OPENAI_ENDPOINT="your-endpoint"
   AZURE_DALLE_IMAGE_GENERATOR_MODEL_NAME="dall-e-3"

   # Cost Tracking
   AZURE_DALLE_INPUT_TOKEN_PRICE="0.01"
   AZURE_DALLE_OUTPUT_TOKEN_PRICE="0.02"
   ```

### Best Practices

1. **Image Generation Settings**:
   - Consider image quality requirements
   - Monitor generation costs
   - Implement rate limiting
   - Cache generated images when possible

2. **Error Handling**:
   ```python
   # Common issues to handle:
   - Content policy violations
   - Rate limits
   - Network timeouts
   - Invalid prompts
   ```

3. **Cost Management**:
   ```env
   # Development (restricted settings)
   AZURE_DALLE_INPUT_TOKEN_PRICE="0.01"
   AZURE_DALLE_OUTPUT_TOKEN_PRICE="0.02"
   
   # Production (actual costs)
   AZURE_DALLE_INPUT_TOKEN_PRICE="0.02"
   AZURE_DALLE_OUTPUT_TOKEN_PRICE="0.04"
   ```

4. **Security Guidelines**:
   - Secure API keys
   - Monitor usage patterns
   - Implement content filtering
   - Regular security audits

### Common Configuration Scenarios

1. **Development Environment**:
```env
# OpenAI Direct (simpler setup)
OPENAI_DALLE_MODEL_NAME="dall-e-3"
OPENAI_DALLE_API_KEY="dev-key"
```

2. **Production Environment**:
```env
# Azure DALL-E (enterprise features)
AZURE_DALLE_OPENAI_KEY="prod-key"
AZURE_DALLE_OPENAI_ENDPOINT="https://prod-resource.openai.azure.com/"
AZURE_DALLE_IMAGE_GENERATOR_MODEL_NAME="dall-e-3"
```

3. **High-Security Environment**:
```env
# Azure DALL-E with extra security
AZURE_DALLE_OPENAI_KEY="@KeyVault(SecretName)"
AZURE_DALLE_OPENAI_ENDPOINT="https://private-endpoint.openai.azure.com/"
AZURE_DALLE_IMAGE_GENERATOR_MODEL_NAME="dall-e-3-restricted"
```

## Vector Search Configuration

Vector search enables your bot to search through documents and provide context-aware responses. You can choose between OpenAI's file search or Azure AI Search integration.

### OpenAI File Search

```yaml
PLUGINS:
  GENAI_INTERACTIONS:
    VECTOR_SEARCH:
      OPENAI_FILE_SEARCH:
        PLUGIN_NAME: "openai_file_search"
        OPENAI_FILE_SEARCH_OPENAI_KEY: "$(OPENAI_FILE_SEARCH_OPENAI_KEY)"
        OPENAI_FILE_SEARCH_OPENAI_ENDPOINT: "$(OPENAI_FILE_SEARCH_OPENAI_ENDPOINT)"
        OPENAI_FILE_SEARCH_OPENAI_API_VERSION: "$(OPENAI_FILE_SEARCH_OPENAI_API_VERSION)"
        OPENAI_FILE_SEARCH_MODEL_HOST: "$(OPENAI_FILE_SEARCH_MODEL_HOST)"
        OPENAI_FILE_SEARCH_MODEL_NAME: "$(OPENAI_FILE_SEARCH_MODEL_NAME)"
        OPENAI_FILE_SEARCH_RESULT_COUNT: "$(OPENAI_FILE_SEARCH_RESULT_COUNT)"
        OPENAI_FILE_SEARCH_INDEX_NAME: "$(OPENAI_FILE_SEARCH_INDEX_NAME)"
```

Required environment variables:
```env
# Authentication
OPENAI_FILE_SEARCH_OPENAI_KEY="your-openai-key"
OPENAI_FILE_SEARCH_OPENAI_ENDPOINT="https://api.openai.com/v1"  # Or Azure endpoint if using Azure

# Model Configuration
OPENAI_FILE_SEARCH_MODEL_HOST="azure"              # Options: "azure" or "openai"
OPENAI_FILE_SEARCH_MODEL_NAME="text-embedding-ada-002"  # Embedding model
OPENAI_FILE_SEARCH_API_VERSION="2024-05-01-preview"

# Search Configuration
OPENAI_FILE_SEARCH_RESULT_COUNT="5"               # Number of results to return
OPENAI_FILE_SEARCH_INDEX_NAME="your-index-name"   # Name of your search index
```

### Azure AI Search Integration

```yaml
PLUGINS:
  GENAI_INTERACTIONS:
    VECTOR_SEARCH:
      AZURE_AISEARCH:
        PLUGIN_NAME: "azure_aisearch"
        AZURE_AISEARCH_AZURE_OPENAI_KEY: "$(AZURE_AISEARCH_AZURE_OPENAI_KEY)"
        AZURE_AISEARCH_AZURE_OPENAI_ENDPOINT: "$(AZURE_AISEARCH_AZURE_OPENAI_ENDPOINT)"
        AZURE_AISEARCH_OPENAI_API_VERSION: "$(AZURE_AISEARCH_OPENAI_API_VERSION)"
        AZURE_AISEARCH_MODEL_NAME: "$(AZURE_AISEARCH_MODEL_NAME)"
        AZURE_AISEARCH_SEARCH_ENDPOINT: "$(AZURE_AISEARCH_SEARCH_ENDPOINT)"
        AZURE_AISEARCH_KEY: "$(AZURE_AISEARCH_KEY)"
        AZURE_AISEARCH_INDEX_NAME: "$(AZURE_AISEARCH_INDEX_NAME)"
        AZURE_AISEARCH_TOPN_DOCUMENT: "$(AZURE_AISEARCH_TOPN_DOCUMENT)"
        AZURE_AISEARCH_TEXT_COMPLETION_MODEL_NAME: "$(AZURE_AISEARCH_TEXT_COMPLETION_MODEL_NAME)"
        AZURE_AISEARCH_PROMPT: "$(AZURE_AISEARCH_PROMPT)"
```

Required environment variables:
```env
# Azure OpenAI Authentication
AZURE_AISEARCH_AZURE_OPENAI_KEY="your-azure-openai-key"
AZURE_AISEARCH_AZURE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"
AZURE_AISEARCH_OPENAI_API_VERSION="2024-05-01-preview"

# Azure Cognitive Search Configuration
AZURE_AISEARCH_SEARCH_ENDPOINT="https://your-search.search.windows.net"
AZURE_AISEARCH_KEY="your-search-key"
AZURE_AISEARCH_INDEX_NAME="your-search-index"

# Model Configuration
AZURE_AISEARCH_MODEL_NAME="text-embedding-ada-002"        # For embeddings
AZURE_AISEARCH_TEXT_COMPLETION_MODEL_NAME="gpt-4-turbo"   # For completions

# Search Settings
AZURE_AISEARCH_TOPN_DOCUMENT="3"                         # Results to return
AZURE_AISEARCH_PROMPT="You are an AI specialized in [your domain]"  # Custom prompt
```

### Setup Guidelines

1. **OpenAI File Search Setup**:
```env
# Basic Setup
OPENAI_FILE_SEARCH_MODEL_HOST="openai"
OPENAI_FILE_SEARCH_MODEL_NAME="text-embedding-ada-002"
OPENAI_FILE_SEARCH_RESULT_COUNT="5"

# Advanced Configuration
OPENAI_FILE_SEARCH_INDEX_NAME="production-docs"
OPENAI_FILE_SEARCH_API_VERSION="2024-05-01-preview"
```

2. **Azure AI Search Setup**:
```env
# Required Configuration
AZURE_AISEARCH_MODEL_NAME="text-embedding-ada-002"
AZURE_AISEARCH_INDEX_NAME="enterprise-knowledge"
AZURE_AISEARCH_TOPN_DOCUMENT="3"

# Completion Configuration
AZURE_AISEARCH_TEXT_COMPLETION_MODEL_NAME="gpt-4-turbo"
AZURE_AISEARCH_PROMPT="You are an AI assistant specialized in corporate knowledge"
```

### Best Practices

1. **Index Management**:
   - Regular updates of content
   - Proper chunking strategy
   - Metadata optimization
   - Regular reindexing

2. **Performance Optimization**:
```env
# Development Settings
OPENAI_FILE_SEARCH_RESULT_COUNT="3"        # Fewer results for faster testing
AZURE_AISEARCH_TOPN_DOCUMENT="3"           # Limited results

# Production Settings
OPENAI_FILE_SEARCH_RESULT_COUNT="5"        # More comprehensive results
AZURE_AISEARCH_TOPN_DOCUMENT="5"           # Balance between speed and coverage
```

3. **Security Considerations**:
   - Secure credential storage
   - Access control implementation
   - Regular key rotation
   - Audit logging

4. **Cost Management**:
   - Monitor API usage
   - Optimize result counts
   - Cache common queries
   - Regular cost analysis

### Common Implementation Scenarios

1. **Development Environment**:
```env
# Simple Configuration
OPENAI_FILE_SEARCH_MODEL_HOST="openai"
OPENAI_FILE_SEARCH_RESULT_COUNT="3"
OPENAI_FILE_SEARCH_INDEX_NAME="dev-docs"
```

2. **Production Environment**:
```env
# Azure AI Search for Enterprise
AZURE_AISEARCH_MODEL_NAME="text-embedding-ada-002"
AZURE_AISEARCH_TOPN_DOCUMENT="5"
AZURE_AISEARCH_INDEX_NAME="prod-knowledge-base"
AZURE_AISEARCH_PROMPT="You are an enterprise knowledge assistant"
```

3. **Hybrid Setup**:
```env
# Using Both Services
OPENAI_FILE_SEARCH_MODEL_HOST="azure"
OPENAI_FILE_SEARCH_INDEX_NAME="general-docs"
AZURE_AISEARCH_INDEX_NAME="enterprise-specific"
```

# User Interaction Behaviors Configuration

This section defines how your bot behaves when interacting with different platforms. It includes default behaviors for instant messaging and custom API interactions.

## Default Behavior Configuration

```yaml
PLUGINS:
  USER_INTERACTIONS_BEHAVIORS:
    INSTANT_MESSAGING:
      IM_DEFAULT_BEHAVIOR:
        PLUGIN_NAME: "im_default_behavior"

    CUSTOM_API:
      CA_DEFAULT_BEHAVIOR:
        PLUGIN_NAME: "ca_default_behavior"
```

Unlike other sections, the behavior plugins don't typically require environment variables as they define core interaction patterns rather than connection settings.

## Understanding Behavior Plugins

### Instant Messaging Behavior (im_default_behavior)
This plugin defines how the bot interacts in messaging platforms (Slack, Teams):

- Message processing patterns
- Thread management
- Response formatting
- Reaction handling
- Error responses
- User interaction flows

### Custom API Behavior (ca_default_behavior)
Defines interaction patterns for custom API integrations, including the [genaibot-basicweb-client](https://github.com/Pilosite/genaibot-basicweb-client):

- Request/response handling
- Error management
- Status updates
- Client notifications
- Session management
- Connection handling

## Best Practices

1. **Message Processing**:
```python
# Common patterns to implement:
- Thread creation and management
- Message formatting and splitting
- Error handling and retries
- Rate limiting and queuing
```

2. **Response Management**:
```python
# Important aspects:
- Proper message formatting
- Thread context maintenance
- Appropriate error messages
- Status updates and feedback
```

3. **Platform-Specific Features**:
```python
# Consider implementing:
- Platform-specific formatting
- Native feature utilization
- Custom command handling
- Platform limitations handling
```

## Implementation Guidelines

### 1. Message Threading
```python
# Best practices for thread management:
- Maintain conversation context
- Handle thread limits
- Manage message hierarchy
- Track thread state
```

### 2. Error Handling
```python
# Common error scenarios:
- Network issues
- Rate limiting
- Authentication failures
- Invalid inputs
```

### 3. Response Formatting
```python
# Format considerations:
- Platform markdown support
- Message length limits
- Rich media handling
- Multi-part messages
```

### 4. Custom Commands
```python
# Command implementation:
- Help commands
- Status queries
- Debug commands
- Admin controls
```

## Customization Examples

1. **Basic Implementation**:
```python
# Default behavior with minimal customization
- Standard message processing
- Basic error handling
- Simple thread management
```

2. **Enhanced Implementation**:
```python
# Advanced features
- Custom command handling
- Enhanced error responses
- Sophisticated threading
- Rich media support
```

3. **Enterprise Implementation**:
```python
# Enterprise-grade features
- Audit logging
- Advanced security
- Custom workflows
- Integration with internal systems
```

## Performance Considerations

1. **Message Processing**:
- Optimize thread handling
- Implement efficient queuing
- Manage memory usage
- Handle rate limits

2. **Response Times**:
- Quick acknowledgments
- Asynchronous processing
- Status updates
- Progress indicators

3. **Resource Usage**:
- Monitor memory usage
- Track API calls
- Optimize database queries
- Cache when appropriate

## Security Guidelines

1. **Input Validation**:
```python
# Validate all inputs:
- Command syntax
- User permissions
- Content safety
- File uploads
```

2. **Access Control**:
```python
# Implement:
- User authentication
- Command authorization
- Resource access control
- Audit logging
```

3. **Data Protection**:
```python
# Ensure:
- Message encryption
- Secure storage
- Safe transmission
- Privacy compliance
```

# Advanced Configuration and Integration Examples

## Complete Configuration Examples

### 1. Basic Development Setup (OpenAI + Slack)

```yaml
BOT_CONFIG:
  # Core Settings
  BOT_UNIQUE_ID: "$(BOT_UNIQUE_ID)"
  LOG_DEBUG_LEVEL: "$(LOG_DEBUG_LEVEL)"
  
  # Behavior
  REQUIRE_MENTION_NEW_MESSAGE: "$(REQUIRE_MENTION_NEW_MESSAGE)"
  REQUIRE_MENTION_THREAD_MESSAGE: "$(REQUIRE_MENTION_THREAD_MESSAGE)"
  
  # Default Plugins
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "openai_chatgpt"
  GENAI_IMAGE_DEFAULT_PLUGIN_NAME: "openai_dalle"

PLUGINS:
  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      SLACK:
        PLUGIN_NAME: "slack"
        # Slack configuration...

  GENAI_INTERACTIONS:
    TEXT:
      OPENAI_CHATGPT:
        PLUGIN_NAME: "openai_chatgpt"
        # OpenAI configuration...

    IMAGE:
      OPENAI_DALLE:
        PLUGIN_NAME: "openai_dalle"
        # DALL-E configuration...
```

Corresponding .env:
```env
# Bot Identity
BOT_UNIQUE_ID="dev-bot"
LOG_DEBUG_LEVEL="debug"

# Behavior Settings
REQUIRE_MENTION_NEW_MESSAGE="False"
REQUIRE_MENTION_THREAD_MESSAGE="True"

# OpenAI Configuration
OPENAI_CHATGPT_API_KEY="your-openai-key"
OPENAI_CHATGPT_MODEL_NAME="gpt-4-turbo"
OPENAI_DALLE_API_KEY="your-openai-key"
OPENAI_DALLE_MODEL_NAME="dall-e-3"

# Slack Configuration
SLACK_BOT_TOKEN="xoxb-your-token"
SLACK_SIGNING_SECRET="your-secret"
SLACK_BOT_USER_ID="your-bot-id"
SLACK_AUTHORIZED_CHANNELS="C123TEST"
```

### 2. Enterprise Production Setup (Azure + Teams)

```yaml
BOT_CONFIG:
  # Core Settings
  BOT_UNIQUE_ID: "$(BOT_UNIQUE_ID)"
  LOG_DEBUG_LEVEL: "$(LOG_DEBUG_LEVEL)"
  
  # Behavior
  REQUIRE_MENTION_NEW_MESSAGE: "$(REQUIRE_MENTION_NEW_MESSAGE)"
  REQUIRE_MENTION_THREAD_MESSAGE: "$(REQUIRE_MENTION_THREAD_MESSAGE)"
  
  # Default Plugins
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "azure_chatgpt"
  GENAI_IMAGE_DEFAULT_PLUGIN_NAME: "azure_dalle"
  INTERNAL_DATA_PROCESSING_DEFAULT_PLUGIN_NAME: "azure_blob_storage"

PLUGINS:
  USER_INTERACTIONS:
    INSTANT_MESSAGING:
      TEAMS:
        PLUGIN_NAME: "teams"
        # Teams configuration...

  GENAI_INTERACTIONS:
    TEXT:
      AZURE_CHATGPT:
        PLUGIN_NAME: "azure_chatgpt"
        # Azure OpenAI configuration...

    IMAGE:
      AZURE_DALLE:
        PLUGIN_NAME: "azure_dalle"
        # Azure DALL-E configuration...

  BACKEND:
    INTERNAL_DATA_PROCESSING:
      AZURE_BLOB_STORAGE:
        PLUGIN_NAME: "azure_blob_storage"
        # Azure Storage configuration...
```

Corresponding .env:
```env
# Bot Identity
BOT_UNIQUE_ID="prod-enterprise-bot"
LOG_DEBUG_LEVEL="info"

# Behavior Settings
REQUIRE_MENTION_NEW_MESSAGE="True"
REQUIRE_MENTION_THREAD_MESSAGE="True"

# Azure OpenAI
AZURE_CHATGPT_OPENAI_KEY="your-azure-key"
AZURE_CHATGPT_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"
AZURE_CHATGPT_MODEL_NAME="gpt-4"

# Azure DALL-E
AZURE_DALLE_OPENAI_KEY="your-azure-key"
AZURE_DALLE_OPENAI_ENDPOINT="https://your-resource.openai.azure.com/"
AZURE_DALLE_IMAGE_GENERATOR_MODEL_NAME="dall-e-3"

# Teams Configuration
TEAMS_BOT_TOKEN="your-teams-token"
TEAMS_SIGNING_SECRET="your-teams-secret"
TEAMS_AUTHORIZED_CHANNELS="channel1,channel2"

# Azure Storage
AZURE_BLOB_STORAGE_CONNECTION_STRING="your-storage-connection-string"
```

### 3. Web Client Setup (GenAI Bot Web Client)

```yaml
BOT_CONFIG:
  # Core Settings
  BOT_UNIQUE_ID: "$(BOT_UNIQUE_ID)"
  LOG_DEBUG_LEVEL: "$(LOG_DEBUG_LEVEL)"
  
  # Default Plugins
  GENAI_TEXT_DEFAULT_PLUGIN_NAME: "openai_chatgpt"
  
PLUGINS:
  USER_INTERACTIONS:
    CUSTOM_API:
      GENERIC_REST:
        PLUGIN_NAME: "generic_rest"
        GENERIC_REST_ROUTE_PATH: "/api/get_generic_rest_notification"
        GENERIC_REST_ROUTE_METHODS: ["POST"]
        GENERIC_REST_BEHAVIOR_PLUGIN_NAME: "im_default_behavior"
        GENERIC_REST_MESSAGE_URL: "$(GENERIC_REST_MESSAGE_URL)"
        GENERIC_REST_REACTION_URL: "$(GENERIC_REST_REACTION_URL)"
        GENERIC_REST_BOT_ID: "$(GENERIC_REST_BOT_ID)"

  GENAI_INTERACTIONS:
    TEXT:
      OPENAI_CHATGPT:
        PLUGIN_NAME: "openai_chatgpt"
        # OpenAI configuration...
```

Corresponding .env:
```env
# Bot Identity
BOT_UNIQUE_ID="web-client-bot"
LOG_DEBUG_LEVEL="info"

# Generic REST Configuration
GENERIC_REST_MESSAGE_URL="http://localhost:8000/api/receive_message"
GENERIC_REST_REACTION_URL="http://localhost:8000/api/receive_message"
GENERIC_REST_BOT_ID="WebClientBot"

# OpenAI Configuration
OPENAI_CHATGPT_API_KEY="your-openai-key"
OPENAI_CHATGPT_MODEL_NAME="gpt-4-turbo"
```

## Configuration Best Practices

1. **Environment Organization**:
   - Use separate .env files for different environments
   - Document all variables clearly
   - Group related variables together
   - Use consistent naming conventions

2. **Security**:
   - Never commit .env files
   - Use secrets management in production
   - Rotate keys regularly
   - Implement proper access controls

3. **Deployment**:
   - Use configuration management tools
   - Implement proper validation
   - Maintain configuration versioning
   - Document deployment procedures

4. **Monitoring**:
   - Log configuration changes
   - Monitor service health
   - Track usage metrics
   - Set up alerts



