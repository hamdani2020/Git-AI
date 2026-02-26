# User Guide

# git-ai User Guide

Version: 1.0
Last Updated: 2026-02-26

---

## Introduction

`git-ai` is a terminal-first AI-powered CLI tool that generates high-quality conventional commit messages from your staged Git changes. It's designed for developers who prefer terminal workflows and want AI assistance without relying on IDE integrations.

---

## Installation

### Using pipx (Recommended)

```bash
pipx install git-ai
```

### Using pip

```bash
pip install git-ai
```

### From Source

```bash
git clone https://github.com/yourusername/git-ai.git
cd git-ai
pip install -e .
```

### Verify Installation

```bash
git-ai --version
```

---

## Quick Start

### 1. Configure Your Provider

Create a config file at `~/.git-ai/config.yaml`:

```yaml
default_provider: openai
model: gpt-4o-mini
```

Set your API key:

```bash
export OPENAI_API_KEY="your-api-key-here"
```

### 2. Stage Your Changes

```bash
git add .
```

### 3. Generate Commit Message

```bash
git-ai
```

### 4. Review and Commit

The tool will display a generated commit message and ask for confirmation:

```
Generated commit message:
feat(auth): add user authentication with JWT tokens

Implements JWT-based authentication system with login and logout endpoints.
Includes middleware for protected routes.

[y/n]:
```

Type `y` to commit or `n` to cancel.

---

## Configuration

### Config File Location

- Global: `~/.git-ai/config.yaml`
- Project: `.git-ai/config.yaml` (overrides global)

### Full Configuration Example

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

# Security - files to exclude
exclude_patterns:
  - "*.env"
  - "*.pem"
  - "secrets/"
  - ".aws/"
  - "*.key"

# Provider-specific settings
providers:
  openai:
    model: gpt-4o-mini
    temperature: 0.2
    max_tokens: 500
    
  anthropic:
    model: claude-3-sonnet-20240229
    max_tokens: 500
    
  bedrock:
    model: amazon.nova-pro-v1:0
    region: us-east-1
    
  ollama:
    model: llama2
    base_url: http://localhost:11434
```

### Environment Variables

```bash
# OpenAI
export OPENAI_API_KEY="sk-..."

# Anthropic
export ANTHROPIC_API_KEY="sk-ant-..."

# AWS Bedrock (uses AWS credentials)
export AWS_PROFILE="default"
export AWS_REGION="us-east-1"

# Logging
export GIT_AI_LOG_LEVEL="DEBUG"
```

---

## Usage Examples

### Basic Usage

```bash
# Generate and commit
git-ai

# Use specific provider
git-ai --provider anthropic

# Use specific model
git-ai --provider openai --model gpt-4
```

### Interactive Mode

Interactive mode gives you more control over the generated message:

```bash
git-ai --interactive
```

Options:
1. Commit - Accept and commit the message
2. Regenerate - Generate a new message
3. Shorten - Request a shorter version
4. Expand - Request more detail
5. Cancel - Exit without committing

### Dry Run Mode

Generate a message without committing:

```bash
git-ai --dry-run
```

This is useful for:
- Testing your configuration
- Previewing messages
- Using the output in scripts

### Changelog Mode

Generate a more detailed changelog format:

```bash
git-ai --changelog
```

Output includes:
- Conventional commit message
- Detailed description for PR
- Release notes summary

### Verbose Mode

Enable detailed logging:

```bash
git-ai --verbose
```

---

## Providers

### OpenAI

**Setup**:
```bash
export OPENAI_API_KEY="sk-..."
```

**Config**:
```yaml
default_provider: openai
providers:
  openai:
    model: gpt-4o-mini  # or gpt-4, gpt-3.5-turbo
    temperature: 0.2
    max_tokens: 500
```

**Usage**:
```bash
git-ai --provider openai
```

**Recommended Models**:
- `gpt-4o-mini` - Fast and cost-effective (default)
- `gpt-4` - Higher quality, slower
- `gpt-3.5-turbo` - Fastest, lower cost

---

### Anthropic

**Setup**:
```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

**Config**:
```yaml
default_provider: anthropic
providers:
  anthropic:
    model: claude-3-sonnet-20240229
    max_tokens: 500
```

**Usage**:
```bash
git-ai --provider anthropic
```

**Recommended Models**:
- `claude-3-sonnet-20240229` - Balanced performance
- `claude-3-opus-20240229` - Highest quality
- `claude-3-haiku-20240307` - Fastest

---

### AWS Bedrock

**Setup**:
```bash
# Configure AWS credentials
aws configure

# Or use environment variables
export AWS_PROFILE="default"
export AWS_REGION="us-east-1"
```

