# Orca Platform Integration Package

A clean, minimal Python package for seamless integration with the Orca platform. This package provides essential components for AI agents to communicate with Orca while maintaining platform-agnostic design.

## 🚀 Quick Start

### Install from PyPI (Recommended)
```bash
pip install orca-ui
```

### Install with web dependencies
```bash
pip install orca-ui[web]
```

### Install for development
```bash
pip install orca-ui[dev]
```

### Install from source
```bash
git clone https://github.com/Xalantico/orca-pip.git
cd orca-pip
pip install -e .
```

## 📦 Package Information

- **Package Name**: `orca-ui`
- **Version**: 1.0.0
- **Python**: >=3.8
- **License**: MIT
- **Dependencies**: requests, pydantic
- **Optional**: fastapi, uvicorn (web), pytest, black, flake8 (dev)

## 🎯 Purpose

This package provides a clean interface for AI agents to communicate with the Orca platform. It handles all Orca-specific communication while keeping your AI agent completely platform-agnostic.

## 🚀 Core Features

- **Real-time streaming** via Centrifugo
- **Backend communication** with Orca API
- **Response formatting** for Orca compatibility
- **Data validation** with Pydantic models
- **Error handling** and logging
- **FastAPI integration** with standard endpoints (optional)
- **Dynamic configuration** from request data
- **Header forwarding** (x-tenant, etc.) to Orca API
- **Easy variable access** with Variables helper class
- **User memory handling** with MemoryHelper for personalized responses
- **Graceful fallback** when web dependencies aren't available

## 📁 Package Structure

```
orca/
├── __init__.py             # Package exports with optional web imports
├── models.py               # Orca data models (ChatMessage, ChatResponse, Variable)
├── response_handler.py     # Response creation utilities
├── unified_handler.py      # Main communication interface
├── api_client.py           # HTTP communication with Orca backend
├── centrifugo_client.py    # Real-time updates via Centrifugo
├── utils.py                # Platform utilities
├── web/                    # FastAPI web framework utilities (optional)
│   ├── __init__.py
│   ├── app_factory.py
│   └── endpoints.py
└── requirements.txt        # Package dependencies
```

**Note**: The `web/` module is optional and will gracefully fall back if FastAPI dependencies aren't available.

## 🚀 Usage Examples

### Basic Usage
```python
from orca import OrcaHandler, ChatMessage

# Initialize the handler
orca = OrcaHandler()

# Use in your AI agent
async def process_message(data: ChatMessage):
    # Your AI logic here...
    response = "Hello from your AI agent!"
    orca.complete_response(data, response)
```

### FastAPI Integration
```python
from fastapi import FastAPI
from orca import create_orca_app, add_standard_endpoints, OrcaHandler

# Create FastAPI app
app = create_orca_app(title="My AI Agent")

# Initialize Orca handler
orca = OrcaHandler()

# Add standard endpoints
add_standard_endpoints(
    app, 
    orca_handler=orca,
    process_message_func=your_ai_function
)
```

## 🔧 Core Components

### OrcaHandler (Main Interface)
Single, clean interface for all Orca communication:

```python
from orca import OrcaHandler

orca = OrcaHandler()

# Stream AI response chunks
orca.stream_chunk(data, content)

# Complete AI response (handles all Orca communication)
orca.complete_response(data, full_response)

# Send error messages (with optional trace/exception for logging)
orca.send_error(data, error_message)
# Or with trace:
orca.send_error(data, error_message, trace=traceback_string)
# Or with exception:
orca.send_error(data, error_message, exception=e)

# Update Centrifugo configuration dynamically
orca.update_centrifugo_config(stream_url, stream_token)

# Headers (like x-tenant) are automatically forwarded to Orca API
# No additional configuration needed - just include headers in your request
```

### Data Models
Orca's expected data formats:

```python
from orca import ChatMessage, ChatResponse, Variable

# ChatMessage - Orca's request format with all required fields
# ChatResponse - Orca's expected response format  
# Variable - Environment variables from Orca request
```

### Variables Helper
Easy access to environment variables from Orca requests:

