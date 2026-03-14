# RLSim Academy: Implementation Guide

## Quick Start: Set Up in 30 Minutes

### Step 1: Create Repository (5 minutes)

```bash
# Create new directory
mkdir rlsim-academy
cd rlsim-academy

# Initialize git
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Create initial structure
mkdir -p docs/{getting-started,tutorials,rules-by-country,interactive-tests,reference,assets/{images,scenarios,downloads}}
mkdir -p src/{python,javascript}
mkdir -p scripts config tests/.github/workflows
```

### Step 2: Create Configuration Files (10 minutes)

**mkdocs.yml:**
```yaml
site_name: RLSim Academy
site_description: Interactive Traffic Rules Learning Platform
site_url: https://academy.rlsim.dev
repo_url: https://gitlab.devops.telekom.de/t-cnf-src/tss/rats/rlsim-academy
repo_name: rlsim-academy

theme:
  name: material
  palette:
    - scheme: light
      primary: blue
      accent: orange
    - scheme: dark
      primary: blue
      accent: orange
  features:
    - navigation.instant
    - navigation.tracking
    - navigation.tabs
    - search.suggest
    - search.highlight

plugins:
  - search
  - offline

nav:
  - Home: index.md
  - Getting Started: getting-started/index.md
  - Tutorials: tutorials/index.md
  - Rules by Country: rules-by-country/index.md
  - Interactive Tests: interactive-tests/index.md
  - Reference: reference/index.md
  - FAQ: faq/index.md

markdown_extensions:
  - admonition
  - pymdownx.details
  - pymdownx.superfences
  - tables
  - toc
```

**pyproject.toml:**
```toml
[project]
name = "rlsim-academy"
version = "0.1.0"
description = "Interactive Traffic Rules Learning Platform"
authors = [{name = "Your Name", email = "your.email@example.com"}]

[project.optional-dependencies]
dev = [
    "mkdocs>=1.4.0",
    "mkdocs-material>=9.0.0",
    "pandoc>=2.0",
    "weasyprint>=58.0",
    "markdownlint>=0.30.0",
]

[build-system]
requires = ["setuptools>=65.0"]
build-backend = "setuptools.build_meta"
```

**Makefile:**
```makefile
.PHONY: help install build serve validate clean

help:
	@echo "RLSim Academy Build System"
	@echo "make install    - Install dependencies"
	@echo "make build      - Build web documentation"
	@echo "make serve      - Serve locally (http://localhost:8000)"
	@echo "make validate   - Validate markdown"
	@echo "make clean      - Clean build artifacts"

install:
	pip install -e ".[dev]"

build:
	mkdocs build

serve:
	mkdocs serve

validate:
	markdownlint docs/**/*.md

clean:
	rm -rf site/
```

### Step 3: Create Initial Content (10 minutes)

**docs/index.md:**
```markdown
# RLSim Academy

Welcome to the interactive learning platform for traffic rules and driving education.

## 🎓 Learning Paths

- **[Beginner](tutorials/beginner/)** - Start here if you're new to traffic rules
- **[Intermediate](tutorials/intermediate/)** - Deepen your understanding
- **[Advanced](tutorials/advanced/)** - Master complex scenarios

## 🌍 Rules by Country

Learn traffic rules specific to your region:
- [Europe](rules-by-country/europe/)
- [Asia](rules-by-country/asia/)
- [Oceania](rules-by-country/oceania/)

## 🧪 Interactive Tests

Test your knowledge with interactive scenarios:
- [Public Tests](interactive-tests/public/)
- [Assessments](interactive-tests/assessments/)

## 📚 Resources

- [Glossary](reference/glossary.md)
- [Traffic Signs](reference/traffic-signs.md)
- [FAQ](faq/index.md)

## 📥 Download

- [PDF Manual](assets/downloads/manual-en.pdf)
- [eBook (EPUB)](assets/downloads/manual-en.epub)
- [eBook (Kindle)](assets/downloads/manual-en.mobi)

---

**[Get Started →](getting-started/)**
```

**docs/getting-started/index.md:**
```markdown
# Getting Started

Welcome to RLSim Academy! This guide will help you get started.

## What You'll Learn

- Understanding traffic rules and priority systems
- How to navigate intersections safely
- Regional variations in traffic rules
- Interactive scenarios and simulations

## Learning Paths

### 🟢 Beginner (5 hours)
Perfect if you're new to traffic rules.

1. [What is Traffic Rules?](what-is-traffic-rules.md)
2. [Priority Rules Basics](../tutorials/beginner/02-priority-rules.md)
3. [Intersection Types](../tutorials/beginner/03-intersection-types.md)
4. [First Scenario](../tutorials/beginner/04-first-scenario.md)

### 🟡 Intermediate (10 hours)
For those with basic understanding.

1. [Deadlock Scenarios](../tutorials/intermediate/01-deadlock-scenarios.md)
2. [Special Situations](../tutorials/intermediate/02-special-situations.md)
3. [Regional Variations](../tutorials/intermediate/03-regional-variations.md)

### 🔴 Advanced (15 hours)
For mastering complex scenarios.

1. [Edge Cases](../tutorials/advanced/01-edge-cases.md)
2. [Custom Scenarios](../tutorials/advanced/02-custom-scenarios.md)

## How to Use This Platform

### 📖 Read
Learn concepts through structured tutorials.

### 🧪 Test
Apply knowledge with interactive scenarios.

### 📊 Track
Monitor your progress and understanding.

### 📥 Download
Access content offline (PDF, eBook, PWA).

## Estimated Time

- **Beginner:** 5 hours
- **Intermediate:** 10 hours
- **Advanced:** 15 hours
- **Total:** 30 hours

## Next Steps

[Start with Beginner Path →](../tutorials/beginner/)
```

