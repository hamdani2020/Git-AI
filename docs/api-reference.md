# API Reference

# git-ai API Reference

Version: 1.0
Last Updated: 2026-02-26

---

## Overview

This document provides detailed API documentation for `git-ai` components, interfaces, and configuration schemas.

---

## CLI Interface

### Main Command

```bash
git-ai [OPTIONS]
```

### Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `--provider` | string | config | AI provider to use (openai, bedrock, anthropic, ollama) |
| `--model` | string | config | Model name to use |
| `--interactive` | flag | false | Enable interactive mode |
| `--dry-run` | flag | false | Generate message without committing |
| `--changelog` | flag | false | Generate changelog format |
| `--verbose` | flag | false | Enable verbose logging |
| `--config` | path | ~/.git-ai/config.yaml | Path to config file |
| `--version` | flag | - | Show version and exit |
| `--help` | flag | - | Show help message |

### Examples

```bash
# Basic usage
git-ai

# Use specific provider
git-ai --provider anthropic

# Interactive mode
git-ai --interactive

# Dry run (no commit)
git-ai --dry-run

# Use specific model
git-ai --provider openai --model gpt-4

# Verbose output
git-ai --verbose
```

---

## Configuration Schema

### Config File Format

Location: `~/.git-ai/config.yaml`

```yaml
# Provider settings
default_provider: openai
model: gpt-4o-mini
temperature: 0.2

# Diff processing
max_diff_size: 20000
chunk_size: 5000

# Commit style
commit_style: conventional
max_summary_length: 72

# Security
exclude_patterns:
  - "*.env"
  - "*.pem"
  - "secrets/"
  - ".aws/"
  
secret_patterns:
  - "AKIA[0-9A-Z]{16}"
  - "eyJ[A-Za-z0-9-_=]+\\.[A-Za-z0-9-_=]+"

# API keys (optional - prefer environment variables)
api_keys:
  openai: ${OPENAI_API_KEY}
  anthropic: ${ANTHROPIC_API_KEY}

# Provider-specific settings
providers:
  openai:
    model: gpt-4o-mini
    temperature: 0.2
    max_tokens: 500
    
  bedrock:
    model: amazon.nova-pro-v1:0
    region: us-east-1
    
  anthropic:
    model: claude-3-sonnet-20240229
    max_tokens: 500
    
  ollama:
    model: llama2
    base_url: http://localhost:11434
```

### Config Object

```python
@dataclass
class Config:
    """Main configuration object."""
    
    # Provider settings
    default_provider: str = "openai"
    model: str = "gpt-4o-mini"
    temperature: float = 0.2
    
    # Diff processing
    max_diff_size: int = 20000
    chunk_size: int = 5000
    
    # Commit style
    commit_style: str = "conventional"
    max_summary_length: int = 72
    
    # Security
    exclude_patterns: List[str] = field(default_factory=list)
    secret_patterns: List[str] = field(default_factory=list)
    
    # API keys
    api_keys: Dict[str, str] = field(default_factory=dict)
    
    # Provider configs
    providers: Dict[str, ProviderConfig] = field(default_factory=dict)
```

---

## Core Components

### DiffEngine

```python
class DiffEngine:
    """Extract and process Git diffs."""
    
    def get_staged_diff(self) -> DiffResult:
        """
        Get staged changes from Git.
        
        Returns:
            DiffResult object containing parsed diff
            
        Raises:
            GitError: If git command fails
            NoDiffError: If no staged changes found
        """
        pass
    
    def parse_diff(self, raw_diff: str) -> DiffResult:
        """
        Parse raw git diff output.
        
        Args:
            raw_diff: Raw output from git diff command
            
        Returns:
            Structured DiffResult object
        """
        pass
    
    def chunk_diff(self, diff: DiffResult, chunk_size: int) -> List[str]:
        """
        Split large diff into chunks.
        
        Args:
            diff: DiffResult to chunk
            chunk_size: Maximum size per chunk
            
        Returns:
            List of diff chunks
        """
        pass
```

#### DiffResult

