# Architecture Documentation

# git-ai Technical Architecture

Version: 1.0
Last Updated: 2026-02-26

---

## Overview

`git-ai` follows a pipeline architecture where each component has a single responsibility and can be tested in isolation. The system is designed to be provider-agnostic, secure by default, and optimized for terminal workflows.

---

## System Architecture

### High-Level Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│                         CLI Entry Point                      │
│                         (cli.py)                             │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                      Config Loader                           │
│  • Load ~/.git-ai/config.yaml                               │
│  • Merge with CLI flags                                      │
│  • Validate configuration                                    │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                      Diff Engine                             │
│  • Execute: git diff --cached                               │
│  • Parse output                                              │
│  • Validate size limits                                      │
│  • Extract file changes                                      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Security Filter                           │
│  • Scan for secrets (AWS keys, tokens, etc.)                │
│  • Apply exclude patterns                                    │
│  • Mask sensitive data                                       │
│  • Log security events (without exposing data)              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Prompt Builder                            │
│  • Format diff for LLM context                              │
│  • Add conventional commit instructions                      │
│  • Apply template based on commit style                     │
│  • Optimize for token efficiency                            │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Provider Interface                          │
│  • Route to selected provider                               │
│  • Handle async API calls                                    │
│  • Manage retries and timeouts                              │
│  • Return raw LLM response                                   │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                      Formatter                               │
│  • Parse LLM output                                          │
│  • Validate conventional commit format                       │
│  • Enforce length limits                                     │
│  • Clean and structure message                              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                 Interactive Handler                          │
│  • Display formatted message                                 │
│  • Present options (commit/regenerate/edit/cancel)          │
│  • Loop until user decision                                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   Commit Executor                            │
│  • Execute: git commit -m "message"                         │
│  • Handle commit failures                                    │
│  • Return success/failure status                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. CLI Entry Point (`cli.py`)

**Responsibility**: Parse command-line arguments and orchestrate the pipeline.

**Key Functions**:
- `main()` - Entry point for the CLI
- `handle_interactive()` - Interactive mode loop
- `handle_dry_run()` - Dry run mode
- `handle_changelog()` - Changelog generation mode

**Dependencies**: Click/Typer for argument parsing

**Example**:
```python
@click.command()
@click.option('--provider', default=None, help='AI provider to use')
@click.option('--interactive', is_flag=True, help='Interactive mode')
@click.option('--dry-run', is_flag=True, help='Generate without committing')
def main(provider, interactive, dry_run):
    # Orchestrate pipeline
    pass
```

---

### 2. Config Loader (`config.py`)

**Responsibility**: Load and validate configuration from file and CLI flags.

**Configuration Hierarchy**:
1. Default values (hardcoded)
2. Global config file (`~/.git-ai/config.yaml`)
3. Project config file (`.git-ai/config.yaml`)
4. CLI flags (highest priority)

**Schema**:
```python
@dataclass
class Config:
    default_provider: str
    model: str
    max_diff_size: int
    temperature: float
    commit_style: str
    exclude_patterns: List[str]
    api_keys: Dict[str, str]
```

**Key Functions**:
- `load_config()` - Load and merge configs
- `validate_config()` - Ensure required fields
- `get_provider_config()` - Extract provider-specific settings

---

### 3. Diff Engine (`diff_engine.py`)

**Responsibility**: Extract and parse Git staged changes.

**Key Functions**:
- `get_staged_diff()` - Execute `git diff --cached`
- `parse_diff()` - Parse diff output into structured format
- `validate_diff_size()` - Check against max_diff_size
- `chunk_diff()` - Split large diffs for token limits

**Output Format**:
```python
@dataclass
class DiffResult:
    files_changed: List[str]
    additions: int
    deletions: int
    raw_diff: str
    is_binary: bool
```

**Edge Cases**:
- No staged changes → return empty result
- Binary files → flag and skip
- Submodule changes → handle gracefully

---

### 4. Security Filter (`security.py`)

**Responsibility**: Detect and mask sensitive information before sending to LLM.

**Detection Patterns**:
```python
PATTERNS = {
    'aws_key': r'AKIA[0-9A-Z]{16}',
    'jwt': r'eyJ[A-Za-z0-9-_=]+\.[A-Za-z0-9-_=]+\.?[A-Za-z0-9-_.+/=]*',
    'private_key': r'-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----',
    'base64_long': r'[A-Za-z0-9+/]{64,}={0,2}',
    'generic_secret': r'(secret|password|token|api[_-]?key)\s*[:=]\s*["\']?[\w\-]{16,}',
}
```

