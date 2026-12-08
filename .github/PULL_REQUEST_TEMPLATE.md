## Description

Brief description of changes and motivation.

Fixes #(issue number)

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update
- [ ] Refactoring
- [ ] Performance improvement
- [ ] Security enhancement
- [ ] Test coverage improvement
- [ ] Dependency update
- [ ] New stack addition
- [ ] New algorithm
- [ ] Template improvement

## Affected Stack(s)

- [ ] Core template
- [ ] Go (Chi)
- [ ] Java (Spring Boot 3)
- [ ] Python (FastAPI)
- [ ] Node.js (Fastify)
- [ ] Rust (Axum)
- [ ] Kubernetes/Helm
- [ ] Docker
- [ ] CI/CD
- [ ] Documentation

## Affected Algorithm(s)

- [ ] Collaborative Filtering
- [ ] Content-Based
- [ ] Hybrid
- [ ] Deep Learning
- [ ] Bandits
- [ ] Multiple/All

## Security Impact Assessment

- [ ] No security impact
- [ ] Improves security posture
- [ ] Changes recommendation logic
- [ ] Changes model serving
- [ ] Changes feature store
- [ ] Changes A/B testing
- [ ] Changes model artifact handling

If any security impact boxes checked, **security review is required**.

## Testing

- [ ] Template validation passes (`make template-validate`)
- [ ] Generated project builds (`make template-test-build`)
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Offline evaluation tests added/updated
- [ ] Security tests added/updated
- [ ] Manual testing performed

### Test Results

```bash
make test-all
```

## Checklist

### Code Quality
- [ ] Code follows project style guidelines
- [ ] No new linter warnings
- [ ] No commented-out code

### Security
- [ ] No secrets in template
- [ ] Secure defaults provided
- [ ] Rate limiting maintained
- [ ] Model artifact signing

### Documentation
- [ ] Root README updated (if needed)
- [ ] Stack README updated (if needed)
- [ ] CHANGELOG.md updated (Unreleased section)
- [ ] Configuration changes documented

### Template Quality
- [ ] All placeholder variables documented
- [ ] Secure defaults provided
- [ ] `.env.example` files updated
- [ ] Cross-stack consistency maintained

## Additional Notes

Any additional information, concerns, or context for reviewers.

---

### For Reviewers

- [ ] Template validation passes
- [ ] Generated project test build passes
- [ ] Security review completed (if required)
- [ ] All CI checks pass
- [ ] Documentation accurate