```python
@dataclass
class DiffResult:
    """Structured git diff result."""
    
    files_changed: List[str]
    additions: int
    deletions: int
    raw_diff: str
    is_binary: bool
    total_lines: int
    
    def is_empty(self) -> bool:
        """Check if diff is empty."""
        return self.total_lines == 0
    
    def exceeds_size(self, max_size: int) -> bool:
        """Check if diff exceeds size limit."""
        return self.total_lines > max_size
```

---

### SecurityFilter

```python
class SecurityFilter:
    """Detect and mask sensitive information."""
    
    def __init__(self, config: Config):
        """
        Initialize security filter.
        
        Args:
            config: Configuration with patterns and exclusions
        """
        pass
    
    def scan_for_secrets(self, diff: str) -> SecurityScanResult:
        """
        Scan diff for sensitive information.
        
        Args:
            diff: Git diff content to scan
            
        Returns:
            SecurityScanResult with detected patterns
        """
        pass
    
    def mask_sensitive_data(self, diff: str) -> str:
        """
        Mask detected secrets in diff.
        
        Args:
            diff: Original diff content
            
        Returns:
            Diff with secrets replaced by [REDACTED]
        """
        pass
    
    def apply_exclude_patterns(self, files: List[str]) -> List[str]:
        """
        Filter files based on exclude patterns.
        
        Args:
            files: List of file paths
            
        Returns:
            Filtered list excluding matched patterns
        """
        pass
```

#### SecurityScanResult

```python
@dataclass
class SecurityScanResult:
    """Result of security scan."""
    
    has_secrets: bool
    detected_patterns: List[str]
    masked_diff: str
    excluded_files: List[str]
```

---

### PromptBuilder

```python
class PromptBuilder:
    """Construct LLM prompts."""
    
    def build_prompt(
        self,
        diff: str,
        style: str = "conventional",
        context: Optional[str] = None
    ) -> str:
        """
        Build prompt for LLM.
        
        Args:
            diff: Filtered git diff
            style: Commit message style (conventional, semantic, etc.)
            context: Optional additional context
            
        Returns:
            Formatted prompt string
        """
        pass
    
    def optimize_diff_context(self, diff: str, max_tokens: int) -> str:
        """
        Optimize diff for token limits.
        
        Args:
            diff: Original diff
            max_tokens: Maximum token count
            
        Returns:
            Optimized diff string
        """
        pass
```

---

### Provider Interface

```python
class BaseProvider(ABC):
    """Base interface for AI providers."""
    
    @abstractmethod
    async def generate(self, prompt: str, config: Config) -> str:
        """
        Generate commit message from prompt.
        
        Args:
            prompt: Formatted prompt with diff
            config: Provider configuration
            
        Returns:
            Generated commit message
            
        Raises:
            ProviderError: If API call fails
            TimeoutError: If request times out
        """
        pass
    
    @abstractmethod
    def validate_config(self, config: Config) -> bool:
        """
        Validate provider-specific configuration.
        
        Args:
            config: Configuration to validate
            
        Returns:
            True if valid, False otherwise
        """
        pass
    
    def get_required_env_vars(self) -> List[str]:
        """
        Get list of required environment variables.
        
        Returns:
            List of environment variable names
        """
        return []
```

---

### OpenAI Provider

```python
class OpenAIProvider(BaseProvider):
    """OpenAI API provider implementation."""
    
    def __init__(self, config: Config):
        """
        Initialize OpenAI provider.
        
        Args:
            config: Configuration with API key and model
        """
        self.api_key = config.api_keys.get("openai") or os.getenv("OPENAI_API_KEY")
        self.model = config.providers.get("openai", {}).get("model", "gpt-4o-mini")
        self.client = OpenAI(api_key=self.api_key)
    
    async def generate(self, prompt: str, config: Config) -> str:
        """Generate using OpenAI API."""
        response = await self.client.chat.completions.create(
            model=self.model,
            messages=[{"role": "user", "content": prompt}],
            temperature=config.temperature,
            max_tokens=500,
        )
        return response.choices[0].message.content
    
    def validate_config(self, config: Config) -> bool:
        """Validate OpenAI configuration."""
        return self.api_key is not None
    
    def get_required_env_vars(self) -> List[str]:
        """Required environment variables."""
        return ["OPENAI_API_KEY"]
```

