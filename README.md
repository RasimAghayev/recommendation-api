# Recommendation API Template

A production-ready recommendation API template for rapid project initialization. This template provides a solid foundation for building scalable, real-time recommendation services with industry best practices.

## Features

- **Multi-language Support**: Templates for Go, Java, Python, Node.js, and Rust
- **Algorithms**: Collaborative filtering, content-based, hybrid, deep learning, bandits
- **Models**: Matrix factorization, neural collaborative filtering, LightFM, TensorFlow Recommenders, RecBole
- **Features**: Real-time inference, batch scoring, A/B testing, cold start, diversity, explainability
- **Data**: Event streaming (Kafka), feature stores (Feast), vector databases (Milvus, Pinecone, Weaviate)
- **Cloud-Native Ready**: Docker, Kubernetes, and Helm configurations
- **Observability Built-in**: Logging, metrics, tracing, model performance monitoring
- **CI/CD Pipeline**: GitHub Actions with test, build, security scan, and deploy stages
- **Developer Experience**: Makefile, dev containers, and local tooling

## Quick Start

### Using as a Template

1. Click **"Use this template"** on GitHub
2. Choose your target stack:
   - `go-recs` - Go with LightFM, Faiss, TensorFlow
   - `java-recs` - Java 21 with Spring Boot 3, DJL, H2O
   - `python-recs` - Python 3.11 with FastAPI, TensorFlow, RecBole, LightFM
   - `node-recs` - Node.js 20 with Fastify, TensorFlow.js, NodeFM
   - `rust-recs` - Rust with Axum, Candle, Burn, Faiss
3. Clone your new repository
4. Follow stack-specific README

### Local Development

```bash
# Clone the template
git clone https://github.com/RasimAghayev/recommendation-api.git my-recommendation-api
cd my-recommendation-api

# Choose your stack (example: Python)
cp -r templates/python-recs/* .

# Install dependencies
make deps

# Run locally with Docker Compose
docker-compose up -d

# Run tests
make test
```

## Project Structure

```
recommendation-api/
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── dependabot.yml      # Dependency updates
├── templates/
│   ├── go-recs/            # Go template
│   ├── java-recs/          # Java/Spring Boot template
│   ├── python-recs/        # Python/FastAPI template
│   ├── node-recs/          # Node.js/Fastify template
│   └── rust-recs/          # Rust/Axum template
├── kubernetes/             # K8s manifests (base + overlays)
├── docker/                 # Dockerfiles and compose
├── docs/
│   ├── architecture/       # ADRs and diagrams
│   ├── api/                # OpenAPI specs
│   └── runbooks/           # Operational procedures
├── Makefile                # Common development tasks
├── .devcontainer/          # VS Code dev container
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
├── SUPPORT.md
├── CHANGELOG.md
├── ACCESSIBILITY.md
└── CODEOWNERS
```

## Available Stacks

| Stack | Language | Framework | ML Libraries | Features | Status |
|-------|----------|-----------|--------------|----------|--------|
| Go | Go 1.22+ | Chi | LightFM, Faiss, TensorFlow | CF, Content, Hybrid | ✅ Stable |
| Java | Java 21 | Spring Boot 3 | DJL, H2O, Tribuo | CF, DL, Bandits | ✅ Stable |
| Python | Python 3.11+ | FastAPI | TensorFlow, RecBole, LightFM, Surprise | All algorithms | ✅ Stable |
| Node.js | Node.js 20+ | Fastify | TensorFlow.js, NodeFM | CF, Hybrid, Real-time | ✅ Stable |
| Rust | Rust 1.75+ | Axum | Candle, Burn, Faiss | CF, Content, Vector | 🚧 Beta |

Each stack includes:
- Collaborative filtering (ALS, BPR, WMF)
- Content-based filtering (TF-IDF, embeddings)
- Hybrid models (weighted, switching, mixed)
- Deep learning (NCF, DeepFM, SASRec, BERT4Rec)
- Multi-armed bandits (LinUCB, Thompson Sampling)
- Real-time inference API
- Batch scoring jobs
- A/B testing framework
- Cold start handling (popularity, content, meta-learning)
- Diversity and serendipity (MMR, DPP)
- Explainability (SHAP, LIME, attention)
- Feature store integration (Feast)
- Vector database integration (Milvus, Pinecone, Weaviate)
- Model registry and versioning
- Comprehensive audit logging
- OpenAPI/Swagger documentation
- Complete test suite

## Recommendation Features