**Config**:
```yaml
default_provider: bedrock
providers:
  bedrock:
    model: amazon.nova-pro-v1:0
    region: us-east-1
```

**Usage**:
```bash
git-ai --provider bedrock
```

**Available Models**:
- `amazon.nova-pro-v1:0` - Balanced performance and cost (recommended)
- `amazon.nova-lite-v1:0` - Fast and cost-effective
- `amazon.nova-micro-v1:0` - Fastest, lowest cost

---

### Ollama (Local)

**Setup**:
```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull a model
ollama pull llama2

# Start Ollama server
ollama serve
```

**Config**:
```yaml
default_provider: ollama
providers:
  ollama:
    model: llama2
    base_url: http://localhost:11434
```

**Usage**:
```bash
git-ai --provider ollama
```

**Recommended Models**:
- `llama2` - General purpose
- `codellama` - Code-focused
- `mistral` - Fast and capable

---

## Conventional Commits

### Format

```
type(scope): short summary

Optional body explaining what and why.

Optional footer with breaking changes or issue references.
```

### Supported Types

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(auth): add OAuth login` |
| `fix` | Bug fix | `fix(api): handle null response` |
| `docs` | Documentation | `docs(readme): update install steps` |
| `style` | Code style changes | `style(css): format button styles` |
| `refactor` | Code refactoring | `refactor(db): simplify query logic` |
| `test` | Add/update tests | `test(auth): add login tests` |
| `chore` | Maintenance tasks | `chore(deps): update dependencies` |
| `perf` | Performance improvements | `perf(api): cache user queries` |
| `ci` | CI/CD changes | `ci(github): add test workflow` |

### Examples

**Simple feature**:
```
feat(api): add user registration endpoint
```

**Bug fix with details**:
```
fix(auth): prevent token expiration race condition

The token refresh logic had a race condition where multiple
simultaneous requests could cause authentication failures.
Added mutex lock to ensure atomic token refresh.

Fixes #123
```

**Breaking change**:
```
feat(api): redesign authentication flow

BREAKING CHANGE: The /auth/login endpoint now returns a different
response format. Update your client code accordingly.
```

---

## Security

### Secret Detection

`git-ai` automatically detects and masks sensitive information before sending to LLM providers.

**Detected Patterns**:
- AWS access keys (AKIA...)
- JWT tokens (eyJ...)
- Private keys (-----BEGIN PRIVATE KEY-----)
- Long base64 strings
- Generic secrets (password=..., api_key=...)

**Example**:
```diff
- AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
+ AWS_ACCESS_KEY_ID=[REDACTED]
```

### File Exclusion

Configure patterns to exclude sensitive files:

```yaml
exclude_patterns:
  - "*.env"
  - "*.pem"
  - "secrets/"
  - ".aws/"
  - "*.key"
  - "credentials.json"
```

### Best Practices

1. Never commit secrets to Git
2. Use environment variables for sensitive data
3. Review generated messages before committing
4. Keep exclude_patterns up to date
5. Use dry-run mode to test security filtering

---

## Git Integration

### Git Alias

Add a convenient alias to your Git config:

```bash
git config --global alias.ai '!git-ai'
```

Now you can use:
```bash
git ai
```

### Git Hooks

Integrate with pre-commit hooks:

```bash
# .git/hooks/prepare-commit-msg
#!/bin/bash
if [ -z "$2" ]; then
  git-ai --dry-run > .git/COMMIT_EDITMSG
fi
```

### Workflow Integration

**Standard workflow**:
```bash
# Make changes
vim src/main.py

# Stage changes
git add src/main.py

# Generate and commit
git-ai
```

**Review workflow**:
```bash
# Stage changes
git add .

# Preview message
git-ai --dry-run

# If satisfied, commit
git-ai
```

---

## Troubleshooting

### No Staged Changes

**Error**: `No staged changes found`

**Solution**:
```bash
# Check status
git status

# Stage your changes
git add .

# Try again
git-ai
```

### Provider API Error

**Error**: `Provider error: Authentication failed`

**Solution**:
```bash
# Check API key
echo $OPENAI_API_KEY

# Set API key
export OPENAI_API_KEY="your-key"

# Verify config
cat ~/.git-ai/config.yaml
```

### Diff Too Large

**Error**: `Diff exceeds maximum size`

**Solution**:
```yaml
# Increase limit in config
max_diff_size: 50000
```

Or commit in smaller chunks:
```bash
# Stage specific files
git add src/file1.py
git-ai