---

### Bedrock Provider

```python
class BedrockProvider(BaseProvider):
    """AWS Bedrock provider implementation."""
    
    def __init__(self, config: Config):
        """
        Initialize Bedrock provider.
        
        Args:
            config: Configuration with AWS settings
        """
        self.region = config.providers.get("bedrock", {}).get("region", "us-east-1")
        self.model = config.providers.get("bedrock", {}).get(
            "model", 
            "amazon.nova-pro-v1:0"
        )
        self.client = boto3.client("bedrock-runtime", region_name=self.region)
    
    async def generate(self, prompt: str, config: Config) -> str:
        """Generate using AWS Bedrock with Amazon Nova models."""
        body = json.dumps({
            "messages": [{"role": "user", "content": [{"text": prompt}]}],
            "inferenceConfig": {
                "max_new_tokens": 500,
                "temperature": config.temperature,
            }
        })
        
        response = self.client.invoke_model(
            modelId=self.model,
            body=body
        )
        
        result = json.loads(response["body"].read())
        return result["output"]["message"]["content"][0]["text"]
    
    def validate_config(self, config: Config) -> bool:
        """Validate Bedrock configuration."""
        # Check AWS credentials
        try:
            boto3.Session().get_credentials()
            return True
        except:
            return False
```

---

### Formatter

```python
class CommitFormatter:
    """Format and validate commit messages."""
    
    def parse_commit_message(self, raw_message: str) -> CommitMessage:
        """
        Parse LLM output into structured commit.
        
        Args:
            raw_message: Raw output from LLM
            
        Returns:
            Parsed CommitMessage object
            
        Raises:
            ValidationError: If format is invalid
        """
        pass
    
    def validate_format(self, message: CommitMessage) -> bool:
        """
        Validate conventional commit format.
        
        Args:
            message: CommitMessage to validate
            
        Returns:
            True if valid, False otherwise
        """
        pass
    
    def enforce_length_limits(self, message: CommitMessage) -> CommitMessage:
        """
        Enforce length limits on commit message.
        
        Args:
            message: Original message
            
        Returns:
            Message with enforced limits
        """
        pass
```

#### CommitMessage

```python
@dataclass
class CommitMessage:
    """Structured commit message."""
    
    type: str  # feat, fix, docs, etc.
    scope: Optional[str]  # Optional scope
    summary: str  # Short summary
    body: Optional[str]  # Optional body
    footer: Optional[str]  # Optional footer
    
    def format(self) -> str:
        """
        Format as git commit message.
        
        Returns:
            Formatted commit message string
        """
        parts = [f"{self.type}"]
        if self.scope:
            parts[0] += f"({self.scope})"
        parts[0] += f": {self.summary}"
        
        if self.body:
            parts.append("")
            parts.append(self.body)
        
        if self.footer:
            parts.append("")
            parts.append(self.footer)
        
        return "\n".join(parts)
    
    def is_valid(self) -> bool:
        """Check if message is valid."""
        valid_types = ["feat", "fix", "docs", "style", "refactor", "test", "chore", "perf", "ci"]
        return (
            self.type in valid_types
            and len(self.summary) <= 72
            and len(self.summary) > 0
        )
```

---

### CommitExecutor

```python
class CommitExecutor:
    """Execute git commits."""
    
    def execute_commit(self, message: CommitMessage) -> CommitResult:
        """
        Execute git commit with message.
        
        Args:
            message: Formatted commit message
            
        Returns:
            CommitResult with status
            
        Raises:
            GitError: If commit fails
        """
        pass
    
    def validate_pre_commit_hooks(self) -> bool:
        """
        Check if pre-commit hooks will pass.
        
        Returns:
            True if hooks pass, False otherwise
        """
        pass
```

#### CommitResult

```python
@dataclass
class CommitResult:
    """Result of git commit execution."""
    
    success: bool
    commit_hash: Optional[str]
    error_message: Optional[str]
```

---

## Error Types

### GitError

```python
class GitError(Exception):
    """Raised when git command fails."""
    pass
```

### NoDiffError

