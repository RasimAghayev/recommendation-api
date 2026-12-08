# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial template structure with multi-stack recommendation support
- Community health files (CODE_OF_CONDUCT, CONTRIBUTING, SECURITY, SUPPORT)
- Generic CI workflow with validation
- Comprehensive README with recommendation feature overview

### Security
- Added SECURITY.md with vulnerability reporting process

## [1.0.0] - 2024-01-15

### Added
- Go recommendation template (LightFM, Faiss, TensorFlow, CF, Hybrid)
- Java recommendation template (Spring Boot 3, DJL, H2O, DL, Bandits)
- Python recommendation template (FastAPI, TensorFlow, RecBole, LightFM, Surprise)
- Node.js recommendation template (Fastify, TensorFlow.js, NodeFM)
- Rust recommendation template (Axum, Candle, Burn, Faiss) - Beta
- Kubernetes manifests with Kustomize overlays
- Helm charts for all stacks
- Docker multi-stage builds
- GitHub Actions CI/CD pipelines with security scanning
- Dependabot configuration for all stacks
- OpenTelemetry instrumentation
- Prometheus metrics and Grafana dashboards
- OpenAPI 3.0 specifications
- Architecture Decision Records (ADRs)
- Operational runbooks
- Developer guide
- ML guide (algorithms, training, evaluation)
- Dev container configurations
- Makefile with cross-stack commands
- Template validation and testing
- Collaborative filtering (ALS, BPR, WMF, SLIM)
- Content-based filtering (TF-IDF, embeddings)
- Hybrid models (weighted, switching, mixed, cascade)
- Deep learning (NCF, DeepFM, SASRec, BERT4Rec, GRU4Rec)
- Multi-armed bandits (LinUCB, Thompson Sampling, Exp3)
- Real-time inference API (< 50ms p99)
- Batch scoring jobs (Spark/Flink)
- A/B testing framework
- Cold start handling (popularity, content, meta-learning)
- Diversity and serendipity (MMR, DPP)
- Explainability (SHAP, LIME, attention)
- Feature store integration (Feast)
- Vector database integration (Milvus, Pinecone, Weaviate)
- Model registry and versioning

### Security
- Non-root containers, read-only root filesystem, dropped capabilities
- Security scanning in CI
- SBOM generation
- OPA policy examples
- Secret detection
- Model artifact signing
- PII protection

---

## Release Notes Template

### [Version] - YYYY-MM-DD

#### Added
- New features

#### Changed
- Changes in existing functionality

#### Deprecated
- Soon-to-be removed features

#### Removed
- Removed features

#### Fixed
- Bug fixes

#### Security
- Vulnerability fixes