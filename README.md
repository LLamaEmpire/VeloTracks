# VeloTracks

Python song analytics tool.

## Project Structure

```
VeloTracks/
├── Documentation/          # Architecture and technical docs
├── work/
│   ├── decisions/         # Architecture decision records
│   └── plans/            # Feature implementation plans
├── data/                 # Data files (gitignored)
├── src/                  # Source code (create as needed)
├── tests/                # Test files (create as needed)
├── .env.example          # Environment variables template
├── .gitignore           # Git ignore patterns
├── requirements.txt     # Python dependencies
└── README.md           # This file
```

## Setup

1. **Create virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment:**
   ```bash
   cp .env.example .env
   # Edit .env with your actual values
   ```

## Development Workflow

1. Create feature specs in `work/plans/`
2. Document architecture decisions in `work/decisions/`
3. Implement features with tests
4. Update documentation as needed

## Next Steps

- [ ] Define project specifications in `work/plans/`
- [ ] Set up initial architecture documentation
- [ ] Implement core analytics features
