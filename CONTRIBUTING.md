# Contributing to Recommendation API Template

Thank you for your interest in contributing!

## Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). Report unacceptable behavior to security@rasimaghayev.com.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/recommendation-api.git`
3. Add upstream remote: `git remote add upstream https://github.com/RasimAghayev/recommendation-api.git`
4. Verify setup: `make help`

## Development Workflow

### Branch Naming

- Stack addition: `stack/<language>-recs`
- Feature: `feature/description`
- Bug fix: `fix/description`
- Documentation: `docs/description`
- Experiment: `experiment/description`

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):
```
<type>(<scope>): <description>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `template`, `experiment`

## Adding a New Stack

Create `templates/<language>-recs/` with: source, tests, migrations, config, kubernetes, helm, docs.

Required features: Collaborative filtering, content-based, hybrid, deep learning, bandits, real-time inference, A/B testing.

Security: No hardcoded secrets, secure defaults, rate limiting, audit logging, model artifact signing.

## Coding Standards

Follow each language's official style guide.

| Language | Style Guide | Linter | Formatter |
|----------|-------------|--------|-----------|
| Go | Effective Go | golangci-lint | gofmt |
| Java | Google Java Style | Checkstyle, SpotBugs | google-java-format |
| Python | PEP 8 | ruff, mypy | black, isort |
| Node.js | StandardJS | ESLint | Prettier |
| Rust | Rust API Guidelines | Clippy | rustfmt |

## Testing

- Unit: ≥ 80%
- Integration: ≥ 60%
- Offline Evaluation: Precision@K, Recall@K, NDCG@K, MAP, AUC
- Online Evaluation: A/B test framework
- Overall: ≥ 70%

Run: `make test-all`

## Pull Request Process

Before submitting:
- [ ] All tests pass (`make test-all`)
- [ ] Linting passes (`make lint-all`)
- [ ] Security scan passes (`make security-scan`)
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
- [ ] Conventional commit messages

## Issue Reporting

Use Bug Report, Feature Request, or Documentation Issue templates.

## Security Issues

**Do not create public issues for security vulnerabilities.**

Report to: **security@rasimaghayev.com**

See [SECURITY.md](SECURITY.md) for our full security policy.