```python
from orca import Variables

# Create variables helper from request data
vars = Variables(data.variables)

# Get any variable by name
openai_key = vars.get("OPENAI_API_KEY")
anthropic_key = vars.get("ANTHROPIC_API_KEY")
groq_key = vars.get("GROQ_API_KEY")
database_url = vars.get("DATABASE_URL")
custom_var = vars.get("CUSTOM_VAR")

# Check if variable exists
if vars.has("OPENAI_API_KEY"):
    key = vars.get("OPENAI_API_KEY")

# Get all variable names
all_names = vars.list_names()  # ["OPENAI_API_KEY", "ANTHROPIC_API_KEY", ...]

# Convert to dictionary
vars_dict = vars.to_dict()  # {"OPENAI_API_KEY": "sk-...", ...}
```

### Memory Helper
Easy access to user memory data from Orca requests:

```python
from orca import MemoryHelper

# Create memory helper from request data
memory = MemoryHelper(data.memory)

# Get user information
user_name = memory.get_name()
user_goals = memory.get_goals()
user_location = memory.get_location()
user_interests = memory.get_interests()
user_preferences = memory.get_preferences()
user_experiences = memory.get_past_experiences()

# Check if memory data exists
if memory.has_name():
    print(f"User: {memory.get_name()}")
if memory.has_goals():
    print(f"Goals: {memory.get_goals()}")
if memory.has_location():
    print(f"Location: {memory.get_location()}")

# Convert to dictionary
memory_dict = memory.to_dict()

# Check if memory is empty
if not memory.is_empty():
    # Process user memory data
    pass
```

**Supported Memory Formats:**
- `"memory": []` - Empty array (treated as empty memory)
- `"memory": {}` - Empty object (treated as empty memory)  
- `"memory": {"name": "John", "goals": [...]}` - Structured memory
- `"memory": null` - Null value (treated as empty memory)

### Response Handler
Create Orca-compatible responses:

```python
from orca import create_success_response
from orca.response_handler import create_complete_response

# Create immediate success response
response = create_success_response(
    response_uuid="uuid123",
    thread_id="thread456"
)

# Create complete response with usage info (used internally by OrcaHandler)
complete_response = create_complete_response(
    response_uuid="uuid123",
    thread_id="thread456",
    content="Full AI response",
    usage_info={"prompt_tokens": 10, "completion_tokens": 50}
)
```

## 💡 Complete Example: AI Agent with FastAPI

```python
import asyncio
from fastapi import FastAPI
from orca import (
    OrcaHandler, 
    ChatMessage, 
    Variables,
    MemoryHelper,
    create_orca_app,
    add_standard_endpoints
)

# Initialize services
orca = OrcaHandler()

# Create FastAPI app
app = create_orca_app(
    title="My AI Agent",
    version="1.0.0",
    description="Custom AI agent with Orca integration"
)

# Define your AI logic
async def process_message(data: ChatMessage):
    """Your custom AI processing logic goes here."""
    try:
        # Easy access to environment variables
        vars = Variables(data.variables)
        
        # Easy access to user memory
        memory = MemoryHelper(data.memory)
        
        # Get API keys and variables
        openai_key = vars.get("OPENAI_API_KEY")
        anthropic_key = vars.get("ANTHROPIC_API_KEY")
        custom_config = vars.get("CUSTOM_CONFIG")
        database_url = vars.get("DATABASE_URL")
        
        # Get user information for personalized responses
        user_name = memory.get_name()
        user_goals = memory.get_goals()
        user_location = memory.get_location()
        user_interests = memory.get_interests()
        
        # Check if required variables exist
        if not openai_key and not anthropic_key:
            orca.send_error(data, "No AI API key provided")
            return
        
        # Create personalized response based on user memory
        if memory.has_name():
            response = f"Hello {user_name}! AI Agent processed: {data.message}"
        else:
            response = f"AI Agent processed: {data.message}"
        
        # Add user-specific context if available
        if memory.has_goals():
            response += f"\n\nI see your goals include: {', '.join(user_goals)}"
        
        # Stream response chunks (optional)
        for word in response.split():
            orca.stream_chunk(data, word + " ")
            await asyncio.sleep(0.1)
        
        # Complete the response
        orca.complete_response(data, response)
        
    except Exception as e:
        # Handle errors appropriately with trace logging
        orca.send_error(data, f"Error processing message: {e}", exception=e)

# Add all standard Orca endpoints
add_standard_endpoints(
    app, 
    conversation_manager=None,
    orca_handler=orca,
    process_message_func=process_message
)

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

## 🔄 Integration Flow

```
Your AI Agent → OrcaHandler → Orca Platform
     ↓              ↓              ↓
  AI/LLM Logic   Communication   Real-time + Backend