git add src/file2.py
git-ai
```

### Invalid Commit Format

**Error**: `Generated message does not follow conventional format`

**Solution**:
```bash
# Regenerate in interactive mode
git-ai --interactive

# Select "Regenerate" option
```

### Timeout Error

**Error**: `Request timeout`

**Solution**:
```bash
# Check network connection
ping api.openai.com

# Try different provider
git-ai --provider anthropic

# Use local provider
git-ai --provider ollama
```

---

## Advanced Usage

### Custom Prompts

Modify prompt templates in config:

```yaml
prompt_template: |
  Generate a conventional commit message for these changes.
  Focus on the business impact and user-facing changes.
  
  Diff:
  {diff}
```

### Multiple Providers

Switch between providers based on context:

```bash
# Fast commits with OpenAI
git-ai --provider openai --model gpt-4o-mini

# High-quality commits with Claude
git-ai --provider anthropic --model claude-3-opus-20240229

# Offline commits with Ollama
git-ai --provider ollama
```

### Scripting

Use in scripts with dry-run mode:

```bash
#!/bin/bash
# auto-commit.sh

# Stage all changes
git add .

# Generate message
MESSAGE=$(git-ai --dry-run)

# Review and commit
echo "Generated message:"
echo "$MESSAGE"
read -p "Commit? [y/n] " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
  git commit -m "$MESSAGE"
fi
```

### CI/CD Integration

Validate commit messages in CI:

```yaml
# .github/workflows/validate-commits.yml
name: Validate Commits
on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install git-ai
        run: pipx install git-ai
      - name: Validate commits
        run: |
          for commit in $(git rev-list origin/main..HEAD); do
            git show --format=%B -s $commit | git-ai --validate
          done
```

---

## Performance Tips

### Optimize for Speed

```yaml
# Use faster models
providers:
  openai:
    model: gpt-4o-mini  # Faster than gpt-4
    
# Reduce max tokens
max_tokens: 300  # Shorter responses

# Increase temperature slightly
temperature: 0.3  # Less "thinking" time
```

### Reduce Costs

```yaml
# Use cost-effective models
default_provider: openai
model: gpt-4o-mini  # Cheapest OpenAI model

# Or use local models
default_provider: ollama
```

### Handle Large Diffs

```yaml
# Enable chunking
chunk_size: 5000

# Increase max size
max_diff_size: 50000
```

---

## Best Practices

### Commit Frequency

- Commit logical units of work
- Keep changes focused and atomic
- Use git-ai for each logical change

### Message Quality

- Review generated messages
- Use interactive mode for important commits
- Add context in the body for complex changes

### Security

- Always review diffs before committing
- Keep exclude_patterns updated
- Use dry-run mode to verify filtering

### Team Adoption

- Share config files in repository
- Document provider preferences
- Create team-specific prompt templates

---

## FAQ

**Q: Does git-ai send my code to external servers?**

A: Yes, when using cloud providers (OpenAI, Anthropic, Bedrock), the diff is sent to their APIs. Use Ollama for fully local processing.

**Q: Can I use git-ai without an API key?**

A: Yes, use Ollama with local models. No API key required.

**Q: How much does it cost?**

A: Costs vary by provider. OpenAI gpt-4o-mini is ~$0.0001 per commit. Ollama is free.

**Q: Can I customize the commit format?**

A: Currently supports conventional commits. Custom formats coming in v2.0.

**Q: Does it work with pre-commit hooks?**

A: Yes, see Git Hooks section for integration examples.

**Q: Can I use it in CI/CD?**

A: Yes, use --dry-run mode for non-interactive environments.

**Q: What if the generated message is wrong?**

A: Use interactive mode to regenerate or manually edit the commit message.

**Q: Does it support languages other than English?**

A: Yes, but commit messages are generated in English by default. Custom prompts can request other languages.

---

## Getting Help

### Documentation

- [Architecture](architecture.md) - Technical details
- [API Reference](api-reference.md) - API documentation
- [Development Guide](development.md) - Contributing

### Support

- GitHub Issues: Report bugs and request features
- Discussions: Ask questions and share ideas
- Email: support@git-ai.dev

### Community

- Discord: Join our community
- Twitter: @gitai
- Blog: blog.git-ai.dev

---

## What's Next?

### Learn More

- Read the [Architecture](architecture.md) to understand how it works
- Check the [API Reference](api-reference.md) for advanced usage
- Explore the [Development Guide](development.md) to contribute

### Try Advanced Features

- Set up interactive mode for better control
- Configure multiple providers for different scenarios
- Integrate with your team's workflow

### Share Feedback

- Star the project on GitHub
- Share your experience on social media
- Contribute improvements and ideas

---

Happy committing!