### Step 4: Set Up GitHub Actions (5 minutes)

**.github/workflows/build-docs.yml:**
```yaml
name: Build Documentation

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      - run: pip install -e ".[dev]"
      - run: make validate
      - run: make build
      - uses: actions/upload-artifact@v3
        with:
          name: site
          path: site/
```

---

## Content Creation Examples

### Example 1: Tutorial Module

**docs/tutorials/beginner/02-priority-rules.md:**
```markdown
# Priority Rules Basics

Learn the fundamental priority rules used in traffic.

## Overview

Priority rules determine which vehicle has the right to proceed first
at an intersection without traffic lights.

## Right-Hand Traffic (RHT)

In right-hand traffic countries, the rule is simple:

**Priority to the Right** (Rechts vor Links)

When two vehicles meet at an unregulated intersection,
the vehicle coming from the right has priority.

### Example

```
        North
          ↑
          │
West ←────┼────→ East
          │
          ↓
        South

If a car comes from the East (right) and another from the North,
the car from the East has priority.
```

### Countries Using RHT

- 🇩🇪 Germany
- 🇫🇷 France
- 🇮🇹 Italy
- 🇪🇸 Spain
- And many more...

## Left-Hand Traffic (LHT)

In left-hand traffic countries:

**Priority to the Left**

The vehicle coming from the left has priority.

### Countries Using LHT

- 🇬🇧 United Kingdom
- 🇯🇵 Japan
- 🇮🇳 India
- 🇦🇺 Australia

## Interactive Scenario

Try this scenario to understand priority rules:

[Load Scenario: Basic Intersection](../../assets/scenarios/scenario-001.json)

## Key Takeaways

- ✅ RHT: Priority to the right
- ✅ LHT: Priority to the left
- ✅ Traffic lights override priority rules
- ✅ Yield signs create explicit priority changes

## Next Steps

[Continue to Intersection Types →](03-intersection-types.md)

## Related

- [Traffic Theory](../../reference/traffic-theory.md)
- [Glossary](../../reference/glossary.md)
```

### Example 2: Scenario File

**docs/assets/scenarios/scenario-001.json:**
```json
{
  "id": "scenario-001",
  "version": "1.0.0",
  "title": "Basic Intersection - Right Priority",
  "description": "Learn the 'Right before Left' rule at a basic intersection",
  "difficulty": "beginner",
  "duration_minutes": 5,
  "learning_objectives": [
    "Understand the 'Right before Left' priority rule",
    "Identify priority situations",
    "Predict vehicle behavior"
  ],
  "metadata": {
    "country": "Germany",
    "rule_type": "right-priority",
    "tags": ["priority", "intersection", "beginner"]
  },
  "simulation": {
    "duration": 30,
    "speed": 1.0,
    "vehicles": [
      {
        "id": "car-1",
        "type": "car",
        "direction": "north",
        "speed": 5,
        "position": [100, 200],
        "color": "#FF0000",
        "label": "Car 1 (from North)"
      },
      {
        "id": "car-2",
        "type": "car",
        "direction": "east",
        "speed": 5,
        "position": [200, 100],
        "color": "#0000FF",
        "label": "Car 2 (from East)"
      }
    ],
    "rules": ["right-priority"],
    "intersection_type": "unregulated"
  },
  "test_cases": [
    {
      "name": "Vehicle from right has priority",
      "description": "Car from east (right) should have priority",
      "assertion": "car-1.velocity == 0 && car-2.velocity > 0",
      "expected_outcome": "Car 1 yields to Car 2"
    }
  ],
  "questions": [
    {
      "id": "q1",
      "type": "multiple-choice",
      "question": "Which vehicle has priority?",
      "options": [
        "Car from north",
        "Car from east",
        "Both have equal priority"
      ],
      "correct_answer": 1,
      "explanation": "The car from the right (east) has priority in RHT countries"
    },
    {
      "id": "q2",
      "type": "true-false",
      "question": "In right-hand traffic, priority goes to the vehicle on the left.",
      "correct_answer": false,
      "explanation": "In RHT, priority goes to the vehicle on the RIGHT."
    }
  ]
}
```