### Algorithms

#### Collaborative Filtering
- **ALS** (Alternating Least Squares) - Implicit/explicit feedback
- **BPR** (Bayesian Personalized Ranking) - Pairwise ranking
- **WMF** (Weighted Matrix Factorization) - Confidence weighting
- **SLIM** (Sparse Linear Methods) - Item-item similarity

#### Content-Based
- **TF-IDF** + Cosine similarity
- **Embeddings** (Word2Vec, BERT, Sentence Transformers)
- **Metadata** (categories, tags, attributes)

#### Hybrid
- **Weighted** - Linear combination of scores
- **Switching** - Context-aware model selection
- **Mixed** - Feature-level combination
- **Cascade** - Sequential filtering

#### Deep Learning
- **NCF** (Neural Collaborative Filtering) - MLP + GMF
- **DeepFM** - Factorization Machines + DNN
- **SASRec** - Self-Attention Sequential Recommendation
- **BERT4Rec** - Bidirectional Encoder Representations
- **GRU4Rec** - Session-based with RNN

#### Bandits
- **LinUCB** - Contextual linear bandits
- **Thompson Sampling** - Bayesian bandits
- **Exp3** - Adversarial bandits

### Real-Time Inference
- **Latency**: < 50ms p99
- **Throughput**: 10K+ RPS
- **Caching**: Redis, in-memory
- **Batching**: Dynamic batching for throughput

### Batch Scoring
- **Scheduled**: Daily/weekly full refresh
- **Incremental**: Near real-time updates
- **Spark/Flink**: Distributed scoring
- **Output**: Parquet, database, feature store

### A/B Testing
- **Traffic splitting**: Consistent hashing
- **Metrics**: CTR, conversion, revenue, engagement
- **Statistical significance**: Sequential testing
- **Automation**: Auto-promotion rules

### Cold Start
- **New users**: Popularity, demographic, meta-learning
- **New items**: Content-based, transfer learning
- **New contexts**: Contextual bandits

### Diversity & Explainability
- **MMR** (Maximal Marginal Relevance)
- **DPP** (Determinantal Point Processes)
- **SHAP** values for feature importance
- **Attention** visualization

## Development Workflow

### Prerequisites

- Docker & Docker Compose
- Make
- Stack-specific tools (Go, Java, Python, Node.js, Rust)
- kubectl (for Kubernetes deployment)
- helm (for Helm charts)
- ML infrastructure (Kafka, Feast, Milvus/Pinecone/Weaviate)

### Common Commands

```bash
# Show all available commands
make help

# Install dependencies for all stacks
make deps-all

# Run tests for all stacks
make test-all

# Build Docker images for all stacks
make docker-build-all

# Lint all stacks
make lint-all

# Security scan
make security-scan

# Run database migrations
make migrate

# Train models
make train

# Generate documentation
make docs
```

## CI/CD Pipeline

The template includes a comprehensive GitHub Actions workflow:

1. **Validate** - Lint, format, security scan, secret detection
2. **Test** - Unit, integration, model quality, offline evaluation
3. **Train** - Model training pipeline (triggered on data changes)
4. **Build** - Multi-arch Docker images with SBOM
5. **Scan** - Vulnerability scanning (Trivy, Grype, Snyk)
6. **Deploy** - Staging and production deployments
7. **Release** - Automated semantic versioning

### Branch Strategy

- `main` - Protected, production-ready
- `develop` - Integration branch
- `feature/*` - Feature branches
- `release/*` - Release preparation
- `hotfix/*` - Emergency fixes
- `experiment/*` - ML experiments

## Configuration

### Environment Variables

