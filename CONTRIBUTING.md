# Contributing to Physical AI & Humanoid Robotics

Thank you for your interest in contributing! This guide will help you get started with development, coding standards, and the contribution process.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Contribution Workflow](#contribution-workflow)
- [Testing Requirements](#testing-requirements)
- [Documentation](#documentation)
- [Community Guidelines](#community-guidelines)

## Getting Started

### Prerequisites

Before contributing, ensure you have:
- Read the [README.md](README.md) and [SETUP.md](SETUP.md)
- Set up your local development environment
- Familiarized yourself with the project structure
- Checked existing issues and pull requests

### What to Contribute

We welcome contributions in these areas:

**High Priority:**
- New book chapters (Unity, Isaac Sim, VLA systems, Conversational AI)
- Code examples and tutorials
- Bug fixes
- Documentation improvements
- Test coverage
- Performance optimizations

**Medium Priority:**
- UI/UX enhancements for chatbot
- Selection-based RAG mode
- Conversation history
- User authentication

**Low Priority:**
- Translations
- Additional deployment platforms
- Advanced features

## Development Setup

### 1. Fork and Clone

```bash
# Fork the repository, then:
git clone <repository-url>
cd my_book
git remote add upstream <original-repository-url>
```

### 2. Create Feature Branch

```bash
git checkout -b feature/your-feature-name
# Or for bug fixes:
git checkout -b fix/bug-description
```

### 3. Install Dependencies

```bash
# Frontend
npm install

# Backend
python -m venv venv
virtualenv\Scripts\activate  # Windows
# source venv/bin/activate  # macOS/Linux
pip install -r backend/requirements.txt

# Development tools
pip install black pylint pytest pytest-asyncio pytest-cov
npm install --save-dev eslint prettier
```

### 4. Configure Environment

```bash
cp .env.example .env
# Add your API keys (use your own test credentials)
```

## Coding Standards

### Frontend (TypeScript/React)

**Style Guide:**
- Use TypeScript for all new code
- Follow a consistent style guide
- Use functional components with hooks (no class components)
- Use CSS Modules for component styling
- Prefix interface names with `I` (e.g., `IMessage`)

**Example:**
```typescript
interface IMessageProps {
  message: IMessage;
  onCitationClick?: (url: string) => void;
}

export default function MessageBubble({ message, onCitationClick }: IMessageProps): JSX.Element {
  const [isExpanded, setIsExpanded] = useState(false);

  return (
    <div className={styles.messageBubble}>
      {message.content}
    </div>
  );
}
```

**Formatting:**
```bash
# Run Prettier
npm run format

# Run ESLint
npm run lint
```

### Backend (Python/FastAPI)

**Style Guide:**
- Follow [PEP 8](https://peps.python.org/pep-0008/)
- Use type hints for all function signatures
- Use async/await for I/O operations
- Use Pydantic models for request/response validation
- Maximum line length: 100 characters

**Example:**
```python
from typing import List, Optional
from pydantic import BaseModel, Field

class QueryRequest(BaseModel):
    """Request model for RAG query"""
    query: str = Field(..., min_length=1, max_length=500)
    session_id: str = Field(default_factory=lambda: str(uuid.uuid4()))

    class Config:
        json_schema_extra = {