### Example 3: Country-Specific Rules

**docs/rules-by-country/europe/germany.md:**
```markdown
# 🇩🇪 Germany - Traffic Rules

## Overview

Germany uses **Right-Hand Traffic (RHT)** with the priority rule
**Rechts vor Links** (Right before Left).

## Official Resources

- [StVO (Straßenverkehrsordnung)](https://www.gesetze-im-internet.de/stvo/)
- [ADAC - German Motoring Association](https://www.adac.de/)

## Priority Rules

### Right Before Left (Rechts vor Links)

At unregulated intersections, the vehicle from the right has priority.

```
        North
          ↑
          │
West ←────┼────→ East (Priority)
          │
          ↓
        South
```

### Traffic Lights

Traffic lights override all priority rules.

### Yield Signs

Yield signs (Vorfahrt gewähren) create explicit priority changes.

## Speed Limits

- **Urban areas:** 50 km/h
- **Rural roads:** 100 km/h
- **Highways:** 130 km/h (recommended)

## Road Signs

### Priority Signs

- 🔺 Yield sign (Vorfahrt gewähren)
- ⬜ Priority road (Vorfahrtstraße)
- ⬛ End of priority road

## Special Rules

### Roundabouts

In German roundabouts, vehicles **inside** have priority over entering vehicles.

### Trams

Trams have special priority and must not be blocked.

### Emergency Vehicles

Emergency vehicles override all rules.

## Interactive Scenarios

- [Scenario 1: Basic Intersection](../../assets/scenarios/scenario-001.json)
- [Scenario 2: Roundabout](../../assets/scenarios/scenario-002.json)
- [Scenario 3: Traffic Lights](../../assets/scenarios/scenario-003.json)

## Key Takeaways

- ✅ Right-hand traffic
- ✅ Priority to the right at unregulated intersections
- ✅ Traffic lights override priority
- ✅ Trams have special priority
- ✅ Speed limits vary by road type

## Next Steps

[Test Your Knowledge →](../../interactive-tests/public/beginner-scenarios.md)
```

---

## Build & Deploy

### Local Development

```bash
# Install dependencies
make install

# Start development server
make serve

# Open browser
open http://localhost:8000
```

### Build All Formats

```bash
# Build web documentation
mkdocs build

# Generate PDF (requires pandoc + weasyprint)
pandoc docs/**/*.md -o manual.pdf \
  --pdf-engine=xelatex \
  --toc \
  --number-sections

# Generate EPUB (requires pandoc)
pandoc docs/**/*.md -o manual.epub \
  --toc \
  --epub-metadata=metadata.xml

# Generate Kindle format (requires calibre)
ebook-convert manual.epub manual.mobi \
  --output-profile=kindle_paperwhite
```

### Deploy to Netlify

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod --dir=site
```

---

## File Checklist

### Essential Files
- [ ] `mkdocs.yml` - Web configuration
- [ ] `pyproject.toml` - Python dependencies
- [ ] `Makefile` - Build automation
- [ ] `.github/workflows/build-docs.yml` - CI/CD
- [ ] `docs/index.md` - Homepage
- [ ] `docs/getting-started/index.md` - Getting started

### Content Files
- [ ] `docs/tutorials/beginner/` - Beginner tutorials
- [ ] `docs/tutorials/intermediate/` - Intermediate tutorials
- [ ] `docs/tutorials/advanced/` - Advanced tutorials
- [ ] `docs/rules-by-country/` - Country-specific rules
- [ ] `docs/interactive-tests/` - Test scenarios
- [ ] `docs/reference/` - Reference materials

### Asset Files
- [ ] `docs/assets/images/` - Images and diagrams
- [ ] `docs/assets/scenarios/` - JSON scenario files
- [ ] `docs/assets/downloads/` - PDF, EPUB, MOBI files

---

## Next Steps

1. **Create repository** on GitLab
2. **Copy this structure** to your local machine
3. **Install dependencies:** `make install`
4. **Start development:** `make serve`
5. **Create content** following the examples above
6. **Deploy to Netlify** when ready
7. **Link from RLSim** README

---

## Useful Commands

```bash
# Validate markdown
make validate

# Build documentation
make build

# Serve locally
make serve

# Clean build artifacts
make clean

# Generate PDF
pandoc docs/**/*.md -o manual.pdf --pdf-engine=xelatex --toc

# Generate EPUB
pandoc docs/**/*.md -o manual.epub --toc

# Deploy to Netlify
netlify deploy --prod --dir=site
```

---

## Resources

- [MkDocs Documentation](https://www.mkdocs.org/)
- [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)
- [Pandoc Documentation](https://pandoc.org/)
- [Weasyprint Documentation](https://weasyprint.org/)
- [Netlify Documentation](https://docs.netlify.com/)

---

**You're ready to start building RLSim Academy!**
