# Backend Developer Assessment: Multi-Tenant Document Q&A API

## Overview

Build a production-ready, microservices-based Document Intelligence API using FastAPI. This assessment evaluates your proficiency in async Python, database design, background processing, LLM integration, and DevOps practices.

**Time Estimate:** 5-6 working days

---

## Table of Contents

1. [Project Structure](#project-structure)
2. [Part 1: Project Setup & Docker Configuration](#part-1-project-setup--docker-configuration)
3. [Part 2: Authentication Service](#part-2-authentication-service)
4. [Part 3: Document Service](#part-3-document-service)
5. [Part 4: Q&A Service with LLM Integration](#part-4-qa-service-with-llm-integration)
6. [Part 5: Testing Strategy](#part-5-testing-strategy)
7. [Part 6: Code Quality & CI/CD](#part-6-code-quality--cicd)
8. [Evaluation Criteria](#evaluation-criteria)
9. [Submission Requirements](#submission-requirements)

---

## Project Structure

```
document-qa-api/
├── docker/
│   ├── Dockerfile
│   ├── Dockerfile.worker
│   └── docker-compose.yml
├── alembic/
│   ├── versions/
│   ├── env.py
│   └── alembic.ini
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── dependencies.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py
│   │       ├── auth.py
│   │       ├── documents.py
│   │       └── qa.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── security.py
│   │   ├── exceptions.py
│   │   └── middleware.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── user.py
│   │   ├── tenant.py
│   │   ├── document.py
│   │   └── question.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── document.py
│   │   ├── question.py
│   │   └── common.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py
│   │   ├── document_service.py
│   │   ├── llm_service.py
│   │   └── storage_service.py
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── base.py
│   │   ├── user_repository.py
│   │   ├── document_repository.py
│   │   └── question_repository.py
│   ├── tasks/
│   │   ├── __init__.py
│   │   ├── celery_app.py
│   │   └── document_tasks.py
│   └── db/
│       ├── __init__.py
│       ├── session.py
│       └── redis.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── unit/
│   │   ├── __init__.py
│   │   ├── test_auth_service.py
│   │   ├── test_document_service.py
│   │   └── test_llm_service.py
│   ├── integration/
│   │   ├── __init__.py
│   │   ├── test_auth_endpoints.py
│   │   ├── test_document_endpoints.py
│   │   └── test_qa_endpoints.py
│   └── fixtures/
│       ├── sample.pdf
│       └── sample.docx
├── scripts/
│   ├── start.sh
│   ├── start-worker.sh
│   └── wait-for-it.sh
├── .env.example
├── .gitignore
├── pyproject.toml
├── requirements.txt
├── requirements-dev.txt
├── Makefile
└── README.md
```

---

## Part 1: Project Setup & Docker Configuration

### 1.1 Requirements Files

**requirements.txt**
```txt
# Core Framework
fastapi==0.115.0
uvicorn[standard]==0.30.6
pydantic==2.9.2
pydantic-settings==2.5.2

# Database
sqlalchemy[asyncio]==2.0.35
asyncpg==0.29.0
alembic==1.13.3

# Redis & Celery
redis==5.1.1
celery[redis]==5.4.0

# Authentication
pyjwt==2.9.0
passlib[bcrypt]==1.7.4
bcrypt==4.2.0

# AWS/S3 Compatible Storage
aioboto3==13.1.1
boto3==1.35.24

# Document Processing
pymupdf==1.24.10
python-docx==1.1.2
python-multipart==0.0.12

# Utilities
httpx==0.27.2
tenacity==9.0.0
structlog==24.4.0
```

**requirements-dev.txt**
```txt
-r requirements.txt

# Testing
pytest==8.3.3
pytest-asyncio==0.24.0
pytest-cov==5.0.0
pytest-mock==3.14.0
httpx==0.27.2
factory-boy==3.3.1
faker==30.0.0

# Code Quality
black==24.8.0
flake8==7.1.1
mypy==1.11.2
isort==5.13.2

# Type Stubs
types-passlib==1.7.7.20240819
types-redis==4.6.0.20240903

# Development
pre-commit==3.8.0
```

### 1.2 Environment Configuration

**.env.example**
```bash
# Application
APP_NAME="Document Q&A API"
ENVIRONMENT=development
DEBUG=true

# Database
DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/docqa

# Redis
REDIS_URL=redis://localhost:6379/0

# Celery
CELERY_BROKER_URL=redis://localhost:6379/1
CELERY_RESULT_BACKEND=redis://localhost:6379/2

# JWT
JWT_SECRET_KEY=your-super-secret-key-change-in-production
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=30
JWT_REFRESH_TOKEN_EXPIRE_DAYS=7

# S3/DigitalOcean Spaces
S3_ENDPOINT_URL=http://localhost:9000
S3_ACCESS_KEY_ID=minioadmin
S3_SECRET_ACCESS_KEY=minioadmin
S3_BUCKET_NAME=documents
S3_REGION=us-east-1

# LLM
LLM_API_KEY=your-api-key
LLM_MODEL=claude-3-5-sonnet-20241022

# Rate Limiting
RATE_LIMIT_REQUESTS=100
RATE_LIMIT_WINDOW_SECONDS=60
```

### 1.3 Pydantic Settings

**app/config.py**
```python
from functools import lru_cache
from typing import Literal

from pydantic import PostgresDsn, RedisDsn, SecretStr, field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    """Application settings with validation."""
    
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        case_sensitive=False,
    )
    
    # Application
    app_name: str = "Document Q&A API"
    app_version: str = "1.0.0"
    environment: Literal["development", "staging", "production"] = "development"
    debug: bool = False
    
    # API
    api_v1_prefix: str = "/api/v1"
    
    # Database
    database_url: PostgresDsn
    database_pool_size: int = 5
    database_max_overflow: int = 10
    database_pool_timeout: int = 30
    
    # Redis
    redis_url: RedisDsn
    redis_cache_ttl: int = 3600
    
    # Celery
    celery_broker_url: str
    celery_result_backend: str
    
    # JWT
    jwt_secret_key: SecretStr
    jwt_algorithm: str = "HS256"
    jwt_access_token_expire_minutes: int = 30
    jwt_refresh_token_expire_days: int = 7
    
    # S3/DigitalOcean Spaces
    s3_endpoint_url: str
    s3_access_key_id: SecretStr
    s3_secret_access_key: SecretStr
    s3_bucket_name: str
    s3_region: str = "us-east-1"
    
    # LLM Configuration
    llm_api_key: SecretStr
    llm_model: str = "claude-3-5-sonnet-20241022"
    llm_max_tokens: int = 4096
    
    # Rate Limiting
    rate_limit_requests: int = 100
    rate_limit_window_seconds: int = 60

    @field_validator("database_url", mode="before")
    @classmethod
    def validate_database_url(cls, v: str) -> str:
        if v and not v.startswith("postgresql+asyncpg://"):
            v = v.replace("postgresql://", "postgresql+asyncpg://")
        return v


@lru_cache
def get_settings() -> Settings:
    """Cached settings instance."""
    return Settings()
```

### 1.4 Docker Configuration

**docker/Dockerfile** (Multi-stage build for API)
```dockerfile
# =============================================================================
# Stage 1: Builder
# =============================================================================
FROM python:3.11-slim as builder

WORKDIR /build

# Install build dependencies
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Create virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# =============================================================================
# Stage 2: Runtime
# =============================================================================
FROM python:3.11-slim as runtime

# Create non-root user for security
RUN groupadd --gid 1000 appgroup && \
    useradd --uid 1000 --gid appgroup --shell /bin/bash --create-home appuser

WORKDIR /app

# Install runtime dependencies only
RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    curl \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Copy application code
COPY --chown=appuser:appgroup ./app ./app
COPY --chown=appuser:appgroup ./alembic ./alembic
COPY --chown=appuser:appgroup ./alembic.ini .
COPY --chown=appuser:appgroup ./scripts ./scripts

# Make scripts executable
RUN chmod +x ./scripts/*.sh

# Switch to non-root user
USER appuser

# Environment variables
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONPATH=/app

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# Expose port
EXPOSE 8000

# Default command
CMD ["./scripts/start.sh"]
```

**docker/Dockerfile.worker** (Celery Worker)
```dockerfile
# =============================================================================
# Celery Worker Dockerfile
# =============================================================================
FROM python:3.11-slim as builder

WORKDIR /build

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

# =============================================================================
FROM python:3.11-slim as runtime

RUN groupadd --gid 1000 appgroup && \
    useradd --uid 1000 --gid appgroup --shell /bin/bash --create-home appuser

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    libpq5 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

COPY --chown=appuser:appgroup ./app ./app
COPY --chown=appuser:appgroup ./scripts ./scripts

RUN chmod +x ./scripts/*.sh

USER appuser

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONPATH=/app

# Health check for Celery worker
HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
    CMD celery -A app.tasks.celery_app inspect ping -d celery@$HOSTNAME || exit 1

CMD ["./scripts/start-worker.sh"]
```

**docker/docker-compose.yml**
```yaml
version: "3.9"

services:
  # ==========================================================================
  # API Service
  # ==========================================================================
  api:
    build:
      context: ..
      dockerfile: docker/Dockerfile
    container_name: docqa-api
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/docqa
      - REDIS_URL=redis://redis:6379/0
      - CELERY_BROKER_URL=redis://redis:6379/1
      - CELERY_RESULT_BACKEND=redis://redis:6379/2
      - JWT_SECRET_KEY=${JWT_SECRET_KEY:-supersecretkey}
      - S3_ENDPOINT_URL=${S3_ENDPOINT_URL:-http://minio:9000}
      - S3_ACCESS_KEY_ID=${S3_ACCESS_KEY_ID:-minioadmin}
      - S3_SECRET_ACCESS_KEY=${S3_SECRET_ACCESS_KEY:-minioadmin}
      - S3_BUCKET_NAME=${S3_BUCKET_NAME:-documents}
      - LLM_API_KEY=${LLM_API_KEY:-mock-key}
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
      minio:
        condition: service_started
    networks:
      - docqa-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
    restart: unless-stopped

  # ==========================================================================
  # Celery Worker
  # ==========================================================================
  worker:
    build:
      context: ..
      dockerfile: docker/Dockerfile.worker
    container_name: docqa-worker
    environment:
      - DATABASE_URL=postgresql+asyncpg://postgres:postgres@db:5432/docqa
      - REDIS_URL=redis://redis:6379/0
      - CELERY_BROKER_URL=redis://redis:6379/1
      - CELERY_RESULT_BACKEND=redis://redis:6379/2
      - S3_ENDPOINT_URL=http://minio:9000
      - S3_ACCESS_KEY_ID=${S3_ACCESS_KEY_ID:-minioadmin}
      - S3_SECRET_ACCESS_KEY=${S3_SECRET_ACCESS_KEY:-minioadmin}
      - S3_BUCKET_NAME=${S3_BUCKET_NAME:-documents}
    depends_on:
      - api
      - redis
      - db
    networks:
      - docqa-network
    restart: unless-stopped

  # ==========================================================================
  # Celery Beat (Scheduler)
  # ==========================================================================
  beat:
    build:
      context: ..
      dockerfile: docker/Dockerfile.worker
    container_name: docqa-beat
    command: ["celery", "-A", "app.tasks.celery_app", "beat", "--loglevel=info"]
    environment:
      - CELERY_BROKER_URL=redis://redis:6379/1
      - CELERY_RESULT_BACKEND=redis://redis:6379/2
    depends_on:
      - worker
      - redis
    networks:
      - docqa-network
    restart: unless-stopped

  # ==========================================================================
  # PostgreSQL Database
  # ==========================================================================
  db:
    image: postgres:16-alpine
    container_name: docqa-db
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=docqa
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - docqa-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d docqa"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ==========================================================================
  # Redis
  # ==========================================================================
  redis:
    image: redis:7-alpine
    container_name: docqa-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - docqa-network
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ==========================================================================
  # MinIO (S3-Compatible Storage)
  # ==========================================================================
  minio:
    image: minio/minio:latest
    container_name: docqa-minio
    command: server /data --console-address ":9001"
    environment:
      - MINIO_ROOT_USER=${S3_ACCESS_KEY_ID:-minioadmin}
      - MINIO_ROOT_PASSWORD=${S3_SECRET_ACCESS_KEY:-minioadmin}
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data
    networks:
      - docqa-network
    restart: unless-stopped

  # ==========================================================================
  # MinIO Client (Bucket Setup)
  # ==========================================================================
  minio-init:
    image: minio/mc:latest
    container_name: docqa-minio-init
    depends_on:
      - minio
    entrypoint: >
      /bin/sh -c "
      sleep 5;
      mc alias set myminio http://minio:9000 minioadmin minioadmin;
      mc mb myminio/documents --ignore-existing;
      exit 0;
      "
    networks:
      - docqa-network

networks:
  docqa-network:
    driver: bridge

volumes:
  postgres_data:
  redis_data:
  minio_data:
```

### 1.5 Startup Scripts

**scripts/start.sh**
```bash
#!/bin/bash
set -e

echo "Waiting for database..."
python -c "
import asyncio
import asyncpg
import os

async def wait_for_db():
    dsn = os.environ['DATABASE_URL'].replace('postgresql+asyncpg://', 'postgresql://')
    for i in range(30):
        try:
            conn = await asyncpg.connect(dsn)
            await conn.close()
            print('Database is ready!')
            return
        except Exception as e:
            print(f'Waiting for database... ({i+1}/30)')
            await asyncio.sleep(1)
    raise Exception('Database not available')

asyncio.run(wait_for_db())
"

echo "Running database migrations..."
alembic upgrade head

echo "Starting API server..."
exec uvicorn app.main:app \
    --host 0.0.0.0 \
    --port 8000 \
    --workers 4 \
    --loop uvloop \
    --http httptools \
    --log-level info
```

**scripts/start-worker.sh**
```bash
#!/bin/bash
set -e

echo "Waiting for Redis..."
python -c "
import redis
import os
import time

r = redis.from_url(os.environ['CELERY_BROKER_URL'])
for i in range(30):
    try:
        r.ping()
        print('Redis is ready!')
        break
    except Exception:
        print(f'Waiting for Redis... ({i+1}/30)')
        time.sleep(1)
else:
    raise Exception('Redis not available')
"

echo "Starting Celery worker..."
exec celery -A app.tasks.celery_app worker \
    --loglevel=info \
    --concurrency=4 \
    --prefetch-multiplier=1 \
    -Q default,documents
```

---

## Part 2: Authentication Service

### 2.1 Database Models

**app/models/base.py**
```python
import uuid
from datetime import datetime
from typing import Any

from sqlalchemy import DateTime, func
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.ext.asyncio import AsyncAttrs
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(AsyncAttrs, DeclarativeBase):
    """Base class for all models."""
    
    type_annotation_map = {
        uuid.UUID: UUID(as_uuid=True),
        datetime: DateTime(timezone=True),
    }


class TimestampMixin:
    """Mixin for created_at and updated_at timestamps."""
    
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        nullable=False,
    )
    updated_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
        onupdate=func.now(),
        nullable=False,
    )


class SoftDeleteMixin:
    """Mixin for soft delete functionality."""
    
    deleted_at: Mapped[datetime | None] = mapped_column(
        DateTime(timezone=True),
        nullable=True,
        default=None,
    )
    
    @property
    def is_deleted(self) -> bool:
        return self.deleted_at is not None
```

**app/models/tenant.py**
```python
import uuid
from typing import TYPE_CHECKING

from sqlalchemy import String, Index
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.models.base import Base, TimestampMixin

if TYPE_CHECKING:
    from app.models.user import User
    from app.models.document import Document


class Tenant(Base, TimestampMixin):
    """Tenant model for multi-tenancy support."""
    
    __tablename__ = "tenants"
    
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    name: Mapped[str] = mapped_column(String(255), nullable=False)
    slug: Mapped[str] = mapped_column(String(100), unique=True, nullable=False)
    is_active: Mapped[bool] = mapped_column(default=True)
    
    # Relationships
    users: Mapped[list["User"]] = relationship("User", back_populates="tenant", lazy="selectin")
    documents: Mapped[list["Document"]] = relationship("Document", back_populates="tenant", lazy="selectin")
    
    __table_args__ = (
        Index("ix_tenants_slug", "slug"),
        Index("ix_tenants_is_active", "is_active"),
    )
```

**app/models/user.py**
```python
import uuid
from enum import Enum
from typing import TYPE_CHECKING

from sqlalchemy import ForeignKey, String, Index, UniqueConstraint
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.models.base import Base, TimestampMixin, SoftDeleteMixin

if TYPE_CHECKING:
    from app.models.tenant import Tenant


class UserRole(str, Enum):
    ADMIN = "admin"
    MEMBER = "member"


class User(Base, TimestampMixin, SoftDeleteMixin):
    """User model with tenant association."""
    
    __tablename__ = "users"
    
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    email: Mapped[str] = mapped_column(String(255), nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    full_name: Mapped[str | None] = mapped_column(String(255), nullable=True)
    role: Mapped[UserRole] = mapped_column(default=UserRole.MEMBER)
    is_active: Mapped[bool] = mapped_column(default=True)
    
    # Tenant relationship
    tenant_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True),
        ForeignKey("tenants.id", ondelete="CASCADE"),
        nullable=False,
    )
    tenant: Mapped["Tenant"] = relationship("Tenant", back_populates="users", lazy="selectin")
    
    __table_args__ = (
        UniqueConstraint("email", "tenant_id", name="uq_user_email_tenant"),
        Index("ix_users_email", "email"),
        Index("ix_users_tenant_id", "tenant_id"),
    )
```

### 2.2 Security Module

**app/core/security.py**
```python
import uuid
from datetime import datetime, timedelta, timezone
from typing import Any

import jwt
from passlib.context import CryptContext

from app.config import get_settings

settings = get_settings()

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto", bcrypt__rounds=12)


def hash_password(password: str) -> str:
    """Hash a password using bcrypt."""
    return pwd_context.hash(password)


def verify_password(plain_password: str, hashed_password: str) -> bool:
    """Verify a password against its hash."""
    return pwd_context.verify(plain_password, hashed_password)


def create_access_token(user_id: uuid.UUID, tenant_id: uuid.UUID, role: str) -> str:
    """Create a new access token."""
    expire = datetime.now(timezone.utc) + timedelta(minutes=settings.jwt_access_token_expire_minutes)
    payload = {
        "sub": str(user_id),
        "tenant_id": str(tenant_id),
        "role": role,
        "exp": expire,
        "type": "access",
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, settings.jwt_secret_key.get_secret_value(), algorithm=settings.jwt_algorithm)


def create_refresh_token(user_id: uuid.UUID, tenant_id: uuid.UUID, role: str) -> str:
    """Create a new refresh token."""
    expire = datetime.now(timezone.utc) + timedelta(days=settings.jwt_refresh_token_expire_days)
    payload = {
        "sub": str(user_id),
        "tenant_id": str(tenant_id),
        "role": role,
        "exp": expire,
        "type": "refresh",
        "iat": datetime.now(timezone.utc),
    }
    return jwt.encode(payload, settings.jwt_secret_key.get_secret_value(), algorithm=settings.jwt_algorithm)


def decode_token(token: str) -> dict[str, Any]:
    """Decode and validate a JWT token."""
    return jwt.decode(token, settings.jwt_secret_key.get_secret_value(), algorithms=[settings.jwt_algorithm])


def create_token_pair(user_id: uuid.UUID, tenant_id: uuid.UUID, role: str) -> tuple[str, str]:
    """Create both access and refresh tokens."""
    return create_access_token(user_id, tenant_id, role), create_refresh_token(user_id, tenant_id, role)
```

### 2.3 Auth Endpoints

**app/api/v1/auth.py**
```python
from fastapi import APIRouter, Depends, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db_session
from app.dependencies import CurrentUser
from app.schemas.auth import RefreshTokenRequest, TokenPair, UserCreate, UserLogin, UserResponse
from app.services.auth_service import AuthService

router = APIRouter(prefix="/auth", tags=["Authentication"])


@router.post("/register", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def register(data: UserCreate, db: AsyncSession = Depends(get_db_session)) -> UserResponse:
    """Register a new user with a new tenant organization."""
    service = AuthService(db)
    user, _ = await service.register(data)
    return UserResponse.model_validate(user)


@router.post("/login", response_model=TokenPair)
async def login(data: UserLogin, db: AsyncSession = Depends(get_db_session)) -> TokenPair:
    """Authenticate user and return JWT access and refresh tokens."""
    service = AuthService(db)
    _, tokens = await service.login(data)
    return tokens


@router.post("/refresh", response_model=TokenPair)
async def refresh_token(data: RefreshTokenRequest, db: AsyncSession = Depends(get_db_session)) -> TokenPair:
    """Get new access and refresh tokens using a valid refresh token."""
    service = AuthService(db)
    return await service.refresh_tokens(data.refresh_token)


@router.get("/me", response_model=UserResponse)
async def get_current_user_profile(current_user: CurrentUser) -> UserResponse:
    """Get the profile of the currently authenticated user."""
    return UserResponse.model_validate(current_user)
```

---

## Part 3: Document Service

### 3.1 Document Model

**app/models/document.py**
```python
import uuid
from enum import Enum
from typing import TYPE_CHECKING

from sqlalchemy import ForeignKey, String, Text, Integer, Index
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.models.base import Base, TimestampMixin, SoftDeleteMixin

if TYPE_CHECKING:
    from app.models.tenant import Tenant
    from app.models.user import User


class FileType(str, Enum):
    PDF = "pdf"
    DOCX = "docx"


class DocumentStatus(str, Enum):
    PENDING = "pending"
    PROCESSING = "processing"
    COMPLETED = "completed"
    FAILED = "failed"


class Document(Base, TimestampMixin, SoftDeleteMixin):
    """Document model for uploaded files."""
    
    __tablename__ = "documents"
    
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    filename: Mapped[str] = mapped_column(String(255), nullable=False)
    original_filename: Mapped[str] = mapped_column(String(255), nullable=False)
    file_type: Mapped[FileType] = mapped_column(nullable=False)
    file_size: Mapped[int] = mapped_column(Integer, nullable=False)
    s3_key: Mapped[str] = mapped_column(String(512), nullable=False)
    status: Mapped[DocumentStatus] = mapped_column(default=DocumentStatus.PENDING)
    page_count: Mapped[int | None] = mapped_column(Integer, nullable=True)
    error_message: Mapped[str | None] = mapped_column(Text, nullable=True)
    
    # Relationships
    tenant_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("tenants.id", ondelete="CASCADE"), nullable=False
    )
    tenant: Mapped["Tenant"] = relationship("Tenant", back_populates="documents", lazy="selectin")
    
    created_by_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("users.id", ondelete="SET NULL"), nullable=True
    )
    created_by: Mapped["User"] = relationship("User", lazy="selectin")
    
    chunks: Mapped[list["DocumentChunk"]] = relationship(
        "DocumentChunk", back_populates="document", lazy="selectin", cascade="all, delete-orphan"
    )
    
    __table_args__ = (
        Index("ix_documents_tenant_id", "tenant_id"),
        Index("ix_documents_status", "status"),
    )


class DocumentChunk(Base, TimestampMixin):
    """Document chunk for text segments."""
    
    __tablename__ = "document_chunks"
    
    id: Mapped[uuid.UUID] = mapped_column(primary_key=True, default=uuid.uuid4)
    document_id: Mapped[uuid.UUID] = mapped_column(
        UUID(as_uuid=True), ForeignKey("documents.id", ondelete="CASCADE"), nullable=False
    )
    content: Mapped[str] = mapped_column(Text, nullable=False)
    chunk_index: Mapped[int] = mapped_column(Integer, nullable=False)
    page_number: Mapped[int | None] = mapped_column(Integer, nullable=True)
    token_count: Mapped[int] = mapped_column(Integer, nullable=False)
    
    document: Mapped["Document"] = relationship("Document", back_populates="chunks")
    
    __table_args__ = (Index("ix_document_chunks_document_id", "document_id"),)
```

### 3.2 Celery Tasks

**app/tasks/celery_app.py**
```python
from celery import Celery
from app.config import get_settings

settings = get_settings()

celery_app = Celery(
    "docqa",
    broker=settings.celery_broker_url,
    backend=settings.celery_result_backend,
)

celery_app.conf.update(
    task_serializer="json",
    accept_content=["json"],
    result_serializer="json",
    timezone="UTC",
    enable_utc=True,
    task_track_started=True,
    task_time_limit=600,
    task_soft_time_limit=540,
    worker_prefetch_multiplier=1,
    task_acks_late=True,
    task_reject_on_worker_lost=True,
    task_routes={"app.tasks.document_tasks.*": {"queue": "documents"}},
    beat_schedule={
        "cleanup-failed-documents": {
            "task": "app.tasks.document_tasks.cleanup_failed_documents",
            "schedule": 3600.0,
        },
    },
)

celery_app.autodiscover_tasks(["app.tasks"])
```

**app/tasks/document_tasks.py**
```python
import asyncio
import uuid
from typing import List

import fitz  # PyMuPDF
from celery import Task
from docx import Document as DocxDocument
from redis import Redis
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlalchemy.orm import sessionmaker

from app.config import get_settings
from app.models.document import Document, DocumentChunk, DocumentStatus
from app.services.storage_service import StorageService
from app.tasks.celery_app import celery_app

settings = get_settings()


def get_async_session() -> AsyncSession:
    """Create an async database session for Celery tasks."""
    engine = create_async_engine(str(settings.database_url))
    async_session = sessionmaker(engine, class_=AsyncSession, expire_on_commit=False)
    return async_session()


def chunk_text(text: str, max_tokens: int = 500) -> List[dict]:
    """Split text into chunks of approximately max_tokens."""
    words = text.split()
    chunks = []
    current_chunk = []
    current_count = 0
    
    for word in words:
        word_tokens = len(word) // 4 + 1
        if current_count + word_tokens > max_tokens and current_chunk:
            chunks.append({"content": " ".join(current_chunk), "token_count": current_count})
            current_chunk = [word]
            current_count = word_tokens
        else:
            current_chunk.append(word)
            current_count += word_tokens
    
    if current_chunk:
        chunks.append({"content": " ".join(current_chunk), "token_count": current_count})
    
    return chunks


class DocumentProcessingTask(Task):
    """Base task with error handling and retries."""
    autoretry_for = (Exception,)
    retry_backoff = True
    retry_backoff_max = 600
    retry_jitter = True
    max_retries = 3


@celery_app.task(bind=True, base=DocumentProcessingTask, name="app.tasks.document_tasks.process_document")
def process_document(self, document_id: str) -> dict:
    """Process an uploaded document asynchronously."""
    return asyncio.get_event_loop().run_until_complete(_process_document_async(self, document_id))


async def _process_document_async(task: Task, document_id: str) -> dict:
    """Async implementation of document processing."""
    doc_uuid = uuid.UUID(document_id)
    storage = StorageService()
    redis_client = Redis.from_url(str(settings.redis_url))
    
    async with get_async_session() as db:
        result = await db.execute(select(Document).where(Document.id == doc_uuid))
        document = result.scalar_one_or_none()
        
        if not document:
            raise ValueError(f"Document {document_id} not found")
        
        try:
            document.status = DocumentStatus.PROCESSING
            await db.commit()
            
            content = await storage.download_file(document.s3_key)
            
            if document.file_type.value == "pdf":
                doc = fitz.open(stream=content, filetype="pdf")
                text = "".join([page.get_text() for page in doc])
                page_count = len(doc)
                doc.close()
            else:
                import io
                doc = DocxDocument(io.BytesIO(content))
                text = "\n".join([para.text for para in doc.paragraphs])
                page_count = max(1, len(text) // 3000)
            
            document.page_count = page_count
            chunks = chunk_text(text)
            
            for idx, chunk_data in enumerate(chunks):
                chunk = DocumentChunk(
                    document_id=document.id,
                    content=chunk_data["content"],
                    chunk_index=idx,
                    token_count=chunk_data["token_count"],
                )
                db.add(chunk)
            
            document.status = DocumentStatus.COMPLETED
            await db.commit()
            
            redis_client.xadd("document_events", {
                "event": "document_processed",
                "document_id": document_id,
                "tenant_id": str(document.tenant_id),
                "status": "completed",
                "chunk_count": str(len(chunks)),
            })
            
            return {"document_id": document_id, "status": "completed", "chunks": len(chunks), "pages": page_count}
            
        except Exception as e:
            document.status = DocumentStatus.FAILED
            document.error_message = str(e)
            await db.commit()
            redis_client.xadd("document_events", {
                "event": "document_failed",
                "document_id": document_id,
                "error": str(e),
            })
            raise
```

---

## Part 4: Q&A Service with LLM Integration

### 4.1 LLM Service

**app/services/llm_service.py**
```python
import asyncio
import json
from typing import AsyncGenerator, List

import httpx
from tenacity import retry, stop_after_attempt, wait_exponential

from app.config import get_settings

settings = get_settings()


class LLMService:
    """Service for LLM API interactions."""
    
    def __init__(self) -> None:
        self.api_key = settings.llm_api_key.get_secret_value()
        self.model = settings.llm_model
        self.max_tokens = settings.llm_max_tokens
    
    def _build_prompt(self, question: str, context: List[str]) -> str:
        """Build a prompt with context for the LLM."""
        context_text = "\n\n---\n\n".join(context)
        return f"""Based on the following context, answer the question.
If the answer cannot be found in the context, say so.

Context:
{context_text}

Question: {question}

Answer:"""
    
    @retry(stop=stop_after_attempt(3), wait=wait_exponential(multiplier=1, min=2, max=10))
    async def get_answer(self, question: str, context: List[str]) -> dict:
        """Get a complete answer from the LLM."""
        if self.api_key == "mock-key":
            return await self._mock_answer(question, context)
        
        # Production implementation would call actual API here
        prompt = self._build_prompt(question, context)
        async with httpx.AsyncClient() as client:
            response = await client.post(
                "https://api.anthropic.com/v1/messages",
                headers={
                    "x-api-key": self.api_key,
                    "anthropic-version": "2023-06-01",
                    "content-type": "application/json",
                },
                json={
                    "model": self.model,
                    "max_tokens": self.max_tokens,
                    "messages": [{"role": "user", "content": prompt}],
                },
                timeout=60.0,
            )
            response.raise_for_status()
            data = response.json()
            return {"answer": data["content"][0]["text"], "tokens_used": data["usage"]["output_tokens"]}
    
    async def stream_answer(self, question: str, context: List[str]) -> AsyncGenerator[str, None]:
        """Stream answer from the LLM using SSE."""
        if self.api_key == "mock-key":
            async for chunk in self._mock_stream_answer(question, context):
                yield chunk
            return
        
        # Production streaming implementation
        prompt = self._build_prompt(question, context)
        async with httpx.AsyncClient() as client:
            async with client.stream(
                "POST",
                "https://api.anthropic.com/v1/messages",
                headers={
                    "x-api-key": self.api_key,
                    "anthropic-version": "2023-06-01",
                    "content-type": "application/json",
                },
                json={
                    "model": self.model,
                    "max_tokens": self.max_tokens,
                    "messages": [{"role": "user", "content": prompt}],
                    "stream": True,
                },
                timeout=60.0,
            ) as response:
                async for line in response.aiter_lines():
                    if line.startswith("data: "):
                        data = json.loads(line[6:])
                        if data["type"] == "content_block_delta":
                            yield data["delta"]["text"]
    
    async def _mock_answer(self, question: str, context: List[str]) -> dict:
        """Mock answer for testing."""
        await asyncio.sleep(0.5)
        return {
            "answer": f"Based on {len(context)} context sections, here is the answer to '{question}': This is a mock response.",
            "tokens_used": 50,
        }
    
    async def _mock_stream_answer(self, question: str, context: List[str]) -> AsyncGenerator[str, None]:
        """Mock streaming answer for testing."""
        response = f"Based on {len(context)} sections, here is the streaming answer to '{question}'. "
        for word in response.split():
            await asyncio.sleep(0.05)
            yield word + " "
```

### 4.2 Q&A Endpoints with SSE

**app/api/v1/qa.py**
```python
import json
import uuid

from fastapi import APIRouter, Depends, HTTPException, status
from fastapi.responses import StreamingResponse
from sqlalchemy.ext.asyncio import AsyncSession

from app.db.session import get_db_session
from app.db.redis import get_redis
from app.dependencies import CurrentUser
from app.schemas.question import QuestionCreate, QuestionHistoryResponse, QuestionResponse
from app.services.llm_service import LLMService
from app.services.qa_service import QAService
from app.config import get_settings

router = APIRouter(prefix="/qa", tags=["Q&A"])
settings = get_settings()


@router.post("/ask", response_model=QuestionResponse)
async def ask_question(
    request: QuestionCreate,
    current_user: CurrentUser = None,
    db: AsyncSession = Depends(get_db_session),
    redis=Depends(get_redis),
) -> QuestionResponse:
    """Ask a question about uploaded documents."""
    # Rate limiting
    rate_key = f"rate_limit:{current_user.tenant_id}:qa"
    current_count = await redis.incr(rate_key)
    if current_count == 1:
        await redis.expire(rate_key, 60)
    
    if current_count > settings.rate_limit_requests:
        raise HTTPException(status_code=status.HTTP_429_TOO_MANY_REQUESTS, detail="Rate limit exceeded")
    
    service = QAService(db)
    llm_service = LLMService()
    
    chunks = await service.retrieve_relevant_chunks(
        question=request.question,
        tenant_id=current_user.tenant_id,
        document_id=request.document_id,
        top_k=5,
    )
    
    if not chunks:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="No relevant documents found")
    
    context = [chunk.content for chunk in chunks]
    result = await llm_service.get_answer(request.question, context)
    
    question = await service.save_question(
        tenant_id=current_user.tenant_id,
        user_id=current_user.id,
        question_text=request.question,
        answer_text=result["answer"],
        tokens_used=result["tokens_used"],
        document_id=request.document_id,
    )
    
    return QuestionResponse.model_validate(question)


@router.post("/ask/stream")
async def ask_question_stream(
    request: QuestionCreate,
    current_user: CurrentUser = None,
    db: AsyncSession = Depends(get_db_session),
    redis=Depends(get_redis),
):
    """Ask a question and receive a streaming response via Server-Sent Events."""
    # Rate limiting
    rate_key = f"rate_limit:{current_user.tenant_id}:qa_stream"
    current_count = await redis.incr(rate_key)
    if current_count == 1:
        await redis.expire(rate_key, 60)
    
    if current_count > settings.rate_limit_requests:
        raise HTTPException(status_code=status.HTTP_429_TOO_MANY_REQUESTS, detail="Rate limit exceeded")
    
    service = QAService(db)
    llm_service = LLMService()
    
    chunks = await service.retrieve_relevant_chunks(
        question=request.question,
        tenant_id=current_user.tenant_id,
        document_id=request.document_id,
        top_k=5,
    )
    
    if not chunks:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="No relevant documents found")
    
    context = [chunk.content for chunk in chunks]
    
    async def generate():
        """Generate SSE events."""
        full_answer = ""
        try:
            async for chunk in llm_service.stream_answer(request.question, context):
                full_answer += chunk
                yield f"data: {json.dumps({'chunk': chunk})}\n\n"
            
            await service.save_question(
                tenant_id=current_user.tenant_id,
                user_id=current_user.id,
                question_text=request.question,
                answer_text=full_answer,
                tokens_used=len(full_answer.split()),
                document_id=request.document_id,
            )
            
            yield f"data: {json.dumps({'done': True})}\n\n"
        except Exception as e:
            yield f"data: {json.dumps({'error': str(e)})}\n\n"
    
    return StreamingResponse(
        generate(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "Connection": "keep-alive", "X-Accel-Buffering": "no"},
    )


@router.get("/history", response_model=QuestionHistoryResponse)
async def get_question_history(
    page: int = 1,
    page_size: int = 20,
    document_id: uuid.UUID | None = None,
    current_user: CurrentUser = None,
    db: AsyncSession = Depends(get_db_session),
) -> QuestionHistoryResponse:
    """Get the history of questions asked by the current tenant."""
    service = QAService(db)
    questions, total = await service.get_question_history(
        tenant_id=current_user.tenant_id,
        page=page,
        page_size=page_size,
        document_id=document_id,
    )
    
    return QuestionHistoryResponse(
        items=[QuestionResponse.model_validate(q) for q in questions],
        total=total,
        page=page,
        page_size=page_size,
    )
```

---

## Part 5: Testing Strategy

### 5.1 Test Configuration

**tests/conftest.py**
```python
import asyncio
import uuid
from typing import AsyncGenerator, Generator

import pytest
import pytest_asyncio
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import NullPool

from app.core.security import hash_password
from app.db.session import get_db_session
from app.dependencies import get_current_user
from app.main import app
from app.models.base import Base
from app.models.tenant import Tenant
from app.models.user import User, UserRole

TEST_DATABASE_URL = "postgresql+asyncpg://postgres:postgres@localhost:5432/docqa_test"


@pytest.fixture(scope="session")
def event_loop() -> Generator:
    """Create an event loop for the test session."""
    loop = asyncio.get_event_loop_policy().new_event_loop()
    yield loop
    loop.close()


@pytest_asyncio.fixture(scope="session")
async def test_engine():
    """Create a test database engine."""
    engine = create_async_engine(TEST_DATABASE_URL, poolclass=NullPool, echo=False)
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    
    yield engine
    
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
    
    await engine.dispose()


@pytest_asyncio.fixture
async def db_session(test_engine) -> AsyncGenerator[AsyncSession, None]:
    """Create a test database session with transaction rollback."""
    async_session = sessionmaker(test_engine, class_=AsyncSession, expire_on_commit=False)
    
    async with async_session() as session:
        async with session.begin():
            yield session
            await session.rollback()


@pytest_asyncio.fixture
async def test_tenant(db_session: AsyncSession) -> Tenant:
    """Create a test tenant."""
    tenant = Tenant(id=uuid.uuid4(), name="Test Organization", slug="test-org")
    db_session.add(tenant)
    await db_session.flush()
    return tenant


@pytest_asyncio.fixture
async def test_user(db_session: AsyncSession, test_tenant: Tenant) -> User:
    """Create a test user."""
    user = User(
        id=uuid.uuid4(),
        email="test@example.com",
        hashed_password=hash_password("TestPass123!"),
        full_name="Test User",
        tenant_id=test_tenant.id,
        role=UserRole.ADMIN,
    )
    db_session.add(user)
    await db_session.flush()
    return user


@pytest_asyncio.fixture
async def authenticated_client(db_session: AsyncSession, test_user: User) -> AsyncGenerator[AsyncClient, None]:
    """Create an authenticated test client."""
    
    async def override_get_db():
        yield db_session
    
    async def override_get_current_user():
        return test_user
    
    app.dependency_overrides[get_db_session] = override_get_db
    app.dependency_overrides[get_current_user] = override_get_current_user
    
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        yield client
    
    app.dependency_overrides.clear()


@pytest_asyncio.fixture
async def unauthenticated_client() -> AsyncGenerator[AsyncClient, None]:
    """Create an unauthenticated test client."""
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as client:
        yield client
```

### 5.2 Unit Tests

**tests/unit/test_auth_service.py**
```python
import pytest
from app.core.security import hash_password, verify_password, create_token_pair
from app.services.auth_service import AuthService
from app.schemas.auth import UserCreate, UserLogin
from app.core.exceptions import AuthenticationError, ConflictError


class TestPasswordHashing:
    """Tests for password hashing functions."""
    
    def test_hash_password_returns_bcrypt_hash(self):
        password = "TestPassword123!"
        hashed = hash_password(password)
        assert hashed != password
        assert hashed.startswith("$2b$")
    
    def test_verify_password_correct(self):
        password = "TestPassword123!"
        hashed = hash_password(password)
        assert verify_password(password, hashed) is True
    
    def test_verify_password_incorrect(self):
        password = "TestPassword123!"
        hashed = hash_password(password)
        assert verify_password("WrongPassword", hashed) is False


class TestTokenCreation:
    """Tests for JWT token creation."""
    
    def test_create_token_pair_returns_two_tokens(self):
        import uuid
        user_id, tenant_id = uuid.uuid4(), uuid.uuid4()
        access_token, refresh_token = create_token_pair(user_id, tenant_id, "admin")
        
        assert access_token is not None
        assert refresh_token is not None
        assert access_token != refresh_token


class TestAuthService:
    """Tests for AuthService."""
    
    @pytest.mark.asyncio
    async def test_register_creates_tenant_and_user(self, db_session):
        service = AuthService(db_session)
        data = UserCreate(
            email="newuser@example.com",
            password="SecurePass123!",
            full_name="New User",
            tenant_name="New Organization",
        )
        
        user, tokens = await service.register(data)
        
        assert user.email == data.email
        assert user.tenant.name == data.tenant_name
        assert user.role.value == "admin"
        assert tokens.access_token is not None
    
    @pytest.mark.asyncio
    async def test_login_valid_credentials(self, db_session, test_user, test_tenant):
        service = AuthService(db_session)
        data = UserLogin(email="test@example.com", password="TestPass123!", tenant_slug="test-org")
        
        user, tokens = await service.login(data)
        
        assert user.id == test_user.id
        assert tokens.access_token is not None
    
    @pytest.mark.asyncio
    async def test_login_invalid_password_fails(self, db_session, test_user, test_tenant):
        service = AuthService(db_session)
        data = UserLogin(email="test@example.com", password="WrongPassword123!", tenant_slug="test-org")
        
        with pytest.raises(AuthenticationError):
            await service.login(data)
```

### 5.3 Integration Tests

**tests/integration/test_auth_endpoints.py**
```python
import pytest
from httpx import AsyncClient


class TestAuthEndpoints:
    """Integration tests for authentication endpoints."""
    
    @pytest.mark.asyncio
    async def test_register_success(self, unauthenticated_client: AsyncClient):
        response = await unauthenticated_client.post(
            "/api/v1/auth/register",
            json={
                "email": "newuser@test.com",
                "password": "SecurePass123!",
                "full_name": "New User",
                "tenant_name": "New Test Org",
            },
        )
        
        assert response.status_code == 201
        data = response.json()
        assert data["email"] == "newuser@test.com"
        assert "tenant" in data
    
    @pytest.mark.asyncio
    async def test_register_weak_password(self, unauthenticated_client: AsyncClient):
        response = await unauthenticated_client.post(
            "/api/v1/auth/register",
            json={"email": "user@test.com", "password": "weak", "tenant_name": "Test Org"},
        )
        assert response.status_code == 422
    
    @pytest.mark.asyncio
    async def test_get_current_user(self, authenticated_client: AsyncClient):
        response = await authenticated_client.get("/api/v1/auth/me")
        assert response.status_code == 200
        assert response.json()["email"] == "test@example.com"
    
    @pytest.mark.asyncio
    async def test_unauthorized_access(self, unauthenticated_client: AsyncClient):
        response = await unauthenticated_client.get("/api/v1/auth/me")
        assert response.status_code == 403
```

---

## Part 6: Code Quality & CI/CD

### 6.1 Code Quality Configuration

**pyproject.toml**
```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
addopts = ["-v", "--tb=short", "--strict-markers"]
markers = [
    "slow: marks tests as slow",
    "integration: marks tests as integration tests",
]

[tool.coverage.run]
source = ["app"]
omit = ["app/tasks/*", "*/tests/*"]
branch = true

[tool.coverage.report]
fail_under = 80
show_missing = true

[tool.black]
line-length = 88
target-version = ["py311"]

[tool.isort]
profile = "black"
line_length = 88
known_first_party = ["app"]

[tool.mypy]
python_version = "3.11"
strict = true
ignore_missing_imports = true
```

### 6.2 GitHub Actions CI/CD

**.github/workflows/ci.yml**
```yaml
name: CI Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint:
    name: Code Quality
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install black flake8 isort mypy -r requirements-dev.txt
      - run: black --check .
      - run: isort --check-only .
      - run: flake8 .
      - run: mypy app --ignore-missing-imports

  test:
    name: Tests
    runs-on: ubuntu-latest
    needs: lint
    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: docqa_test
        ports: ["5432:5432"]
        options: --health-cmd pg_isready --health-interval 10s --health-timeout 5s --health-retries 5
      redis:
        image: redis:7-alpine
        ports: ["6379:6379"]
        options: --health-cmd "redis-cli ping" --health-interval 10s --health-timeout 5s --health-retries 5
    
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install -r requirements-dev.txt
      - run: pytest --cov=app --cov-report=xml
        env:
          DATABASE_URL: postgresql+asyncpg://postgres:postgres@localhost:5432/docqa_test
          REDIS_URL: redis://localhost:6379/0
          CELERY_BROKER_URL: redis://localhost:6379/1
          CELERY_RESULT_BACKEND: redis://localhost:6379/2
          JWT_SECRET_KEY: test-secret-key
          S3_ENDPOINT_URL: http://localhost:9000
          S3_ACCESS_KEY_ID: minioadmin
          S3_SECRET_ACCESS_KEY: minioadmin
          S3_BUCKET_NAME: test-documents
          LLM_API_KEY: mock-key
      - uses: codecov/codecov-action@v4
        with:
          file: ./coverage.xml

  build:
    name: Build Docker
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/build-push-action@v5
        with:
          context: .
          file: docker/Dockerfile
          push: false
          tags: docqa-api:${{ github.sha }}
```

### 6.3 Makefile

**Makefile**
```makefile
.PHONY: help install dev test lint format docker-build docker-up docker-down migrate

help:
	@echo "Commands: install, dev, test, lint, format, docker-build, docker-up, docker-down, migrate"

install:
	pip install -r requirements.txt

dev:
	pip install -r requirements-dev.txt
	pre-commit install

test:
	pytest --cov=app --cov-report=term-missing --cov-report=html

lint:
	black --check .
	isort --check-only .
	flake8 .
	mypy app --ignore-missing-imports

format:
	black .
	isort .

docker-build:
	docker-compose -f docker/docker-compose.yml build

docker-up:
	docker-compose -f docker/docker-compose.yml up -d

docker-down:
	docker-compose -f docker/docker-compose.yml down -v

migrate:
	alembic upgrade head
```

---

## Evaluation Criteria

### Scoring Rubric

| Category | Weight | Excellent (90-100%) | Good (70-89%) | Needs Improvement (<70%) |
|----------|--------|---------------------|---------------|--------------------------|
| **API Design** | 20% | RESTful conventions, proper HTTP methods/status codes, versioning | Mostly RESTful, minor inconsistencies | Missing versioning, wrong status codes |
| **Async Patterns** | 20% | Correct async/await everywhere, no blocking calls | Minor blocking issues | Blocking I/O in async context |
| **Database Design** | 15% | Normalized schema, proper indexes, tenant isolation | Good schema but missing indexes | Poor normalization, N+1 queries |
| **Security** | 15% | Secure JWT, proper password hashing, rate limiting | JWT works but minor issues | Weak passwords, no rate limiting |
| **Background Tasks** | 15% | Celery properly configured, error handling, retries | Tasks work but lack retries | Tasks fail silently |
| **Code Quality** | 15% | Full type hints, 80%+ coverage, clean architecture | Some type hints, 60%+ coverage | No type hints, minimal tests |

### Bonus Points

| Bonus Item | Points |
|------------|--------|
| WebSocket for real-time updates | +5% |
| Request tracing with correlation IDs | +3% |
| Prometheus metrics endpoint | +3% |
| Simple Next.js frontend | +5% |

---

## Submission Requirements

### Checklist

```markdown
- [ ] All endpoints implemented and working
- [ ] Docker Compose starts without errors
- [ ] All tests pass (pytest exits with code 0)
- [ ] Code quality checks pass (black, flake8, mypy)
- [ ] Test coverage >= 80%
- [ ] README includes setup instructions
- [ ] API documentation at /docs
- [ ] Migrations run successfully
- [ ] Background worker processes documents
- [ ] SSE streaming works for Q&A
```

### Time Estimate

| Phase | Duration |
|-------|----------|
| Setup & Docker | 4-6 hours |
| Auth Service | 6-8 hours |
| Document Service | 8-10 hours |
| Q&A Service | 6-8 hours |
| Polish & Documentation | 4-6 hours |
| **Total** | **28-38 hours** |

---

## Getting Started

```bash
# Clone and setup
git clone <your-repo>
cd document-qa-api

# Install dependencies
python -m venv venv
source venv/bin/activate
pip install -r requirements-dev.txt

# Start services
docker-compose -f docker/docker-compose.yml up -d

# Run migrations
alembic upgrade head

# Run tests
pytest --cov=app

# Start development server
uvicorn app.main:app --reload
```

Good luck! 🚀