```python
class NoDiffError(Exception):
    """Raised when no staged changes found."""
    pass
```

### ProviderError

```python
class ProviderError(Exception):
    """Raised when provider API call fails."""
    
    def __init__(self, provider: str, message: str, status_code: Optional[int] = None):
        self.provider = provider
        self.message = message
        self.status_code = status_code
        super().__init__(f"{provider}: {message}")
```

### ValidationError

```python
class ValidationError(Exception):
    """Raised when validation fails."""
    pass
```

---

## Utility Functions

### Logger

```python
def setup_logger(level: str = "INFO") -> logging.Logger:
    """
    Setup application logger.
    
    Args:
        level: Log level (DEBUG, INFO, WARNING, ERROR)
        
    Returns:
        Configured logger instance
    """
    pass

def log_security_event(event_type: str, details: Dict[str, Any]) -> None:
    """
    Log security-related event.
    
    Args:
        event_type: Type of security event
        details: Event details (no sensitive data)
    """
    pass
```

### Validators

```python
def validate_git_repository() -> bool:
    """
    Check if current directory is a git repository.
    
    Returns:
        True if valid git repo, False otherwise
    """
    pass

def validate_api_key(key: str, provider: str) -> bool:
    """
    Validate API key format.
    
    Args:
        key: API key to validate
        provider: Provider name
        
    Returns:
        True if valid format, False otherwise
    """
    pass
```

---

## Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `OPENAI_API_KEY` | OpenAI API key | For OpenAI provider | - |
| `ANTHROPIC_API_KEY` | Anthropic API key | For Anthropic provider | - |
| `AWS_PROFILE` | AWS profile name | For Bedrock provider | default |
| `AWS_REGION` | AWS region | For Bedrock provider | us-east-1 |
| `GIT_AI_LOG_LEVEL` | Logging level | No | INFO |
| `GIT_AI_CONFIG` | Config file path | No | ~/.git-ai/config.yaml |

---

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | General error |
| 2 | No staged changes |
| 3 | Configuration error |
| 4 | Provider error |
| 5 | Validation error |
| 6 | Git error |
| 130 | User cancelled (Ctrl+C) |

---

## Provider Registry

```python
# src/git_ai/providers/__init__.py

PROVIDERS: Dict[str, Type[BaseProvider]] = {
    "openai": OpenAIProvider,
    "bedrock": BedrockProvider,
    "anthropic": AnthropicProvider,
    "ollama": OllamaProvider,
}

def get_provider(name: str, config: Config) -> BaseProvider:
    """
    Get provider instance by name.
    
    Args:
        name: Provider name
        config: Configuration object
        
    Returns:
        Provider instance
        
    Raises:
        ValueError: If provider not found
    """
    if name not in PROVIDERS:
        raise ValueError(f"Unknown provider: {name}")
    return PROVIDERS[name](config)
```

---

## Testing Utilities

### Mock Provider

```python
class MockProvider(BaseProvider):
    """Mock provider for testing."""
    
    def __init__(self, response: str = "feat: test commit"):
        self.response = response
    
    async def generate(self, prompt: str, config: Config) -> str:
        return self.response
    
    def validate_config(self, config: Config) -> bool:
        return True
```

### Test Fixtures

```python
@pytest.fixture
def sample_config() -> Config:
    """Provide test configuration."""
    return Config(
        default_provider="openai",
        model="gpt-4o-mini",
        max_diff_size=20000,
    )

@pytest.fixture
def sample_diff() -> str:
    """Provide sample git diff."""
    return """
diff --git a/src/main.py b/src/main.py
index 1234567..abcdefg 100644
--- a/src/main.py
+++ b/src/main.py
@@ -1,3 +1,6 @@
+def new_function():
+    return "Hello"
+
 def main():
     print("Hello World")
"""
```

---

## Version History

### v1.0.0
- Initial release
- OpenAI provider support
- Conventional commit format
- Interactive mode
- Security filtering

---

## See Also

- [User Guide](user-guide.md) - Usage examples and tutorials
- [Architecture](architecture.md) - Technical architecture details
- [Development Guide](development.md) - Contributing and development setup