```bash
# Application
SERVICE_NAME=recommendation-api
ENVIRONMENT=development
LOG_LEVEL=debug

# Database (metadata, user/item features)
DATABASE_URL=postgresql://user:pass@localhost:5432/recs_db
DATABASE_POOL_SIZE=20

# Redis (cache, sessions, real-time features)
REDIS_URL=redis://localhost:6379/0

# Message Broker (Kafka for events)
KAFKA_BROKERS=localhost:9092
KAFKA_CONSUMER_GROUP=recs-service
KAFKA_TOPICS=user-events,item-events,model-updates

# Feature Store (Feast)
FEAST_REGISTRY=gs://bucket/registry
FEAST_ONLINE_STORE=redis
FEAST_OFFLINE_STORE=bigquery

# Vector Database (Milvus)
MILVUS_HOST=localhost
MILVUS_PORT=19530
MILVUS_COLLECTION=embeddings

# Alternative: Pinecone
PINECONE_API_KEY=xxx
PINECONE_ENVIRONMENT=xxx
PINECONE_INDEX=recommendations

# Alternative: Weaviate
WEAVIATE_URL=http://localhost:8080
WEAVIATE_API_KEY=xxx

# ML Platform (MLflow)
MLFLOW_TRACKING_URI=http://mlflow:5000
MLFLOW_EXPERIMENT=recommendations

# Model Serving (TensorFlow Serving, Triton, TorchServe)
MODEL_SERVER_URL=http://model-server:8501
MODEL_NAME=recommender
MODEL_VERSION=latest

# A/B Testing
AB_TEST_ENABLED=true
AB_TEST_SPLIT=0.5

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
PROMETHEUS_PORT=9090

# Features
ENABLE_REAL_TIME=true
ENABLE_BATCH_SCORING=true
ENABLE_AB_TESTING=true
ENABLE_COLD_START=true
ENABLE_DIVERSITY=true
ENABLE_EXPLAINABILITY=true
```

## Deployment

### Docker Compose (Local)

```bash
docker-compose up -d
docker-compose logs -f recommendation-api
docker-compose down
```

### Kubernetes

```bash
kubectl apply -k kubernetes/overlays/dev
kubectl apply -k kubernetes/overlays/prod
kubectl get pods -n recommendations
```

### Helm

```bash
helm install recommendation-api ./kubernetes/helm/recommendation-api \
  --namespace recommendations --create-namespace \
  --values ./kubernetes/helm/recommendation-api/values-dev.yaml
```

## Observability

### Metrics
- **Inference**: Latency (p50, p95, p99), throughput, error rate
- **Model Quality**: Precision@K, Recall@K, NDCG@K, MAP, AUC
- **Business**: CTR, conversion, revenue per session, engagement
- **System**: Cache hit rate, queue depth, GPU utilization
- **Drift**: Feature drift, prediction drift, concept drift

### Logging
- Structured JSON logging
- Correlation IDs for request tracing
- Model input/output logging (sampling)
- Audit logging for model updates

### Tracing
- OpenTelemetry instrumentation
- Distributed tracing across services
- Custom spans for model inference

### Health Checks
- Liveness/Readiness/Startup probes
- Dependency health (DB, Redis, Kafka, Model Server, Vector DB)
- Model health (loaded, version, latency)

## Security

- Non-root containers
- Read-only root filesystem
- Dropped capabilities
- Security scanning in CI
- Dependency scanning
- SBOM generation
- Secret detection
- Model artifact signing
- API key authentication
- Rate limiting and abuse prevention
- PII protection in features

See [SECURITY.md](SECURITY.md) for vulnerability reporting.

## API Reference

### Recommendation Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/recommendations/users/{userId}` | Get user recommendations |
| POST | `/api/v1/recommendations/batch` | Batch recommendations |
| GET | `/api/v1/recommendations/items/{itemId}/similar` | Item-to-item |
| GET | `/api/v1/recommendations/trending` | Trending/popular |
| POST | `/api/v1/recommendations/contextual` | Context-aware |

### Model Management
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/models` | Register model |
| GET | `/api/v1/models` | List models |
| GET | `/api/v1/models/{id}` | Get model details |
| POST | `/api/v1/models/{id}/deploy` | Deploy model |
| POST | `/api/v1/models/{id}/promote` | Promote to production |

### A/B Testing
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/experiments` | Create experiment |
| GET | `/api/v1/experiments` | List experiments |
| GET | `/api/v1/experiments/{id}/results` | Get results |
| POST | `/api/v1/experiments/{id}/promote` | Promote variant |

### Feedback & Events
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/events/impression` | Log impression |
| POST | `/api/v1/events/click` | Log click |
| POST | `/api/v1/events/conversion` | Log conversion |
| POST | `/api/v1/feedback` | Explicit feedback |

## Testing

```bash
make test-unit
make test-integration
make test-offline-eval
make test-online-eval
make test-load
make test-all
```

## Documentation

- **API**: OpenAPI 3.0 specs in `docs/api/`
- **Architecture**: ADRs in `docs/architecture/`
- **Operations**: Runbooks in `docs/runbooks/`
- **Developer Guide**: `docs/developer-guide.md`
- **ML Guide**: `docs/ml-guide.md`

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - see [LICENSE](LICENSE).

## Support

See [SUPPORT.md](SUPPORT.md) for support options.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.