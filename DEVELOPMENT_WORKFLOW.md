# Development Workflow

## Project Planning

### 1. Specifications
- Create detailed specs in `work/plans/YYYY-MM-DD-feature-name.md`
- Include user stories, acceptance criteria, technical approach

### 2. Architecture Decisions
- Document major decisions in `work/decisions/YYYY-MM-DD-decision-title.md`
- Use format: Context, Decision, Consequences

### 3. Implementation
- Write tests first (TDD)
- Keep functions small (<30 lines)
- Max 2 levels of nesting
- Use type hints for all public functions

## Python Standards

### Code Quality
- **Typing**: Type hints on all public functions/classes
- **Naming**: Descriptive names, no abbreviations
- **Modules**: Group related functions, use `__all__`
- **Error Handling**: Specific exceptions, no broad `except Exception`
- **Style**: black + ruff/flake8

### Testing
```bash
# Run tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Type checking
mypy src/
```

## Git Workflow

```bash
# Create feature branch
git checkout -b feature/your-feature-name

# Regular commits
git add .
git commit -m "feat: descriptive message"

# Push to remote
git push origin feature/your-feature-name
```

## Pre-Commit Checklist

- [ ] Tests pass (`pytest`)
- [ ] Type hints added for new functions
- [ ] No broad exception catching
- [ ] Functions < 30 lines
- [ ] Nesting depth ≤ 2 levels
- [ ] Updated documentation if needed
- [ ] Added TODO comments for hacks: `# TODO(name, date)`