```

Your AI agent focuses on AI logic, this package handles all Orca communication complexity behind a clean interface.

## 📋 Development Setup

### Using Make (Recommended)
```bash
# Show available commands
make help

# Setup development environment
make dev
source orca_env/bin/activate
make deps

# Build and test
make build
make test
make install
```

### Manual Setup
```bash
# Create virtual environment
python3 -m venv orca_env
source orca_env/bin/activate

# Install dependencies
pip install -r orca/requirements.txt
pip install build twine

# Build package
python -m build

# Install locally
pip install -e .
```

## 🧪 Testing

```python
import pytest
from orca import OrcaHandler, ChatMessage

def test_orca_handler():
    """Test basic OrcaHandler functionality."""
    handler = OrcaHandler()
    
    # Create test data
    test_data = ChatMessage(
        thread_id="test123",
        model="gpt-4",
        message="Hello",
        conversation_id=1,
        response_uuid="uuid123",
        message_uuid="msg123",
        channel="test",
        file_type="",
        file_url="",
        variables=[],
        url="http://test.com",
        url_update="",
        url_upload="",
        force_search=False,
        system_message=None,
        memory=[],
        project_system_message=None,
        first_message=False,
        project_id="",
        project_files=None
    )
    
    # Test that handler can be created
    assert handler is not None
    assert hasattr(handler, 'stream_chunk')
    assert hasattr(handler, 'complete_response')
    assert hasattr(handler, 'send_error')
    assert hasattr(handler, 'update_centrifugo_config')

if __name__ == "__main__":
    pytest.main([__file__])
```

## 🚨 Common Issues and Solutions

### Import Error
```bash
ModuleNotFoundError: No module named 'orca'
```
**Solution**: Ensure you're in the correct directory or add the orca folder to your Python path.

### Missing Dependencies
```bash
ImportError: No module named 'fastapi'
```
**Solution**: Install requirements: `pip install -r orca/requirements.txt` or use `pip install orca-ui[web]`

### Orca Communication Fails
**Solution**: Verify that your environment variables and API keys are properly configured in the Orca request variables.

## 📦 Publishing

### Test PyPI
```bash
make build
make publish-test
```

### Production PyPI
```bash
make build
make publish
```

## 🎯 Design Principles

1. **Single Responsibility**: Each component has one clear purpose
2. **Clean Interface**: Simple, intuitive methods
3. **Platform Agnostic**: Your AI agent doesn't know about Orca internals
4. **Minimal Dependencies**: Only what's absolutely necessary
5. **Easy Testing**: Simple, focused components
6. **Dynamic Configuration**: Adapts to request-specific settings

## 🚀 Benefits

- **Clean separation** between your AI agent and Orca
- **Easy to maintain** - all Orca logic in one place
- **Easy to replace** - switch platforms by replacing this package
- **Professional structure** - clean, organized code
- **Fast development** - no complex integrations to manage
- **Drop-in replacement** - copy folder and start using immediately
- **Dynamic configuration** - adapts to different Orca environments

## 📞 Support

This package is designed to be a drop-in solution - just `pip install orca-ui` and start building your AI agent! All Orca communication is handled automatically, standard endpoints are provided out-of-the-box, and your AI agent remains completely platform-agnostic.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## 📚 Documentation

For more detailed documentation, please refer to the inline code comments and examples provided in this README.