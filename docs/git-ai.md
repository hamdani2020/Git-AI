# Product Requirements Document (PRD)

# git-ai

Version: 1.0
Status: Draft – Kiro Ready
Owner: Product Engineering

---

# 1. Executive Summary

`git-ai` is a terminal-first AI-powered CLI tool that generates high-quality conventional commit messages from staged Git changes. It is designed for developers who prefer terminal workflows and want AI assistance without relying on IDE integrations.

The system must be modular, provider-agnostic, secure by default, and optimized for speed.

---

# 2. Product Vision

To become the default AI commit tool for terminal-native developers by delivering fast, structured, provider-flexible commit generation with strong security controls.

---

# 3. Problem Definition

## 3.1 Current Pain Points

1. AI commit generation is primarily embedded inside IDEs.
2. Terminal-first developers lack clean alternatives.
3. Existing CLI tools are:

   * Provider-locked
   * Poor at handling large diffs
   * Weak on security filtering
   * Not structured around Conventional Commits

## 3.2 Opportunity

Build a modular CLI tool that:

* Works across providers
* Handles large diffs intelligently
* Enforces structured commit standards
* Integrates seamlessly with Git aliases

---

# 4. Goals and Objectives

## 4.1 Primary Goals (v1)

* Generate conventional commit messages from staged changes
* Support multiple AI providers
* Provide interactive approval workflow
* Securely filter sensitive data before sending to LLM
* Complete generation within 3–5 seconds

## 4.2 Success Metrics

* Commit generation time < 5 seconds
* 90%+ usable commit messages without manual edits
* Zero leaked secrets during diff processing
* Provider swap without architectural changes

---

# 5. User Personas

## Persona 1: DevOps Engineer

* Works mostly in terminal
* Values speed and automation
* Uses conventional commits
* Wants provider flexibility

## Persona 2: Backend Engineer

* Works across microservices
* Makes frequent commits
* Wants structured commit messages automatically

---

# 6. Functional Requirements

## 6.1 Core Command

Command:

```
git ai
```

### Required Behavior

1. Detect staged changes via `git diff --cached`
2. Validate diff size
3. Filter sensitive content
4. Build structured LLM prompt
5. Call selected provider
6. Format output as conventional commit
7. Display suggestion
8. Ask for confirmation
9. Execute `git commit -m` if approved

---

## 6.2 Conventional Commit Format

Output must follow:

```
type(scope): short summary

Optional body

Optional footer
```

Supported types:

* feat
* fix
* docs
* style
* refactor
* test
* chore
* perf
* ci

Title length must be ≤ 72 characters.

---

## 6.3 Interactive Mode

Command:

```
git ai --interactive
```

### Required Options

* Commit
* Regenerate
* Shorten
* Expand
* Cancel

System must loop until user selects Commit or Cancel.

---

## 6.4 Provider Selection

Command flag:

```
--provider <name>
```

Supported providers (v1 target):

* openai
* bedrock (Amazon Nova models)
* anthropic
* ollama

Provider must be configurable via:

* CLI flag
* Config file

---

## 6.5 Dry Run Mode

Command:

```
git ai --dry-run
```

Behavior:

* Generate commit message
* Do not execute git commit

---

## 6.6 Changelog Mode

Command:

```
git ai --changelog
```

Output must include:

* Conventional commit message
* PR description
* Release summary

---

# 7. Non-Functional Requirements

## 7.1 Performance

* Small diff (<5k lines): <3 seconds
* Large diff: <5 seconds
* Async provider calls required

## 7.2 Security

System must:

* Never log diffs
* Never persist diffs to disk
* Mask secrets before LLM call
* Exclude configurable file patterns

Mandatory secret detection patterns:

* AWS keys
* JWT tokens
* Private key headers
* Long base64 strings

---

## 7.3 Reliability

* Graceful handling of no staged changes
* Clear error messaging for provider failures
* Retry suggestion on API failure

---

## 7.4 Extensibility

All providers must implement:

```
class BaseProvider:
    def generate(self, prompt: str) -> str:
        pass
```

Provider registry must allow plug-and-play extension.

---

# 8. Technical Architecture

## 8.1 Pipeline Flow

```
CLI
  ↓
Config Loader
  ↓
Diff Engine
  ↓
Security Filter
  ↓
Prompt Builder
  ↓
Provider Interface
  ↓
Formatter
  ↓
Commit Executor
```

---

## 8.2 Folder Structure

```
git-ai/
 ├── cli.py
 ├── config.py
 ├── diff_engine.py
 ├── security.py
 ├── prompt.py
 ├── formatter.py
 ├── commit.py
 ├── providers/
 │    ├── base.py
 │    ├── openai.py
 │    ├── bedrock.py
 │    ├── anthropic.py
 │    └── ollama.py
 └── utils/
```

---

# 9. Configuration Requirements

Global config location:

```
~/.git-ai/config.yaml
```

Required fields:

```yaml
default_provider: openai
model: gpt-4o-mini
max_diff_size: 20000
temperature: 0.2
commit_style: conventional
exclude_patterns:
  - ".env"
  - "*.pem"
  - "secrets/"
```

---

# 10. Edge Cases

* No staged changes → exit with friendly message
* Binary files only → skip and notify
* Diff exceeds token limit → chunk + summarize
* Provider timeout → retry suggestion

---

# 11. Roadmap

## v1.0 (MVP)

* OpenAI provider
* AWS Bedrock provider (Amazon Nova models)
* Conventional commit output
* Interactive mode
* Config file

## v1.1

* Anthropic direct API support
* Improved diff chunking

## v1.2

* Ollama local support
* Streaming output

## v2.0

* Git hook integration
* CI enforcement mode
* Organization policy templates
* PR auto-generation

---

# 12. Risks and Mitigations

| Risk                          | Mitigation                              |
| ----------------------------- | --------------------------------------- |
| Large diffs break token limit | Implement chunking + summarization      |
| Secret leakage                | Strong regex filtering + file exclusion |
| Slow response time            | Async calls + lightweight models        |
| Provider lock-in              | Abstract provider interface             |

---

# 13. Acceptance Criteria

MVP is complete when:

* `git ai` generates conventional commit from staged changes
* Provider can be swapped via flag
* Interactive mode works reliably
* Sensitive data is masked
* Config file loads correctly
* Installation via pipx works

---

# 14. Positioning Statement

"AI-powered conventional commits for developers who live in the terminal."
