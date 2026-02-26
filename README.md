# git-ai

> AI-powered conventional commits for developers who live in the terminal.

[![PyPI version](https://badge.fury.io/py/git-ai.svg)](https://badge.fury.io/py/git-ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)

`git-ai` is a terminal-first CLI tool that generates high-quality conventional commit messages from your staged Git changes using AI. No IDE required, just your terminal and your favorite AI provider.

## Features

- **Fast** - Generate commits in under 5 seconds
- **Conventional Commits** - Follows the conventional commit standard
- **Provider Agnostic** - Works with OpenAI, Anthropic, AWS Bedrock, and Ollama
- **Secure by Default** - Automatically detects and masks secrets
- **Interactive Mode** - Refine messages with regenerate, shorten, and expand options
- **Terminal Native** - Built for developers who live in the command line

## Quick Start

### Installation

```bash
pipx install git-ai
```

### Setup

```bash
# Set your API key
export OPENAI_API_KEY="sk-..."

# Or create a config file
mkdir -p ~/.git-ai
cat > ~/.git-ai/config.yaml << EOF
default_provider: openai
model: gpt-4o-mini
EOF
```

### Usage

```bash
# Stage your changes
git add .

# Generate and commit
git-ai
```

That's it!

## Example

```bash
$ git add src/auth.py tests/test_auth.py

$ git-ai

Generated commit message:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
feat(auth): add JWT-based authentication system

Implements user authentication with JWT tokens including:
- Login and logout endpoints
- Token refresh mechanism
- Middleware for protected routes
- Password hashing with bcrypt

Includes comprehensive test coverage for all auth flows.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Commit this message? [y/n]: y

Committed successfully!
```

## Why git-ai?

### The Problem

- Most AI commit tools are locked into specific IDEs
- Terminal-first developers lack clean alternatives
- Existing CLI tools are provider-locked or poorly structured
- Manual commit messages are time-consuming and inconsistent

### The Solution

`git-ai` brings AI-powered commit generation to your terminal with:

- **Provider flexibility** - Switch between OpenAI, Anthropic, Bedrock, or local Ollama
- **Conventional commits** - Structured, consistent commit messages every time
- **Security first** - Automatic secret detection and masking
- **Speed optimized** - Async API calls and smart diff processing
- **Terminal workflow** - Integrates seamlessly with your existing Git workflow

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

## Configuration

### Quick Config

Create `~/.git-ai/config.yaml`:

```yaml
default_provider: openai
model: gpt-4o-mini
temperature: 0.2
```

### Full Config

```yaml
# Provider settings
default_provider: openai
model: gpt-4o-mini
temperature: 0.2

# Diff processing
max_diff_size: 20000

# Security - exclude sensitive files
exclude_patterns:
  - "*.env"
  - "*.pem"
  - "secrets/"

# Provider-specific settings
providers:
  openai:
    model: gpt-4o-mini
    temperature: 0.2
    
  anthropic:
    model: claude-3-sonnet-20240229
    
  bedrock:
    model: amazon.nova-pro-v1:0
    region: us-east-1
    
  ollama:
    model: llama2
    base_url: http://localhost:11434
```

## Usage

### Basic Commands

```bash
# Generate and commit
git-ai

# Interactive mode (regenerate, shorten, expand)
git-ai --interactive

# Preview without committing
git-ai --dry-run

# Use specific provider
git-ai --provider anthropic

# Generate changelog format
git-ai --changelog

# Verbose output
git-ai --verbose
```

### Interactive Mode

```bash
$ git-ai --interactive

Generated commit message:
feat(api): add user registration endpoint

Options:
  1. Commit
  2. Regenerate
  3. Shorten
  4. Expand
  5. Cancel

Select option [1-5]: 2

Regenerating...

New message:
feat(api): implement user registration with email verification
```

### Git Alias

Add a convenient alias:

```bash
git config --global alias.ai '!git-ai'
```

Now use:

```bash
git ai
```

## Providers

### OpenAI

```bash
export OPENAI_API_KEY="sk-..."
git-ai --provider openai
```

**Models**: `gpt-4o-mini` (default), `gpt-4`, `gpt-3.5-turbo`

### Anthropic

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
git-ai --provider anthropic
```

**Models**: `claude-3-sonnet-20240229`, `claude-3-opus-20240229`, `claude-3-haiku-20240307`

### AWS Bedrock

```bash
aws configure
git-ai --provider bedrock
```

**Models**: `amazon.nova-pro-v1:0` (default), `amazon.nova-lite-v1:0`, `amazon.nova-micro-v1:0`

### Ollama (Local)

```bash
# Install and start Ollama
ollama pull llama2
ollama serve

# Use git-ai
git-ai --provider ollama
```

**Models**: `llama2`, `codellama`, `mistral`

## Security

### Automatic Secret Detection

`git-ai` automatically detects and masks:

- AWS access keys
- JWT tokens
- Private keys
- API keys and passwords
- Long base64 strings

### File Exclusion

Configure patterns to exclude sensitive files:

```yaml
exclude_patterns:
  - "*.env"
  - "*.pem"
  - "secrets/"
  - ".aws/"
```

### Best Practices

- Never commit secrets to Git
- Review generated messages before committing
- Use `--dry-run` to preview security filtering
- Keep `exclude_patterns` updated

## Conventional Commits

### Format

```
type(scope): short summary

Optional body explaining what and why.

Optional footer with breaking changes or issue references.
```

### Types

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation changes |
| `style` | Code style changes (formatting, etc.) |
| `refactor` | Code refactoring |
| `test` | Adding or updating tests |
| `chore` | Maintenance tasks |
| `perf` | Performance improvements |
| `ci` | CI/CD changes |

### Examples

```
feat(auth): add OAuth login support

fix(api): handle null response in user endpoint

docs(readme): update installation instructions

refactor(db): simplify query logic
```

## Documentation

- [User Guide](docs/user-guide.md) - Complete usage guide with examples
- [Architecture](docs/architecture.md) - Technical architecture and design
- [API Reference](docs/api-reference.md) - Detailed API documentation
- [Development Guide](docs/development.md) - Contributing and development setup
- [PRD](docs/git-ai.md) - Product requirements and roadmap

## Roadmap

### v1.0 (Current)

- OpenAI provider
- AWS Bedrock provider (Amazon Nova models)
- Conventional commit format
- Interactive mode
- Security filtering
- Configuration file

### v1.1

- [ ] Anthropic direct API provider
- [ ] Improved diff chunking for large changes
- [ ] Streaming output

### v1.2

- [ ] Ollama local support
- [ ] Custom commit templates
- [ ] Multi-language support

### v2.0

- [ ] Git hook integration
- [ ] CI/CD enforcement mode
- [ ] Organization policy templates
- [ ] PR description generation

## Performance

- Small diffs (<5k lines): **<3 seconds**
- Large diffs (5k-20k lines): **<5 seconds**
- Provider API call: **<2 seconds** (async)

## Troubleshooting

### No staged changes

```bash
git status
git add .
git-ai
```

### Provider authentication error

```bash
# Check API key
echo $OPENAI_API_KEY

# Set API key
export OPENAI_API_KEY="your-key"
```

### Diff too large

```yaml
# Increase limit in config
max_diff_size: 50000
```

Or commit in smaller chunks:

```bash
git add src/file1.py
git-ai

git add src/file2.py
git-ai
```

See [User Guide](docs/user-guide.md#troubleshooting) for more solutions.

## Contributing

We welcome contributions! See [Development Guide](docs/development.md) for setup and guidelines.

### Quick Start

```bash
# Clone and setup
git clone https://github.com/yourusername/git-ai.git
cd git-ai
python -m venv venv
source venv/bin/activate
pip install -e ".[dev]"

# Run tests
pytest

# Format code
black src/ tests/
ruff check src/ tests/
```

## FAQ

**Q: Does git-ai send my code to external servers?**

A: When using cloud providers (OpenAI, Anthropic, Bedrock), the diff is sent to their APIs. Use Ollama for fully local processing.

**Q: How much does it cost?**

A: OpenAI gpt-4o-mini costs ~$0.0001 per commit. Ollama is free (local).

**Q: Can I use it without an API key?**

A: Yes, use Ollama with local models. No API key required.

**Q: Does it work with pre-commit hooks?**

A: Yes, see [Git Integration](docs/user-guide.md#git-integration) for examples.

**Q: Can I customize the commit format?**

A: Currently supports conventional commits. Custom formats coming in v2.0.

## License

MIT License - see [LICENSE](LICENSE) for details.

## Support

- [Documentation](docs/)
- [Issue Tracker](https://github.com/yourusername/git-ai/issues)
- [Discussions](https://github.com/yourusername/git-ai/discussions)
- Email: support@git-ai.dev

## Acknowledgments

Built with:
- [Click](https://click.palletsprojects.com/) - CLI framework
- [OpenAI](https://openai.com/) - AI provider
- [Anthropic](https://anthropic.com/) - AI provider
- [Conventional Commits](https://www.conventionalcommits.org/) - Commit standard

---

Made with ❤️ by developers, for developers.

**Star the project** ⭐ if you find it useful!