**Key Functions**:
- `scan_for_secrets()` - Apply regex patterns
- `mask_sensitive_data()` - Replace with `[REDACTED]`
- `apply_exclude_patterns()` - Filter files by config
- `log_security_event()` - Record detection (without exposing data)

**Masking Strategy**:
- Replace entire match with `[REDACTED]`
- Preserve diff structure (line counts)
- Never log original values

---

### 5. Prompt Builder (`prompt.py`)

**Responsibility**: Construct optimized prompts for LLM providers.

**Template Structure**:
```
You are an expert at writing conventional commit messages.

Given the following git diff, generate a commit message following this format:

type(scope): short summary (max 72 chars)

Optional body explaining what and why.

Optional footer with breaking changes or issue references.

Supported types: feat, fix, docs, style, refactor, test, chore, perf, ci

Git Diff:
```
{filtered_diff}
```

Generate a conventional commit message:
```

**Key Functions**:
- `build_prompt()` - Construct full prompt
- `optimize_diff_context()` - Truncate or summarize if needed
- `add_style_instructions()` - Inject commit style rules

**Token Optimization**:
- Remove unnecessary whitespace
- Truncate file paths if too long
- Summarize large file changes

---

### 6. Provider Interface (`providers/`)

**Responsibility**: Abstract LLM provider implementations.

**Base Interface**:
```python
class BaseProvider(ABC):
    @abstractmethod
    async def generate(self, prompt: str, config: Config) -> str:
        """Generate commit message from prompt."""
        pass
    
    @abstractmethod
    def validate_config(self, config: Config) -> bool:
        """Validate provider-specific configuration."""
        pass
```

**Provider Implementations**:

#### OpenAI (`providers/openai.py`)
- Uses `openai` Python SDK
- Supports GPT-4, GPT-3.5-turbo
- Async API calls

#### Bedrock (`providers/bedrock.py`)
- Uses `boto3` with bedrock-runtime
- Supports Amazon Nova models
- AWS credential chain

#### Anthropic (`providers/anthropic.py`)
- Uses `anthropic` Python SDK
- Direct API integration
- Streaming support (future)

#### Ollama (`providers/ollama.py`)
- Local model support
- HTTP API calls to localhost:11434
- No API key required

**Provider Registry**:
```python
PROVIDERS = {
    'openai': OpenAIProvider,
    'bedrock': BedrockProvider,
    'anthropic': AnthropicProvider,
    'ollama': OllamaProvider,
}
```

---

### 7. Formatter (`formatter.py`)

**Responsibility**: Parse and validate LLM output into conventional commit format.

**Key Functions**:
- `parse_commit_message()` - Extract type, scope, summary, body
- `validate_format()` - Check conventional commit rules
- `enforce_length_limits()` - Truncate if needed
- `clean_output()` - Remove markdown artifacts

**Validation Rules**:
- Type must be in allowed list
- Summary ≤ 72 characters
- Scope is optional but must be alphanumeric
- Body and footer are optional

**Example Output**:
```python
@dataclass
class CommitMessage:
    type: str
    scope: Optional[str]
    summary: str
    body: Optional[str]
    footer: Optional[str]
    
    def format(self) -> str:
        """Format as git commit message."""
        pass
```

---

### 8. Commit Executor (`commit.py`)

**Responsibility**: Execute git commit with generated message.

**Key Functions**:
- `execute_commit()` - Run `git commit -m`
- `handle_commit_failure()` - Parse git errors
- `validate_pre_commit_hooks()` - Check for hook failures

**Error Handling**:
- Pre-commit hook failures → display output
- Merge conflicts → clear error message
- Empty commit → suggest `--allow-empty`

---

## Data Flow

### Standard Flow (Non-Interactive)

```
User runs: git ai
    ↓
Load config
    ↓
Get staged diff → 500 lines changed
    ↓
Security scan → No secrets found
    ↓
Build prompt → 2000 tokens
    ↓
Call OpenAI → 3.2s response time
    ↓
Parse response → Valid conventional commit
    ↓
Display message
    ↓
Prompt user: [y/n]
    ↓
Execute: git commit -m "feat(api): add user authentication"
```

### Interactive Flow

```
User runs: git ai --interactive
    ↓
[Same pipeline until display]
    ↓
Display options:
  1. Commit
  2. Regenerate
  3. Shorten
  4. Expand
  5. Cancel
    ↓
User selects: 2 (Regenerate)
    ↓
Call provider again with modified prompt
    ↓
Display new message
    ↓
Loop until commit or cancel
```

---

