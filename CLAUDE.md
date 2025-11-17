# CLAUDE.md - AI Assistant Development Guide

**For AI Assistants Working with GenMedia Creative Studio**

This document provides comprehensive guidance for AI assistants (like Claude) working with this codebase. It explains the structure, conventions, workflows, and best practices to follow.

---

## 📚 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Working with Python Code](#working-with-python-code)
6. [Working with Go Code](#working-with-go-code)
7. [Working with Experiments](#working-with-experiments)
8. [Configuration Management](#configuration-management)
9. [Testing Guidelines](#testing-guidelines)
10. [Deployment Procedures](#deployment-procedures)
11. [Common Tasks](#common-tasks)
12. [Troubleshooting](#troubleshooting)
13. [Best Practices](#best-practices)

---

## 🎯 Repository Overview

### Project Type
This is a **demonstration and educational repository** showcasing Google Cloud Vertex AI generative AI APIs through:
- A main web application (Imagen Creative Studio)
- 5 experimental standalone applications
- 5 MCP (Model Context Protocol) servers for AI agent development

### Technology Stack
- **Frontend:** Mesop (Python-based reactive UI framework)
- **Backend:** Python 3.13+, Go 1.24.2+
- **APIs:** Google Cloud Vertex AI (Imagen 3, Gemini 1.5, Veo 2, Chirp 3)
- **Infrastructure:** Google Cloud Run, GCS, Firestore, Cloud Spanner
- **Frameworks:** FastAPI, Flask, Mesop

### Repository Goals
1. Demonstrate Vertex AI creative APIs through interactive UIs
2. Provide production-ready integration examples
3. Enable rapid prototyping of generative AI features
4. Support AI agent development via MCP servers

---

## 🗂️ Codebase Structure

### Root Directory Layout

```
vertex-ai-creative-studio/
├── main.py                      # Main Mesop app (748 lines)
├── requirements.txt             # Python dependencies
├── Procfile                     # Cloud Run deployment config
├── env_template                 # Environment variable template
│
├── config/                      # Configuration module
│   ├── __init__.py
│   └── default.py              # Config dataclass (102 lines)
│
├── models/                      # Data models
│   ├── __init__.py
│   └── image_models.py         # ImageModel TypedDict
│
├── prompts/                     # AI prompt templates
│   ├── __init__.py
│   ├── critics.py              # Gemini critique prompts
│   └── imagen_prompts.json     # Preset image prompts
│
├── svg_icon/                    # Web components
│   └── svg_icon_component.py   # SVG icon renderer
│
├── screenshots/                 # UI documentation images
│
└── experiments/                 # Standalone applications
    ├── veo-app/                # Veo 2 video generation
    ├── babel/                  # Chirp 3 voice synthesis
    ├── arena/                  # Image model leaderboard
    ├── creative_podcast_assistant/  # Notebook demo
    └── mcp-genmedia/           # MCP servers
```

### Experiments Directory Structure

Each experiment follows a consistent pattern:

```
experiments/<experiment-name>/
├── README.md                    # Comprehensive documentation
├── main.py or main.go          # Entry point
├── pyproject.toml or go.mod    # Dependencies
├── Dockerfile                  # Container config (if applicable)
│
├── config/                     # Configuration
├── components/                 # UI components (Mesop apps)
├── pages/                      # Page definitions (Mesop apps)
├── state/                      # Application state
├── models/                     # Data models
├── utils/                      # Utility functions
└── test/                       # Tests (limited)
```

### Key File Locations

| Component | Location | Lines | Purpose |
|-----------|----------|-------|---------|
| Main UI | `main.py` | 748 | Mesop app with image generation |
| Config | `config/default.py` | 102 | All configuration variables |
| Prompts | `prompts/critics.py` | ~140 | AI critique templates |
| Image Models | `models/image_models.py` | ~20 | Type definitions |
| Veo App | `experiments/veo-app/main.py` | 156 | Video generation app |
| Babel Backend | `experiments/babel/main.go` | 527 | Go service for Chirp 3 |
| Babel Frontend | `experiments/babel/app/main.py` | 379 | Mesop UI for Babel |
| Arena App | `experiments/arena/main.py` | 93 | Leaderboard app |
| MCP Servers | `experiments/mcp-genmedia/mcp-genmedia-go/` | Various | 5 Go servers |

---

## 🔄 Development Workflows

### Setting Up Local Development

**Prerequisites:**
- Python 3.13+
- Go 1.24.2+ (for Go-based experiments and MCP servers)
- Google Cloud SDK (`gcloud`)
- Google Cloud project with Vertex AI APIs enabled

**Steps:**

1. **Clone and Navigate:**
```bash
cd /home/user/vertex-ai-creative-studio
```

2. **Configure Environment:**
```bash
# Copy template
cp env_template .env

# Edit .env with your values:
# PROJECT_ID=your-gcp-project-id
# IMAGE_CREATION_BUCKET=your-gcp-project-id-genmedia

# Load environment
source .env
```

3. **Create GCS Bucket:**
```bash
gcloud storage buckets create gs://${IMAGE_CREATION_BUCKET} \
  --location=US \
  --default-storage-class=STANDARD
```

4. **Python Setup:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

5. **Run Main App:**
```bash
mesop main.py
```

6. **Run Experiments:**
```bash
# Veo app
cd experiments/veo-app && mesop main.py

# Babel (requires Go)
cd experiments/babel
go build
./babel --help  # CLI mode
# OR
cd app && mesop main.py  # Web UI

# Arena
cd experiments/arena && mesop main.py
```

### Git Workflow

**Branch Naming:**
- Feature branches: `claude/<feature-name>-<session-id>`
- Example: `claude/document-repo-status-01BQHhiyEa64zB2U6EcTBvVD`

**Important:** All pushes must use branches starting with `claude/` and ending with matching session ID, otherwise push fails with 403.

**Git Commands:**
```bash
# Always use -u flag for push
git push -u origin <branch-name>

# Fetch specific branches
git fetch origin <branch-name>

# Pull from specific branch
git pull origin <branch-name>

# Retry on network errors with exponential backoff:
# 1st retry: 2s, 2nd: 4s, 3rd: 8s, 4th: 16s
```

### Dependency Management

**Automated Updates:**
- Renovate Bot automatically creates PRs for dependency updates
- Review and merge dependency PRs regularly
- Recent activity: 20+ dependency updates merged

**Manual Updates:**
```bash
# Python
pip install --upgrade <package>
pip freeze > requirements.txt

# Go
cd experiments/babel
go get -u <package>
go mod tidy
```

---

## 🔑 Key Conventions

### Code Style

#### Python
- **Style Guide:** Follow PEP 8
- **Line Length:** 80-100 characters (flexible)
- **Imports:** Group by standard library, third-party, local
- **Type Hints:** Use for function signatures (encouraged but not enforced)
- **Docstrings:** Google-style docstrings for modules and functions

**Example:**
```python
def generate_images(input_txt: str) -> None:
    """Generate images using Imagen model.

    Args:
        input_txt: The prompt text for image generation

    Returns:
        None. Updates state.image_output directly.
    """
    state = me.state(State)
    # Implementation...
```

#### Go
- **Style Guide:** Follow Go standard conventions (gofmt)
- **Naming:** CamelCase for exported, camelCase for unexported
- **Error Handling:** Always check errors, return early
- **Comments:** Godoc-style comments for exported functions

**Example:**
```go
// GenerateVideo creates a video using Veo 2 API
func GenerateVideo(ctx context.Context, prompt string) (*Video, error) {
    if prompt == "" {
        return nil, errors.New("prompt cannot be empty")
    }
    // Implementation...
}
```

### Naming Conventions

#### Files
- Python: `snake_case.py`
- Go: `lowercase.go` or `camelCase.go`
- Config: `default.py`, `config.py`
- Tests: `test_<module>.py` or `<module>_test.go`

#### Variables
- Python: `snake_case` for variables and functions
- Python: `UPPER_CASE` for constants
- Python: `PascalCase` for classes
- Go: `camelCase` for unexported, `PascalCase` for exported

#### State Management (Mesop)
- Use `@me.stateclass` decorator
- State class named `State`
- Initialize with `field(default_factory=...)`
- Access with `state = me.state(State)`

**Example:**
```python
@dataclass
@me.stateclass
class State:
    """Application state."""
    image_output: list[str] = field(default_factory=list)
    is_loading: bool = False
```

### Project Structure Conventions

1. **Configuration:** All config in `config/default.py` using dataclasses
2. **Models:** Type definitions in `models/` directory
3. **Prompts:** AI prompts in `prompts/` directory
4. **Components:** Reusable UI components in `components/` (experiments)
5. **Pages:** Page-level components in `pages/` (experiments)
6. **State:** State management in `state/` (experiments)

---

## 🐍 Working with Python Code

### Main Application Architecture

**State Management Pattern:**
```python
# 1. Define state
@dataclass
@me.stateclass
class State:
    prompt: str = ""
    images: list[str] = field(default_factory=list)

# 2. Event handlers
def on_click_generate(e: me.ClickEvent):
    state = me.state(State)
    state.is_loading = True
    yield  # Update UI
    generate_images(state.prompt)
    state.is_loading = False
    yield  # Update UI again

# 3. Business logic
def generate_images(prompt: str):
    state = me.state(State)
    # Call Vertex AI API
    # Update state.images
```

### Working with Vertex AI APIs

**Pattern 1: Imagen 3 Image Generation**
```python
import vertexai
from vertexai.preview.vision_models import ImageGenerationModel

vertexai.init(project=PROJECT_ID, location=LOCATION)

# Load model
model = ImageGenerationModel.from_pretrained("imagen-3.0-fast-generate-001")

# Generate
response = model.generate_images(
    prompt="A beautiful sunset",
    number_of_images=3,
    aspect_ratio="1:1",
    output_gcs_uri=f"gs://{bucket}",
    add_watermark=True,
    negative_prompt="blurry, low quality"
)

# Access results
for img in response.images:
    gcs_uri = img._gcs_uri
    base64_string = img._as_base64_string()
```

**Pattern 2: Gemini Multimodal**
```python
from vertexai.generative_models import GenerativeModel, Part

model = GenerativeModel("gemini-1.5-flash")

# Text generation
response = model.generate_content("Rewrite this prompt: ...")

# Multimodal (text + image)
response = model.generate_content([
    "Provide commentary on this image:",
    Part.from_uri(gcs_uri, mime_type="image/png")
])

text = response.text
```

### Configuration Access Pattern

```python
from config.default import Config

cfg = Config()

# Access configuration
project_id = cfg.PROJECT_ID
bucket = cfg.IMAGE_CREATION_BUCKET
model_name = cfg.MODEL_IMAGEN3_FAST

# Access Gemini settings
temperature = cfg.gemini_settings.generation["temperature"]
safety = cfg.gemini_settings.safety_settings
```

### Error Handling

**Always handle Google Cloud API errors:**
```python
from google.api_core import exceptions

try:
    response = model.generate_images(prompt=prompt)
except exceptions.PermissionDenied:
    print("Permission denied. Check service account roles.")
except exceptions.InvalidArgument as e:
    print(f"Invalid argument: {e}")
except Exception as e:
    print(f"Unexpected error: {e}")
```

### Environment Variables

**Reading:**
```python
import os

PROJECT_ID = os.environ.get("PROJECT_ID", "")
BUCKET = os.getenv("IMAGE_CREATION_BUCKET", "")
LOCATION = os.getenv("LOCATION", "us-central1")
```

**Validation:**
```python
if not PROJECT_ID:
    raise ValueError("PROJECT_ID environment variable must be set")
```

---

## 🔧 Working with Go Code

### MCP Server Architecture

**Standard MCP Server Structure:**
```go
package main

import (
    "context"
    "github.com/mark3labs/mcp-go/server"
)

func main() {
    // Create server
    s := server.NewMCPServer(
        "server-name",
        "1.0.0",
        server.WithToolCapabilities(true),
    )

    // Register tools
    s.AddTool(
        "tool_name",
        "Tool description",
        map[string]interface{}{
            "type": "object",
            "properties": map[string]interface{}{
                "param": map[string]string{"type": "string"},
            },
        },
        toolHandler,
    )

    // Start server
    s.Serve()
}

func toolHandler(ctx context.Context, args map[string]interface{}) (*server.ToolResponse, error) {
    // Implementation
    return &server.ToolResponse{
        Content: []interface{}{
            map[string]string{
                "type": "text",
                "text": "Response",
            },
        },
    }, nil
}
```

### Google Cloud API Integration (Go)

**Pattern: Vertex AI GenAI Client**
```go
import (
    "context"
    "cloud.google.com/go/vertexai/genai"
)

func generateContent(ctx context.Context, projectID, location string) error {
    client, err := genai.NewClient(ctx, projectID, location)
    if err != nil {
        return fmt.Errorf("failed to create client: %w", err)
    }
    defer client.Close()

    model := client.GenerativeModel("gemini-1.5-flash")
    resp, err := model.GenerateContent(ctx, genai.Text("Hello"))
    if err != nil {
        return fmt.Errorf("failed to generate: %w", err)
    }

    // Process response
    return nil
}
```

### Error Handling in Go

**Always use explicit error checking:**
```go
// Good
file, err := os.Open("file.txt")
if err != nil {
    return fmt.Errorf("failed to open file: %w", err)
}
defer file.Close()

// Bad
file, _ := os.Open("file.txt")  // Never ignore errors
```

**Handle specific Google Cloud errors:**
```go
import "google.golang.org/api/googleapi"

resp, err := client.GenerateVideo(ctx, req)
if err != nil {
    if gerr, ok := err.(*googleapi.Error); ok {
        if gerr.Code == 403 {
            // TODO: Add break on 403, permission denied
            return fmt.Errorf("permission denied: %w", err)
        }
    }
    return fmt.Errorf("API error: %w", err)
}
```

---

## 🧪 Working with Experiments

### Experiment Development Pattern

Each experiment follows this lifecycle:

1. **Standalone Development** - Develop in `experiments/<name>/`
2. **Documentation** - Comprehensive README.md
3. **Testing** - Local testing and validation
4. **Integration Planning** - Design integration into main app
5. **Integration** - Merge into main Creative Studio (future)

### Current Experiment Status

| Experiment | Status | Integration Status |
|------------|--------|-------------------|
| Veo App | Active Development | Not integrated |
| Babel | Production-Ready | Not integrated |
| Arena | Active, Setup Required | Not integrated |
| Podcast Assistant | Demo Notebook | N/A |
| MCP Servers | Production-Ready | Standalone tools |

### Adding a New Experiment

**Steps:**

1. **Create Directory:**
```bash
mkdir -p experiments/my-experiment
cd experiments/my-experiment
```

2. **Initialize Project:**
```bash
# Python
cat > pyproject.toml <<EOF
[project]
name = "my-experiment"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "mesop>=0.9.3",
    "google-cloud-aiplatform>=1.79.0",
]
EOF

# Or Go
go mod init github.com/GoogleCloudPlatform/vertex-ai-creative-studio/experiments/my-experiment
```

3. **Create Main File:**
```python
# main.py
import mesop as me

@me.page(path="/", title="My Experiment")
def page():
    me.text("Hello, World!")
```

4. **Create README:**
```markdown
# My Experiment

## Purpose
...

## Setup
...

## Usage
...
```

5. **Add to experiments/README.md:**
```markdown
* My Experiment - Description of what it does
```

---

## ⚙️ Configuration Management

### Configuration Hierarchy

1. **Environment Variables** (highest priority)
   - Loaded from `.env` file or shell environment
   - Required: `PROJECT_ID`, `IMAGE_CREATION_BUCKET`
   - Optional: `LOCATION` (defaults to `us-central1`)

2. **Config Dataclass** (`config/default.py`)
   - Central configuration for application
   - Model names, generation parameters, safety settings
   - Image modifiers and UI defaults

3. **Experiment-Specific Config** (in each experiment)
   - Experiment-level overrides
   - Database connections (Arena: Firestore, Spanner)
   - Experiment-specific settings

### Adding New Configuration

**Step 1: Add to Config class**
```python
# config/default.py
@dataclass
class Config:
    # Existing fields...
    NEW_SETTING: str = "default_value"
    NEW_MODEL: str = "model-name"
```

**Step 2: Use in code**
```python
from config.default import Config

cfg = Config()
setting = cfg.NEW_SETTING
```

**Step 3: Document in README**
```markdown
### Environment Variables

- `NEW_SETTING`: Description of what it does
```

### Environment-Specific Configuration

**Development:**
```bash
# .env
PROJECT_ID=my-dev-project
IMAGE_CREATION_BUCKET=my-dev-bucket
LOCATION=us-central1
```

**Production (Cloud Run):**
```bash
gcloud run deploy ... \
  --update-env-vars=PROJECT_ID=$PROJECT_ID,IMAGE_CREATION_BUCKET=$BUCKET
```

---

## 🧪 Testing Guidelines

### Current Testing State

**Reality Check:**
- ⚠️ Limited test coverage in main application
- ⚠️ Some experiments have test directories but minimal tests
- ✅ Manual testing via UI is primary validation method
- ✅ Integration testing happens through actual API calls

### Adding Tests (Recommended)

**Structure:**
```
vertex-ai-creative-studio/
├── tests/                    # Main app tests
│   ├── __init__.py
│   ├── test_main.py         # UI component tests
│   ├── test_config.py       # Configuration tests
│   └── test_integration.py  # API integration tests
│
└── experiments/
    └── <experiment>/
        └── tests/
            └── test_<module>.py
```

**Example Test (pytest):**
```python
# tests/test_config.py
import pytest
from config.default import Config

def test_config_initialization():
    """Test that Config initializes with defaults."""
    cfg = Config()
    assert cfg.TEMPERATURE == 0.8
    assert cfg.TOP_P == 0.97
    assert cfg.MODEL_IMAGEN3_FAST == "imagen-3.0-fast-generate-001"

def test_gemini_settings():
    """Test that Gemini settings are configured."""
    cfg = Config()
    assert "temperature" in cfg.gemini_settings.generation
    assert cfg.gemini_settings.generation["temperature"] == 0.8

@pytest.fixture
def mock_env(monkeypatch):
    """Mock environment variables for testing."""
    monkeypatch.setenv("PROJECT_ID", "test-project")
    monkeypatch.setenv("IMAGE_CREATION_BUCKET", "test-bucket")
```

**Running Tests:**
```bash
# Install pytest
pip install pytest pytest-cov

# Run all tests
pytest

# Run with coverage
pytest --cov=. --cov-report=html

# Run specific test file
pytest tests/test_config.py

# Run specific test
pytest tests/test_config.py::test_config_initialization
```

### Manual Testing Checklist

When making changes, test:

- [ ] Main app loads without errors
- [ ] Image generation works with Imagen 3 Fast
- [ ] Image generation works with Imagen 3
- [ ] Prompt rewriter generates valid prompts
- [ ] Image commentary provides useful feedback
- [ ] Advanced controls toggle works
- [ ] All style modifiers apply correctly
- [ ] Negative prompt works
- [ ] Random prompt generator works
- [ ] Images upload to GCS correctly
- [ ] Experiment apps load and function

---

## 🚀 Deployment Procedures

### Local Development

**Main App:**
```bash
source .env
mesop main.py
# Open browser to http://localhost:32123
```

**Experiments:**
```bash
# Veo
cd experiments/veo-app && mesop main.py

# Babel (web UI)
cd experiments/babel/app && mesop main.py

# Babel (CLI)
cd experiments/babel
go build
./babel --text "Hello" --voice "en-US-Journey-F"

# Arena
cd experiments/arena && mesop main.py
```

### Cloud Run Deployment

**Main Application:**

1. **Set Variables:**
```bash
export PROJECT_ID=$(gcloud config get project)
export BUCKET=${PROJECT_ID}-genmedia
export SA_NAME=sa-genmedia-creative-studio
```

2. **Create Service Account:**
```bash
gcloud iam service-accounts create $SA_NAME \
  --project=$PROJECT_ID

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$SA_NAME@$PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/aiplatform.user"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$SA_NAME@$PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/storage.objectUser"
```

3. **Deploy:**
```bash
gcloud run deploy creative-studio \
  --source . \
  --allow-unauthenticated \
  --region us-central1 \
  --service-account $SA_NAME@$PROJECT_ID.iam.gserviceaccount.com \
  --update-env-vars=IMAGE_CREATION_BUCKET=$BUCKET,PROJECT_ID=$PROJECT_ID
```

**Experiments (Example: Babel):**

```bash
cd experiments/babel

# Build and deploy
gcloud run deploy babel \
  --source . \
  --allow-unauthenticated \
  --region us-central1 \
  --update-env-vars=PROJECT_ID=$PROJECT_ID
```

### Docker Deployment

**Build Container:**
```bash
# For experiments with Dockerfile (Babel, Arena)
cd experiments/babel
docker build -t babel:latest .

# Run locally
docker run -p 8080:8080 \
  -e PROJECT_ID=$PROJECT_ID \
  babel:latest
```

### MCP Server Installation

**Install from source:**
```bash
# Imagen MCP
go install github.com/GoogleCloudPlatform/vertex-ai-creative-studio/experiments/mcp-genmedia/mcp-genmedia-go/mcp-imagen-go@v0.1.0-alpha

# Veo MCP
go install github.com/GoogleCloudPlatform/vertex-ai-creative-studio/experiments/mcp-genmedia/mcp-genmedia-go/mcp-veo-go@v0.1.0-alpha

# Chirp 3 MCP
go install github.com/GoogleCloudPlatform/vertex-ai-creative-studio/experiments/mcp-genmedia/mcp-genmedia-go/mcp-chirp3-go@v0.1.0-alpha
```

**Use with Claude Desktop:**
```json
{
  "mcpServers": {
    "imagen": {
      "command": "mcp-imagen-go",
      "env": {
        "PROJECT_ID": "your-project-id"
      }
    }
  }
}
```

---

## 🛠️ Common Tasks

### Task 1: Add a New Imagen Preset Prompt

**File:** `prompts/imagen_prompts.json`

```json
{
  "prompts": [
    {
      "category": "Nature",
      "prompt": "A serene mountain landscape at sunrise"
    },
    {
      "category": "YOUR_CATEGORY",
      "prompt": "YOUR_PROMPT_TEXT"
    }
  ]
}
```

### Task 2: Add a New Style Modifier

**Step 1:** Add to config
```python
# config/default.py
@dataclass
class Config:
    image_modifiers: list[str] = field(
        default_factory=lambda: [
            "aspect_ratio",
            "content_type",
            "color_tone",
            "lighting",
            "composition",
            "new_modifier",  # Add here
        ]
    )
```

**Step 2:** Add default value to State
```python
# main.py
@dataclass
@me.stateclass
class State:
    # Existing modifiers...
    image_new_modifier: str = "Default Value"
```

**Step 3:** Add UI control in main.py (find the UI section)

### Task 3: Update Vertex AI SDK Version

**Step 1:** Update requirements.txt
```
google-cloud-aiplatform>=1.80.0  # Update version
```

**Step 2:** Update virtual environment
```bash
source venv/bin/activate
pip install --upgrade google-cloud-aiplatform
pip freeze > requirements.txt
```

**Step 3:** Test locally
```bash
mesop main.py
```

**Step 4:** Commit changes
```bash
git add requirements.txt
git commit -m "chore: update google-cloud-aiplatform to 1.80.0"
git push -u origin <branch-name>
```

### Task 4: Add Error Logging

**Pattern:**
```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

try:
    response = model.generate_images(prompt=prompt)
except Exception as e:
    logger.error(f"Image generation failed: {e}", exc_info=True)
    state.error_message = "Image generation failed. Please try again."
```

### Task 5: Fix TODOs

**Current TODOs:**

1. **Babel speak.go:line ~XXX**
```go
// TODO add break on 403, permission denied
if gerr, ok := err.(*googleapi.Error); ok {
    if gerr.Code == 403 {
        return fmt.Errorf("permission denied: %w", err)  // Add break/return here
    }
}
```

2. **Arena spanner_config.py**
```python
# TODO: DEPLOYMENT - Uncomment the following line to create the schema and tables
# Create automated script or environment variable to control this
```

3. **Arena arena.py**
```python
# TODO this is an initialization function that should be extracted
# Extract to separate module: utils/initialization.py
```

---

## 🔍 Troubleshooting

### Common Issues

#### Issue 1: "Permission denied" errors

**Symptom:** API calls fail with 403 errors

**Solutions:**
1. Check Application Default Credentials:
```bash
gcloud auth application-default login
```

2. Verify service account roles:
```bash
gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:$SA_EMAIL"
```

3. Ensure required APIs are enabled:
```bash
gcloud services enable aiplatform.googleapis.com
gcloud services enable storage.googleapis.com
```

#### Issue 2: "Environment variable not set" errors

**Symptom:** Application fails to start with missing env var error

**Solutions:**
1. Check .env file exists and is loaded:
```bash
source .env
echo $PROJECT_ID
```

2. Verify env_template was copied:
```bash
cp env_template .env
# Edit .env with your values
```

#### Issue 3: GCS bucket not found

**Symptom:** Image generation fails with bucket error

**Solutions:**
1. Create bucket:
```bash
gcloud storage buckets create gs://${IMAGE_CREATION_BUCKET} --location=US
```

2. Verify bucket access:
```bash
gcloud storage ls gs://${IMAGE_CREATION_BUCKET}
```

#### Issue 4: Import errors in Python

**Symptom:** ModuleNotFoundError

**Solutions:**
1. Activate virtual environment:
```bash
source venv/bin/activate
```

2. Reinstall requirements:
```bash
pip install -r requirements.txt
```

3. Check Python version:
```bash
python --version  # Should be 3.13+
```

#### Issue 5: Mesop not starting

**Symptom:** Command not found or import error

**Solutions:**
1. Install Mesop:
```bash
pip install mesop
```

2. Check installation:
```bash
mesop --version
```

3. Use python -m mesop:
```bash
python -m mesop main.py
```

#### Issue 6: Database connection errors (Arena)

**Symptom:** Firestore or Spanner connection fails

**Solutions:**
1. Enable APIs:
```bash
gcloud services enable firestore.googleapis.com
gcloud services enable spanner.googleapis.com
```

2. Create database instances (see Arena README)

3. Check config files in experiments/arena/config/

---

## 💡 Best Practices

### For AI Assistants

#### DO:

✅ **Read existing code before making changes**
- Use Read tool to understand current implementation
- Check related files for patterns and conventions
- Review config files to understand settings

✅ **Follow existing patterns**
- Match coding style of surrounding code
- Use same error handling patterns
- Follow same state management approach

✅ **Test changes locally**
- Run `mesop main.py` after Python changes
- Test experiments in their directories
- Verify no import errors or exceptions

✅ **Update documentation**
- Add comments for complex logic
- Update README.md if adding features
- Document new environment variables

✅ **Handle errors gracefully**
- Always check for exceptions from Google Cloud APIs
- Provide user-friendly error messages
- Log errors with context

✅ **Use configuration system**
- Add new settings to Config class
- Don't hardcode values
- Use environment variables for secrets

✅ **Respect the architecture**
- Main app focuses on Imagen
- Experiments are standalone
- MCP servers are independent tools

#### DON'T:

❌ **Don't hardcode credentials**
- Never commit API keys, tokens, or passwords
- Use environment variables or Application Default Credentials
- Check .gitignore includes .env files

❌ **Don't break existing functionality**
- Test main workflows after changes
- Don't remove features without discussion
- Maintain backward compatibility

❌ **Don't ignore TODOs without addressing them**
- Document why TODOs are postponed
- Create issues for tracking if needed
- Fix critical TODOs before adding features

❌ **Don't skip error handling**
- Always handle potential exceptions
- Don't use bare `except:` clauses
- Provide meaningful error messages

❌ **Don't modify experiment code without testing**
- Each experiment has unique dependencies
- Test in experiment's directory
- Check README for setup requirements

❌ **Don't commit untested code**
- Run local tests before committing
- Verify imports work
- Test in clean environment if possible

### Code Quality Checklist

Before committing changes:

- [ ] Code follows existing style conventions
- [ ] All imports are organized properly
- [ ] Functions have docstrings
- [ ] Error handling is comprehensive
- [ ] Configuration is used (not hardcoded values)
- [ ] No sensitive data is committed
- [ ] README is updated if needed
- [ ] Local testing passed
- [ ] No new TODO comments without justification

### Documentation Standards

When documenting code:

1. **Module-level docstring:**
```python
"""Module for generating images using Imagen 3.

This module provides functions for interacting with Google Cloud
Vertex AI Imagen 3 API to generate images from text prompts.
"""
```

2. **Function docstring:**
```python
def generate_images(prompt: str, count: int = 3) -> list[str]:
    """Generate images from a text prompt.

    Args:
        prompt: The text description for image generation
        count: Number of images to generate (default: 3)

    Returns:
        List of GCS URIs for generated images

    Raises:
        ValueError: If prompt is empty
        PermissionDenied: If API access is denied
    """
```

3. **Inline comments:**
```python
# Calculate style modifiers from user selections
modifiers = []
for mod in cfg.image_modifiers:
    if mod != "aspect_ratio":  # Aspect ratio handled separately
        if getattr(state, f"image_{mod}") != "None":
            modifiers.append(getattr(state, f"image_{mod}"))
```

### Performance Considerations

1. **API Call Optimization:**
   - Batch requests when possible
   - Use async/await for concurrent operations
   - Cache responses when appropriate

2. **State Management:**
   - Minimize state updates (each triggers UI re-render)
   - Use `yield` strategically in Mesop event handlers
   - Clear old data before generating new results

3. **Resource Usage:**
   - Close clients and connections properly
   - Use context managers for file operations
   - Clean up temporary files

---

## 📖 Additional Resources

### Documentation Links

- **Mesop:** https://google.github.io/mesop/
- **Vertex AI Python SDK:** https://cloud.google.com/vertex-ai/docs/python-sdk/use-vertex-ai-python-sdk
- **Imagen 3:** https://cloud.google.com/vertex-ai/generative-ai/docs/image/overview
- **Gemini API:** https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/gemini
- **Veo 2:** https://cloud.google.com/vertex-ai/generative-ai/docs/video/overview
- **Chirp 3:** https://cloud.google.com/text-to-speech/docs/chirp-voices
- **MCP Protocol:** https://github.com/mark3labs/mcp-go

### Internal Documentation

- Main README: `/README.md`
- Experiments Overview: `/experiments/README.md`
- Veo App: `/experiments/veo-app/README.md`
- Babel: `/experiments/babel/README.md`
- Arena: `/experiments/arena/README.md`
- MCP Servers: `/experiments/mcp-genmedia/README.md`
- Status Updates: `/UPDATES.md` (this document companion)

### Getting Help

1. Check README files in relevant directories
2. Review code comments and docstrings
3. Look for similar implementations in other experiments
4. Check Google Cloud documentation for API details
5. Review commit history for context on changes

---

## 🎓 Learning Path for New AI Assistants

### Phase 1: Understanding (First Session)
1. Read this CLAUDE.md file completely
2. Read main README.md
3. Read UPDATES.md for current status
4. Explore main.py to understand UI framework
5. Review config/default.py for settings

### Phase 2: Exploration (Ongoing)
1. Run main application locally
2. Explore one experiment (start with Veo or Babel)
3. Read experiment READMEs
4. Understand state management pattern in Mesop
5. Review Vertex AI API integration patterns

### Phase 3: Contribution (When Ready)
1. Fix a TODO item (start with documentation)
2. Add a test case
3. Improve error handling
4. Add a feature to an experiment
5. Update documentation

---

## 🔄 Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-11-17 | Initial creation of CLAUDE.md |

---

**Remember:** This is a demonstration project. Quality, documentation, and user experience are priorities. Always test thoroughly and document your changes.

**Questions?** Check the documentation first, then ask the user or refer to Google Cloud documentation.

**Happy Coding! 🚀**