## Security Architecture

### Defense in Depth

1. **Input Validation**
   - Validate diff size before processing
   - Check for binary files
   - Verify Git repository context

2. **Secret Detection**
   - Regex-based pattern matching
   - File exclusion patterns
   - Configurable sensitivity levels

3. **Data Handling**
   - Never persist diffs to disk
   - No logging of diff content
   - Memory-only processing

4. **API Security**
   - API keys from environment or config
   - Never log API keys
   - Support credential providers (AWS, etc.)

---

## Performance Considerations

### Target Metrics

- Small diff (<5k lines): <3 seconds end-to-end
- Large diff (5k-20k lines): <5 seconds
- Provider API call: <2 seconds (async)

### Optimization Strategies

1. **Async Provider Calls**
   - Use `asyncio` for non-blocking API requests
   - Parallel processing where possible

2. **Diff Chunking**
   - Split large diffs into manageable pieces
   - Summarize per-file changes
   - Combine summaries for final prompt

3. **Caching**
   - Cache config file parsing
   - Reuse provider clients
   - Cache regex compilation

4. **Lightweight Models**
   - Default to fast models (gpt-4o-mini)
   - Allow user override for quality

---

## Error Handling Strategy

### Error Categories

1. **User Errors**
   - No staged changes
   - Invalid configuration
   - Missing API keys
   → Clear, actionable error messages

2. **Provider Errors**
   - API timeout
   - Rate limiting
   - Invalid response
   → Suggest retry or provider switch

3. **System Errors**
   - Git command failures
   - File system issues
   - Network problems
   → Log details, show user-friendly message

### Error Response Format

```python
@dataclass
class ErrorResult:
    category: str  # user, provider, system
    message: str   # User-facing message
    suggestion: str  # What to do next
    details: Optional[str]  # Technical details (optional)
```

---

## Testing Strategy

### Unit Tests

- Each component tested in isolation
- Mock external dependencies (Git, API calls)
- Test edge cases and error paths

### Integration Tests

- End-to-end pipeline tests
- Real Git repository fixtures
- Mocked provider responses

### Security Tests

- Secret detection accuracy
- False positive rate
- Masking effectiveness

---

## Extension Points

### Adding a New Provider

1. Create `providers/newprovider.py`
2. Implement `BaseProvider` interface
3. Add to `PROVIDERS` registry
4. Update config schema
5. Add tests

### Adding a New Commit Style

1. Create template in `prompt.py`
2. Add validation rules in `formatter.py`
3. Update config schema
4. Document in user guide

---

## Future Architecture Considerations

### v1.1+

- **Streaming responses**: Display commit message as it's generated
- **Diff chunking**: Intelligent splitting for large changes
- **Local caching**: Cache recent commits for context

### v2.0+

- **Git hooks**: Pre-commit integration
- **CI mode**: Validate commit messages in pipelines
- **Multi-repo**: Handle monorepo scenarios
- **Plugin system**: User-defined providers and formatters

---

## Dependencies

### Core Dependencies

- `click` or `typer` - CLI framework
- `pyyaml` - Config file parsing
- `aiohttp` or `httpx` - Async HTTP client
- `openai` - OpenAI provider
- `boto3` - AWS Bedrock provider
- `anthropic` - Anthropic provider

### Development Dependencies

- `pytest` - Testing framework
- `pytest-asyncio` - Async test support
- `black` - Code formatting
- `mypy` - Type checking
- `ruff` - Linting

---

## Deployment Architecture

### Installation Methods

1. **PyPI + pipx** (recommended)
   ```bash
   pipx install git-ai
   ```

2. **pip**
   ```bash
   pip install git-ai
   ```

3. **From source**
   ```bash
   git clone https://github.com/user/git-ai
   cd git-ai
   pip install -e .
   ```

### Configuration Setup

```bash
# First run creates config
git ai --setup

# Or manually
mkdir -p ~/.git-ai
cat > ~/.git-ai/config.yaml << EOF
default_provider: openai
model: gpt-4o-mini
EOF
```

---

## Monitoring and Observability

### Metrics to Track

- Average generation time
- Provider success/failure rates
- Secret detection hits
- User acceptance rate (commit vs cancel)

### Logging Strategy

- Use Python `logging` module
- Log levels: DEBUG, INFO, WARNING, ERROR
- Never log sensitive data
- Optional verbose mode for debugging

---

## Conclusion

This architecture prioritizes modularity, security, and performance while maintaining simplicity for terminal-first workflows. Each component can be developed, tested, and extended independently, supporting the long-term evolution of the tool.
