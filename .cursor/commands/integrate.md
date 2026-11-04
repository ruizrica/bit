---
description: "Welcome! This command analyzes your existing codebase and automatically generates Context-OS product documentation, enabling instant adoption without manual product planning."
argument-hint: "[optional context]"
---

# Integrate: Auto-Generate Product Docs from Existing Codebase

Welcome! This command analyzes your existing codebase and automatically generates Context-OS product documentation, enabling instant adoption without manual product planning.

**What this command does:**
1. Analyzes your codebase to discover features, architecture, and tech stack
2. Auto-generates product documentation (mission, roadmap, tech-stack)
3. Creates integration guides for your next steps with Context-OS

This is perfect for established projects that want to adopt Context-OS without starting from scratch.

---


---

# PHASE 0: Integrate Intro

# Phase 0: Integration Path for Existing Codebases

## What is the Integrate Command?

The **integrate** command is Context OS's specialized workflow for **existing codebases**. Unlike starting a fresh project where you plan features first, integrate works backwards from your existing code.

## Why This Path is Different

**For NEW projects**, you typically:
1. Define product vision and roadmap
2. Create specs for features
3. Implement features
4. Build incrementally

**For EXISTING projects** (this path), you:
1. Already have working code
2. Need to document what exists
3. Want to adopt Context OS workflows without rewriting
4. Need product context extracted from implementation

## What to Expect

This integrate workflow will:

1. **Analyze Your Codebase** (Phase 1)
   - Discover existing features and functionality
   - Map out your technology stack
   - Understand your architecture patterns
   - Identify key user flows

2. **Generate Product Documentation** (Phase 2)
   - Auto-create mission statement from your code's purpose
   - Build feature roadmap from discovered functionality
   - Document tech stack decisions
   - Create feature mapping for Context OS

3. **Validate & Confirm** (Phase 3)
   - Review generated docs with you
   - Correct any AI misinterpretations
   - Validate accuracy of discovered features
   - Finalize integration guide for next steps

## Setting Expectations

**What integrate WILL do:**
- Extract and document existing functionality
- Map features to Context OS workflows
- Create validated product documentation
- Provide clear next steps for using Context OS

**What integrate WON'T do:**
- Change your code or architecture
- Require you to rewrite anything
- Force Context OS patterns on existing code
- Make assumptions without validation

## Ready to Begin?

The next phases will guide you through analyzing your codebase and generating Context OS documentation. All generated content will be validated with you before finalization.

Let's start by analyzing what you've built!

# PHASE 1: Analyze Codebase

# Phase 1: Analyze Existing Codebase

# Workflow: Analyze Existing Codebase

This workflow guides agents through systematic analysis of an existing codebase to extract product context for Context-OS integration.

---

## Objective

Analyze an existing project's codebase to discover:
- Main features and functionality
- Architecture patterns and organization
- Technology stack and dependencies
- Naming conventions and coding patterns
- Entry points and module structure

This analysis will be used to auto-generate Context-OS product documentation.

---

## Analysis Dimensions

### 1. Architecture & Features Analysis

**Goal:** Understand project structure, main features, and how code is organized.

**Search Strategies:**

**Find Entry Points:**
```bash
# Common entry point patterns
find . -name "main.*" -o -name "index.*" -o -name "app.*" -o -name "server.*" 2>/dev/null | head -20

# Framework-specific entry points
find . -name "routes.*" -o -name "controllers/" -o -name "views/" 2>/dev/null
```

**Discover Routes/Endpoints:**
```bash
# Search for route definitions
grep -r "router\.\(get\|post\|put\|delete\|patch\)" --include="*.{js,ts,py,rb,go}" . 2>/dev/null | head -30

# API endpoints
grep -r "@\(Get\|Post\|Put\|Delete\|Patch\).*Mapping\|@app\.route\|Route\(" --include="*.{java,py,cs,ts,js}" . 2>/dev/null | head -30
```

**Map Folder Structure:**
```bash
# Get high-level directory structure
ls -la src/ app/ lib/ 2>/dev/null
tree -d -L 2 src/ app/ lib/ 2>/dev/null || find src/ app/ lib/ -type d -maxdepth 2 2>/dev/null
```

**Identify Main Features:**
```bash
# Look for feature directories
find . -type d -name "features" -o -name "modules" -o -name "components" 2>/dev/null
ls -la src/features/ src/modules/ app/features/ 2>/dev/null

# Look for model/entity definitions
find . -name "*model*" -o -name "*entity*" -o -name "*schema*" | grep -E "\.(js|ts|py|rb|go|java)$" | head -20
```

**Expected Output Format:**
```json
{
  "entry_points": [
    {"file": "src/main.ts", "purpose": "Application entry point"},
    {"file": "src/app.module.ts", "purpose": "Root module"}
  ],
  "discovered_features": [
    {
      "name": "User Authentication",
      "files": ["src/auth/", "src/users/"],
      "routes": ["/api/auth/login", "/api/auth/register"],
      "description": "JWT-based user authentication system"
    }
  ],
  "architecture_patterns": [
    "MVC pattern with controllers, services, models",
    "Feature-based folder organization",
    "Dependency injection via decorators"
  ],
  "folder_structure": {
    "src/auth/": "Authentication feature module",
    "src/users/": "User management",
    "src/database/": "Database configuration and migrations"
  }
}
```

---

### 2. Tech Stack & Patterns Analysis

**Goal:** Detect technologies, frameworks, libraries, and coding patterns used.

**Detect Dependencies:**
```bash
# Node.js/TypeScript
cat package.json 2>/dev/null | grep -A 50 "dependencies"

# Python
cat requirements.txt setup.py Pipfile 2>/dev/null

# Go
cat go.mod 2>/dev/null

# Ruby
cat Gemfile 2>/dev/null

# Java/Kotlin
cat pom.xml build.gradle 2>/dev/null
```

**Identify Framework:**
```bash
# Search for framework imports
grep -r "from '@nestjs" --include="*.ts" . 2>/dev/null | head -5
grep -r "from 'express'" --include="*.js" . 2>/dev/null | head -5
grep -r "from flask import\|import flask" --include="*.py" . 2>/dev/null | head -5
grep -r "gem 'rails'" Gemfile 2>/dev/null
grep -r "import.*gin\|fiber\|echo" --include="*.go" . 2>/dev/null | head -5
```

**Detect Database:**
```bash
# ORM/Database library detection
grep -r "typeorm\|sequelize\|prisma\|mongoose" package.json 2>/dev/null
grep -r "sqlalchemy\|django.db" --include="*.py" . 2>/dev/null | head -5
grep -r "gorm\|sqlx" --include="*.go" . 2>/dev/null | head -5

# Database configuration files
find . -name "*database*" -o -name "*db.config*" -o -name "ormconfig*" 2>/dev/null
```

**Find Testing Framework:**
```bash
# Test framework detection
grep -r "jest\|mocha\|vitest\|jasmine" package.json 2>/dev/null
grep -r "pytest\|unittest" requirements.txt setup.py 2>/dev/null
grep -r "rspec\|minitest" Gemfile 2>/dev/null

# Test files
find . -name "*.test.*" -o -name "*.spec.*" -o -path "*/tests/*" -o -path "*/__tests__/*" 2>/dev/null | head -10
```

**Identify Naming Conventions:**
```bash
# File naming patterns
find src/ app/ -name "*.controller.*" -o -name "*.service.*" -o -name "*.repository.*" 2>/dev/null | head -10

# Class/function naming (sample files)
grep -h "class \|function \|def \|func " src/**/*.{ts,js,py,go} 2>/dev/null | head -20
```

**Expected Output Format:**
```json
{
  "tech_stack": {
    "language": "TypeScript",
    "runtime": "Node.js 18+",
    "framework": "NestJS",
    "frontend": "React with Next.js",
    "database": "PostgreSQL with TypeORM",
    "testing": "Jest",
    "package_manager": "npm"
  },
  "dependencies": [
    {"name": "@nestjs/core", "version": "^10.0.0", "purpose": "Backend framework"},
    {"name": "typeorm", "version": "^0.3.17", "purpose": "ORM for database"}
  ],
  "coding_patterns": [
    "Dependency injection via @Injectable decorators",
    "DTOs for request/response validation",
    "Service layer pattern for business logic",
    "Repository pattern for data access"
  ],
  "naming_conventions": {
    "files": "kebab-case for files, e.g., user.controller.ts",
    "classes": "PascalCase, e.g., UserController",
    "functions": "camelCase, e.g., findUserById()"
  }
}
```

---

## Parallel Agent Coordination

When using 2 agents for analysis:

**Agent 1 Responsibility:**
- Architecture & Features Analysis (Section 1)
- Focus on: entry points, routes, features, folder structure, architecture patterns

**Agent 2 Responsibility:**
- Tech Stack & Patterns Analysis (Section 2)
- Focus on: dependencies, framework, database, testing, naming conventions, coding patterns

**Aggregation Steps:**
1. Wait for both agents to complete
2. Merge JSON outputs into single comprehensive analysis
3. Resolve any conflicts (prefer Agent 2 for tech stack, Agent 1 for features)
4. Save consolidated JSON to `context-os/integration/codebase-analysis.json`

---

## Output Requirements

**File Location:** `context-os/integration/codebase-analysis.json`

**Complete Structure:**
```json
{
  "analysis_timestamp": "2025-01-15T10:30:00Z",
  "project_name": "[Detected from package.json or repository]",

  "entry_points": [],
  "discovered_features": [],
  "architecture_patterns": [],
  "folder_structure": {},

  "tech_stack": {},
  "dependencies": [],
  "coding_patterns": [],
  "naming_conventions": {},

  "confidence": {
    "features": "high|medium|low",
    "tech_stack": "high|medium|low",
    "notes": "Any caveats or areas needing manual review"
  }
}
```

---

## Error Handling

If analysis fails or produces incomplete results:
- Mark confidence as "low" for affected sections
- Include TODO placeholders in output
- Note specific areas that need manual review
- Proceed with partial analysis rather than failing completely

---

## Success Criteria

- ✅ Entry points identified
- ✅ At least 3 main features discovered
- ✅ Tech stack detected (language, framework, database)
- ✅ Architecture patterns documented
- ✅ Output saved to JSON file
- ✅ Confidence levels assigned


---

## Implementation: Parallel Analysis with 2 Agents

We'll use 2 Haiku agents to analyze the codebase in parallel for speed and cost efficiency:
- **Agent 1:** Architecture & Features Analysis
- **Agent 2:** Tech Stack & Patterns Analysis

### Agent 1: Architecture & Features Analysis

Launch the first Haiku agent to discover features, entry points, and architecture:

**Use the Task tool with:**
```
subagent_type: "Explore"
model: "haiku"
description: "Analyze codebase architecture and features"
prompt: |
  Analyze this codebase to discover its architecture and features.

  **Your Tasks:**
  1. Find entry points (main.*, index.*, app.*, server.*)
  2. Discover routes and API endpoints
  3. Map folder structure and organization
  4. Identify main features from code
  5. Document architecture patterns

  **Search Commands to Use:**

  # Entry points
  find . -name "main.*" -o -name "index.*" -o -name "app.*" -o -name "server.*" | head -20

  # Routes/endpoints
  grep -r "router\.\(get\|post\|put\|delete\)" --include="*.{js,ts,py,rb,go}" . | head -30
  grep -r "@\(Get\|Post\|Put\|Delete\).*Mapping\|@app\.route" --include="*.{java,py,ts,js}" . | head -30

  # Folder structure
  ls -la src/ app/ lib/ 2>/dev/null
  find src/ app/ lib/ -type d -maxdepth 2 2>/dev/null

  # Features
  find . -type d -name "features" -o -name "modules" -o -name "components" 2>/dev/null
  find . -name "*model*" -o -name "*entity*" -o -name "*schema*" | grep -E "\.(js|ts|py|rb|go|java)$" | head -20

  **Return this JSON structure:**
  {
    "entry_points": [
      {"file": "path/to/file", "purpose": "description"}
    ],
    "discovered_features": [
      {
        "name": "Feature Name",
        "files": ["file1", "file2"],
        "routes": ["/api/endpoint"],
        "description": "What this feature does"
      }
    ],
    "architecture_patterns": [
      "Pattern description"
    ],
    "folder_structure": {
      "path/": "purpose"
    }
  }
```

### Agent 2: Tech Stack & Patterns Analysis

Launch the second Haiku agent to detect technologies and coding patterns:

**Use the Task tool with:**
```
subagent_type: "Explore"
model: "haiku"
description: "Analyze tech stack and coding patterns"
prompt: |
  Analyze this codebase to detect the technology stack and coding patterns.

  **Your Tasks:**
  1. Detect dependencies from package files
  2. Identify framework being used
  3. Find database and ORM
  4. Identify testing framework
  5. Document naming conventions and coding patterns

  **Search Commands to Use:**

  # Dependencies
  cat package.json 2>/dev/null | grep -A 50 "dependencies"
  cat requirements.txt setup.py Pipfile 2>/dev/null
  cat go.mod Gemfile pom.xml build.gradle 2>/dev/null

  # Framework detection
  grep -r "from '@nestjs" --include="*.ts" . | head -5
  grep -r "from 'express'" --include="*.js" . | head -5
  grep -r "from flask import" --include="*.py" . | head -5
  grep -r "gem 'rails'" Gemfile 2>/dev/null

  # Database/ORM
  grep -r "typeorm\|sequelize\|prisma\|mongoose" package.json 2>/dev/null
  grep -r "sqlalchemy\|django.db" --include="*.py" . | head -5
  find . -name "*database*" -o -name "*db.config*" -o -name "ormconfig*" | head -10

  # Testing
  grep -r "jest\|mocha\|vitest" package.json 2>/dev/null
  grep -r "pytest\|unittest" requirements.txt setup.py 2>/dev/null
  find . -name "*.test.*" -o -name "*.spec.*" | head -10

  # Naming conventions
  find src/ app/ -name "*.controller.*" -o -name "*.service.*" | head -10

  **Return this JSON structure:**
  {
    "tech_stack": {
      "language": "detected language",
      "runtime": "runtime version",
      "framework": "framework name",
      "frontend": "frontend framework or TODO",
      "database": "database type",
      "testing": "test framework",
      "package_manager": "npm/pip/go mod/etc"
    },
    "dependencies": [
      {
        "name": "dependency-name",
        "version": "version",
        "purpose": "what it's used for"
      }
    ],
    "coding_patterns": [
      "Pattern description"
    ],
    "naming_conventions": {
      "files": "convention description",
      "classes": "convention description",
      "functions": "convention description"
    }
  }
```

---

## Step 3: Aggregate Results

Once both agents complete:

1. **Parse both JSON responses**
2. **Merge into comprehensive analysis:**

```json
{
  "analysis_timestamp": "[current ISO timestamp]",
  "project_name": "[from package.json or directory name]",

  "entry_points": "[from Agent 1]",
  "discovered_features": "[from Agent 1]",
  "architecture_patterns": "[from Agent 1]",
  "folder_structure": "[from Agent 1]",

  "tech_stack": "[from Agent 2]",
  "dependencies": "[from Agent 2]",
  "coding_patterns": "[from Agent 2]",
  "naming_conventions": "[from Agent 2]",

  "confidence": {
    "features": "high|medium|low",
    "tech_stack": "high|medium|low",
    "notes": "Any caveats or manual review needed"
  }
}
```

3. **Create output directory:**

```bash
mkdir -p context-os/integration
```

4. **Save aggregated analysis:**

```bash
# Write JSON to file
cat > context-os/integration/codebase-analysis.json << 'EOF'
[aggregated JSON content]
EOF
```

---

## Step 4: Validate Output

Verify the analysis file was created successfully:

```bash
ls -la context-os/integration/codebase-analysis.json
cat context-os/integration/codebase-analysis.json | head -20
```

---

## Error Handling

If either agent fails or produces incomplete results:
1. Mark confidence as "low" for affected sections
2. Include TODO placeholders in the JSON
3. Add notes about what needs manual review
4. Proceed with partial analysis rather than failing

**Example partial result:**
```json
{
  "discovered_features": [],
  "confidence": {
    "features": "low",
    "notes": "Could not detect features automatically. Manual review required."
  }
}
```

---

## Success Indicators

- ✅ Both agents completed successfully
- ✅ JSON responses merged without conflicts
- ✅ `context-os/integration/codebase-analysis.json` file exists
- ✅ File contains valid JSON
- ✅ At least 1 feature discovered OR confidence marked as low
- ✅ Tech stack detected OR marked as TODO

---

**Next:** Proceed to Phase 2 to generate product documentation from this analysis.

# PHASE 2: Generate Product Docs

# Phase 2: Generate Product Documentation

# Workflow: Generate Product Context from Codebase Analysis

This workflow guides agents through creating Context-OS product documentation from codebase analysis results.

---

## Objective

Transform codebase analysis data into Context-OS product documentation:
- `context-os/product/mission.md` - Product vision and goals
- `context-os/product/roadmap.md` - Feature roadmap
- `context-os/product/tech-stack.md` - Technology decisions
- `context-os/integration/integration-guide.md` - Next steps for Context-OS adoption
- `context-os/integration/feature-map.md` - Existing features mapped to potential specs

---

## Prerequisites

**Required Input:** `context-os/integration/codebase-analysis.json`

This file should contain:
- discovered_features
- tech_stack
- architecture_patterns
- folder_structure
- dependencies

---

## Step 1: Create Product Directory

```bash
mkdir -p context-os/product
mkdir -p context-os/integration
```

---

## Step 2: Generate mission.md

**Template Structure:**
```markdown
# Product Mission: [Project Name]

## Goal

[1-2 sentences describing the core objective based on discovered features]

## Target Users

[Infer from feature analysis - who would use these features?]

## Core Problems We Solve

[List 3-5 problems based on feature functionality]

## Success Metrics

TODO: Define measurable success criteria
- [ ] Metric 1: [to be defined]
- [ ] Metric 2: [to be defined]
- [ ] Metric 3: [to be defined]
```

**Generation Logic:**

1. **Extract Goal from Features:**
   - Analyze discovered_features names and descriptions
   - Identify common theme (e.g., "e-commerce platform", "task management system")
   - Write concise goal statement

2. **Infer Target Users:**
   - Look for auth features → "authenticated users"
   - Look for admin features → "administrators and end users"
   - Look for API features → "developers integrating via API"
   - Look for dashboard → "business users needing insights"

3. **Derive Core Problems:**
   - For each major feature category, state the problem it solves
   - Example: "User Authentication" → "Users need secure access to their accounts"
   - Example: "Payment Processing" → "Business needs to accept online payments"

4. **Success Metrics:**
   - Leave as TODO placeholders for manual definition
   - Suggest metrics based on features if possible

**Example:**
```markdown
# Product Mission: TaskFlow

## Goal

TaskFlow is a collaborative task management platform that helps teams organize, track, and complete projects efficiently with real-time updates and intelligent prioritization.

## Target Users

- **Project Managers:** Need to oversee multiple projects and team workloads
- **Team Members:** Need to track their assigned tasks and collaborate
- **Stakeholders:** Need visibility into project progress

## Core Problems We Solve

- Teams struggle to coordinate tasks across multiple projects
- Manual priority management leads to missed deadlines
- Lack of real-time updates causes communication overhead
- Difficulty tracking who's working on what
- Project status is unclear to stakeholders

## Success Metrics

TODO: Define measurable success criteria
- [ ] User adoption rate
- [ ] Task completion velocity
- [ ] Collaboration frequency
- [ ] Time saved vs manual tracking
```

---

## Step 3: Generate roadmap.md

**Template Structure:**
```markdown
# Product Roadmap: [Project Name]

## Current State

### Completed Features
[Features from codebase analysis marked as implemented]

### In Progress
[Features with TODO markers or incomplete implementations]

## Planned Features

### Phase 1: Foundation (Current)
**Status:** Completed

[List existing core features]

### Phase 2: Enhancement
**Status:** Planned

TODO: Define next phase features based on:
- Identified technical debt
- Missing capabilities
- User requests

### Phase 3: Expansion
**Status:** Future

TODO: Define future expansion areas
```

**Generation Logic:**

1. **Completed Features:**
   - List all discovered_features from analysis
   - Mark each as "Completed" with current date
   - Group by category (Authentication, Core Features, UI, etc.)

2. **In Progress:**
   - Search analysis for TODO/FIXME markers
   - List incomplete implementations
   - Note missing tests or documentation

3. **Planned Features:**
   - Create Phase 1 with all existing features (mark completed)
   - Create Phase 2 with TODO placeholders for enhancements
   - Create Phase 3 for future expansion

**Example:**
```markdown
# Product Roadmap: TaskFlow

## Current State

### Completed Features
- User authentication and authorization (JWT-based)
- Project creation and management
- Task creation, assignment, and tracking
- Real-time updates via WebSocket
- Dashboard with project overview

### In Progress
- Email notifications (partially implemented)
- Advanced filtering (TODO in task list)

## Planned Features

### Phase 1: Foundation (Current)
**Status:** Completed (2025-01-15)

- ✅ User Authentication - JWT-based login/registration
- ✅ Project Management - CRUD operations for projects
- ✅ Task Management - Create, assign, update tasks
- ✅ Real-time Updates - WebSocket integration
- ✅ Dashboard - Project overview and metrics

### Phase 2: Enhancement
**Status:** Planned

TODO: Define Phase 2 features
- [ ] Email notification system (complete implementation)
- [ ] Advanced task filtering and search
- [ ] File attachments to tasks
- [ ] Activity timeline

### Phase 3: Expansion
**Status:** Future

TODO: Define Phase 3 features
- [ ] Mobile applications
- [ ] Third-party integrations (Slack, GitHub)
- [ ] AI-powered task prioritization
```

---

## Step 4: Generate tech-stack.md

**Template Structure:**
```markdown
# Technology Stack: [Project Name]

## Core Technologies

### Language & Runtime
- **Language:** [From tech_stack.language]
- **Runtime:** [From tech_stack.runtime]
- **Package Manager:** [From tech_stack.package_manager]

### Framework
**Backend:** [From tech_stack.framework]

**Frontend:** [From tech_stack.frontend or TODO]

## Database & Storage

**Primary Database:** [From tech_stack.database]

**ORM/Query Builder:** [From dependencies]

**Caching:** [From dependencies or TODO]

## Testing & Quality

**Test Framework:** [From tech_stack.testing]

**Linting:** [From dependencies or TODO]

**Code Coverage:** [TODO or detected tool]

## Deployment & Infrastructure

**Hosting:** TODO: Document hosting platform

**CI/CD:** TODO: Document CI/CD pipeline

**Monitoring:** TODO: Document monitoring tools

## Third-Party Services

[List from dependencies analysis]

## Other Tools & Libraries

[List significant dependencies]
```

**Generation Logic:**

1. **Extract from tech_stack:** Direct mapping from analysis
2. **Extract from dependencies:** Parse dependency list for major libraries
3. **Leave TODOs:** For infrastructure/deployment (not in code)
4. **Group by category:** Match existing tech-stack.md structure

---

## Step 5: Generate integration-guide.md

**Template:**
```markdown
# Context-OS Integration Guide: [Project Name]

## ✅ Integration Complete

Context-OS product documentation has been automatically generated from your existing codebase!

## 📁 Generated Files

- `context-os/product/mission.md` - Product vision and goals
- `context-os/product/roadmap.md` - Feature roadmap
- `context-os/product/tech-stack.md` - Technology stack
- `context-os/integration/feature-map.md` - Feature-to-spec mapping

## 🚀 Next Steps

### 1. Review Generated Documentation

Review the auto-generated product documents and refine as needed:
- Update mission statement with business context
- Add success metrics to mission.md
- Define Phase 2 and Phase 3 roadmap items
- Fill in deployment/infrastructure TODOs in tech-stack.md

### 2. Create Specs for New Features

Use Context-OS workflows to add new features:

```bash
# Shape a new feature spec
/shape-spec

# Write detailed spec
/write-spec

# Create implementation tasks
/create-tasks
```

### 3. Formalize Existing Features (Optional)

If you want to document existing features as specs for reference:

```bash
# Create spec for existing feature
/write-spec
# Choose an existing feature from feature-map.md
# Mark it as "documentation only" (already implemented)
```

### 4. Set Up Standards (Recommended)

Create coding standards files to ensure consistency:
- Edit `context-os/standards/global/coding-style.md`
- Edit `context-os/standards/global/tech-stack.md` (pre-filled from detection)
- Add framework-specific standards in `context-os/standards/backend/` or `context-os/standards/frontend/`

## 📋 Feature Map

See `context-os/integration/feature-map.md` for a mapping of existing features to potential spec names.

## 🆘 Need Help?

- Review Context-OS documentation for workflow details
- Run `/plan-product` if you need to restructure product docs
- Use `/shape-spec` for rapid new feature planning
```

---

## Step 6: Generate feature-map.md

**Template:**
```markdown
# Feature Map: Existing Features → Potential Specs

This document maps your existing implemented features to potential Context-OS spec names for reference or formalization.

## Existing Features

[For each feature from codebase analysis:]

### [Feature Name]
**Status:** Implemented
**Files:** [List primary files]
**Routes/Endpoints:** [If applicable]
**Potential Spec Name:** `YYYY-MM-DD-kebab-case-feature-name`

**Description:** [Brief description of functionality]

**Formalization Options:**
- **Document Only:** Create spec for reference (already implemented)
- **Enhance:** Create spec to add new capabilities to existing feature
- **Refactor:** Create spec to improve or modernize implementation

---

[Repeat for all features]

## Quick Reference

| Feature | Status | Spec Name Suggestion |
|---------|--------|---------------------|
| [Feature 1] | Implemented | 2025-01-15-feature-1 |
| [Feature 2] | Implemented | 2025-01-15-feature-2 |
```

**Generation Logic:**

1. **For each discovered_feature:**
   - Use feature name as title
   - List associated files from folder_structure
   - Extract routes if available
   - Generate suggested spec name (date + kebab-case)
   - Write brief description

2. **Create quick reference table:**
   - All features in table format
   - Include suggested spec naming

---

## Success Criteria

All 5 files should be created:
- ✅ `context-os/product/mission.md`
- ✅ `context-os/product/roadmap.md`
- ✅ `context-os/product/tech-stack.md`
- ✅ `context-os/integration/integration-guide.md`
- ✅ `context-os/integration/feature-map.md`

Each file should:
- Follow template structure
- Include data from codebase analysis
- Mark TODOs for manual refinement
- Be valid markdown

---

## Error Handling

If codebase analysis is incomplete:
- Use placeholder text with TODO markers
- Note confidence level from analysis
- Suggest manual review areas
- Include minimal viable content rather than failing


---

## Step 1: Read Codebase Analysis

Load the analysis results from Phase 1:

```bash
# Verify file exists
ls -la context-os/integration/codebase-analysis.json

# Read analysis
cat context-os/integration/codebase-analysis.json
```

Parse the JSON to extract:
- `discovered_features`
- `tech_stack`
- `architecture_patterns`
- `dependencies`
- `folder_structure`
- `confidence` levels

---

## Step 2: Create Product Directory

```bash
mkdir -p context-os/product
```

---

## Step 3: Generate mission.md

**Extract data from analysis:**
- Features list → Core product goal
- Architecture patterns → Target users inference
- Feature descriptions → Core problems solved

**Create the file:**

```bash
cat > context-os/product/mission.md << 'EOF'
# Product Mission: [Project Name]

## Goal

[Write 1-2 sentences describing the core objective based on discovered features]

Example: "[ProjectName] is a [type of application] that helps [target users] [main action] with [key features like feature1, feature2, and feature3].

## Target Users

[Infer from features - who would use these capabilities?]

- **[User Type 1]:** [What they need]
- **[User Type 2]:** [What they need]

## Core Problems We Solve

[For each major feature category, state the problem it solves]

- [Problem 1 based on Feature Category A]
- [Problem 2 based on Feature Category B]
- [Problem 3 based on Feature Category C]

## Success Metrics

TODO: Define measurable success criteria
- [ ] [Suggested metric 1]
- [ ] [Suggested metric 2]
- [ ] [Suggested metric 3]
EOF
```

**Populate with actual data from analysis.**

---

## Step 4: Generate roadmap.md

**Extract data from analysis:**
- `discovered_features` → Completed features in Phase 1
- Search code for TODO/FIXME → In Progress items
- Use confidence notes → Planned features

**Create the file:**

```bash
cat > context-os/product/roadmap.md << 'EOF'
# Product Roadmap: [Project Name]

## Current State

### Completed Features
[List all discovered features with completion date]

- ✅ [Feature 1] - [Brief description]
- ✅ [Feature 2] - [Brief description]
- ✅ [Feature 3] - [Brief description]

### In Progress
[Features with TODO markers or incomplete implementations]

TODO: Review codebase for incomplete features
- [ ] [Feature with TODOs]

## Planned Features

### Phase 1: Foundation (Current)
**Status:** Completed ([Current Date])

**Features Implemented:**
[List all discovered_features grouped by category]

**Authentication & Security:**
- ✅ [Auth feature if found]

**Core Functionality:**
- ✅ [Main features]

**Infrastructure:**
- ✅ [Database, API, deployment features if found]

### Phase 2: Enhancement
**Status:** Planned

TODO: Define Phase 2 features based on:
- Technical debt identified
- Missing capabilities in current features
- Common patterns that could be extended

Suggested enhancements:
- [ ] [Enhancement 1]
- [ ] [Enhancement 2]

### Phase 3: Expansion
**Status:** Future

TODO: Define Phase 3 future expansion
- [ ] [Future capability 1]
- [ ] [Future capability 2]
EOF
```

---

## Step 5: Generate tech-stack.md

**Extract from analysis:**
- `tech_stack` object → Direct mappings
- `dependencies` array → Libraries list

**Create the file:**

```bash
cat > context-os/product/tech-stack.md << 'EOF'
# Technology Stack: [Project Name]

## Core Technologies

### Language & Runtime
- **Language:** [From tech_stack.language]
- **Runtime:** [From tech_stack.runtime]
- **Package Manager:** [From tech_stack.package_manager]

### Framework
**Backend:** [From tech_stack.framework]

**Frontend:** [From tech_stack.frontend or "TODO: Document frontend framework"]

## Database & Storage

**Primary Database:** [From tech_stack.database]

**ORM/Query Builder:** [From dependencies or tech_stack]

**Caching:** [From dependencies or "TODO: Document caching strategy"]

## Testing & Quality

**Test Framework:** [From tech_stack.testing]

**Linting:** [From dependencies or "TODO: Document linting tools"]

**Code Coverage:** [From dependencies or "TODO: Document coverage tools"]

## Deployment & Infrastructure

**Hosting:** TODO: Document hosting platform

**CI/CD:** TODO: Document CI/CD pipeline

**Monitoring:** TODO: Document monitoring and logging

## Third-Party Services

[List significant third-party integrations from dependencies]

- **[Service 1]:** [Purpose from dependencies.purpose]
- **[Service 2]:** [Purpose]

## Other Tools & Libraries

[List other significant dependencies]

- **[Library 1]** ([version]): [purpose]
- **[Library 2]** ([version]): [purpose]
EOF
```

---

## Step 6: Generate integration-guide.md

**Create the file:**

```bash
cat > context-os/integration/integration-guide.md << 'EOF'
# Context-OS Integration Guide: [Project Name]

## ✅ Integration Complete

Context-OS product documentation has been automatically generated from your existing codebase!

## 📁 Generated Files

- `context-os/product/mission.md` - Product vision and goals
- `context-os/product/roadmap.md` - Feature roadmap with completed Phase 1
- `context-os/product/tech-stack.md` - Technology stack documentation
- `context-os/integration/feature-map.md` - Existing features mapped to specs

## 🔍 Analysis Summary

**Features Discovered:** [Count from discovered_features]
**Tech Stack Confidence:** [From confidence.tech_stack]
**Features Confidence:** [From confidence.features]

[If confidence is low:]
⚠️ **Note:** Some aspects require manual review. Check files for TODO markers.

## 🚀 Next Steps

### 1. Review Generated Documentation

Review the auto-generated product documents and refine as needed:
- Update mission statement with business context
- Add specific success metrics to mission.md
- Define Phase 2 and Phase 3 roadmap items
- Fill in deployment/infrastructure TODOs in tech-stack.md

### 2. Set Up Standards

Create coding standards to ensure consistency in future specs:

```bash
# Edit global standards
nano context-os/standards/global/coding-style.md
nano context-os/standards/global/conventions.md

# Tech stack is pre-filled from detection
cat context-os/product/tech-stack.md
```

### 3. Create Specs for New Features

Use Context-OS workflows to add new features:

```bash
# Quick spec shaping
/shape-spec

# Detailed spec writing
/write-spec

# Break down into tasks
/create-tasks

# Implement
/implement-tasks
```

### 4. Formalize Existing Features (Optional)

If you want to document existing features as specs:

```bash
/write-spec
# When asked for the feature idea, reference an existing feature from feature-map.md
# Mark in requirements that it's "already implemented, documenting for reference"
```

## 📋 Feature Map

See `context-os/integration/feature-map.md` for a complete mapping of existing features to potential spec names.

## 🆘 Need Help?

- Run `/plan-product` if you need to restructure product docs
- Use `/shape-spec` for rapid new feature planning
- Use `/write-spec` for detailed specifications

---

**Happy building with Context-OS! 🎉**
EOF
```

---

## Step 7: Generate feature-map.md

**Extract from analysis:**
- `discovered_features` array
- `folder_structure` for file paths

**Create the file:**

```bash
cat > context-os/integration/feature-map.md << 'EOF'
# Feature Map: Existing Features → Potential Specs

This document maps your existing implemented features to potential Context-OS spec names.

## Existing Features

[For each feature in discovered_features:]

### [Feature Name]
**Status:** Implemented
**Files:** [List from feature.files]
**Routes:** [List from feature.routes if available]
**Potential Spec Name:** `[current-date]-[kebab-case-feature-name]`

**Description:** [From feature.description]

**If you want to create a spec for this feature:**
- **Document Only:** Create spec as reference documentation (already implemented)
- **Enhance:** Create spec to add new capabilities to existing feature
- **Refactor:** Create spec to modernize or improve implementation

---

[Repeat for all features]

## Quick Reference Table

| Feature | Status | Suggested Spec Name |
|---------|--------|---------------------|
[Table row for each feature]

## Usage

To create a spec for an existing feature:

1. Run `/write-spec`
2. When asked for the feature idea, describe the existing feature
3. In requirements, note: "This feature is already implemented. Creating spec for [documentation|enhancement|refactoring]"
4. The spec can serve as reference or guide for improvements
EOF
```

**Populate the template with actual features from the analysis.**

---

## Step 8: Validate All Files Created

```bash
echo "Checking generated files..."
ls -la context-os/product/
ls -la context-os/integration/

# Count files (should be 5)
echo "File count:"
find context-os -name "*.md" -type f | wc -l
```

Expected output:
- `context-os/product/mission.md`
- `context-os/product/roadmap.md`
- `context-os/product/tech-stack.md`
- `context-os/integration/integration-guide.md`
- `context-os/integration/feature-map.md`

---

## Success Indicators

- ✅ All 5 markdown files created
- ✅ Each file contains data from codebase analysis (not just templates)
- ✅ TODO markers present for areas needing manual input
- ✅ Confidence levels noted if analysis was incomplete
- ✅ Feature map lists all discovered features

---

## Note: Validation in Phase 3

**Generated documentation will be validated with you in Phase 3.**

You'll have the opportunity to confirm or correct:
- ✅ Project name and identification
- ✅ Discovered features (which ones are accurate)
- ✅ Architecture patterns
- ✅ Technology stack (backend, database, testing, frontend)
- ✅ Confidence levels and manual review areas

All corrections will be applied to the product documentation before finalization.

A validation report will be generated showing:
- Features confirmed vs rejected
- Tech stack corrections
- Accuracy statistics
- User feedback applied

This ensures the product documentation accurately reflects your project!

---

## Final Message

```
════════════════════════════════════════════════════════════════
✅ INTEGRATION COMPLETE!

Context-OS product documentation has been generated from your codebase.

📁 Generated Files:
   - context-os/product/mission.md
   - context-os/product/roadmap.md
   - context-os/product/tech-stack.md
   - context-os/integration/integration-guide.md
   - context-os/integration/feature-map.md

🚀 Next Steps:
   1. Review and refine the generated documentation
   2. Fill in TODO markers with project-specific details
   3. Run /shape-spec to start adding new features
   4. See integration-guide.md for complete instructions

════════════════════════════════════════════════════════════════
```

# PHASE 3: Validate Confirm

# Phase 3: Validate & Confirm Analysis

Now that I've analyzed your codebase and generated product documentation, let's validate the findings together to ensure accuracy.

---

## Step 1: Read Analysis Results

First, let me load the analysis results:

```bash
cat context-os/integration/codebase-analysis.json
```

Parse the JSON to extract:
- `project_name`
- `discovered_features` (array)
- `architecture_patterns` (array)
- `tech_stack` (object)
- `dependencies` (array)
- `coding_patterns` (array)
- `confidence` (object)

---

## Step 2: Project Overview Validation

**Present project identification for confirmation:**

Use the **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "I analyzed your codebase and identified the project as '[project_name from JSON]'. Is this the correct project name?",
    header: "Project Name",
    multiSelect: false,
    options: [
      {
        label: "Correct",
        description: "This is the right project name"
      },
      {
        label: "Different Name",
        description: "I'll provide the actual project name"
      }
    ]
  }]
})
```

**Store the response** - if user selects "Different Name" and provides the correct name via "Other", update the project name variable for use in documentation updates.

---

## Step 3: Features Validation (Multi-Select)

**Present discovered features for confirmation:**

**If 1-4 features:** Ask in a single question
**If 5-8 features:** Split into 2 questions
**If 9+ features:** Split into 3 questions (max 4 options per question)

**For each batch of features:**

Use **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "I discovered these features in your codebase. Select all that accurately represent your application:",
    header: "Features",
    multiSelect: true,
    options: [
      {
        label: "[Feature 1 name]",
        description: "Files: [primary files], Routes: [endpoints if available]"
      },
      {
        label: "[Feature 2 name]",
        description: "Files: [primary files], Routes: [endpoints if available]"
      },
      {
        label: "[Feature 3 name]",
        description: "Files: [primary files]"
      },
      {
        label: "[Feature 4 name]",
        description: "Files: [primary files]"
      }
    ]
  }]
})
```

**Store responses:**
- Track which features were SELECTED (confirmed)
- Track which features were NOT selected (incorrect detections)
- Capture any additional features provided via "Other"

---

## Step 4: Architecture Patterns Validation

**Present architecture patterns for confirmation:**

First, format the patterns list in the question text:

```
Architecture Patterns I Identified:
1. [Pattern 1]
2. [Pattern 2]
3. [Pattern 3]
```

Use **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "I identified these architecture patterns in your codebase:\n\n" +
             "1. [Pattern 1]\n" +
             "2. [Pattern 2]\n" +
             "3. [Pattern 3]\n\n" +
             "Do these patterns accurately describe your architecture?",
    header: "Architecture",
    multiSelect: false,
    options: [
      {
        label: "All Correct",
        description: "These patterns match our architecture"
      },
      {
        label: "Some Incorrect",
        description: "I'll specify corrections"
      },
      {
        label: "Add Missing Patterns",
        description: "These are correct but incomplete"
      }
    ]
  }]
})
```

**Store response** - capture corrections from "Other" if user selected "Some Incorrect" or "Add Missing Patterns"

---

## Step 5: Tech Stack Validation (Section-by-Section)

**Validate each major tech stack component separately:**

### A. Backend Framework Validation

Use **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "I detected [tech_stack.framework or 'no framework'] as your backend framework. Is this accurate?",
    header: "Backend",
    multiSelect: false,
    options: [
      {
        label: "Correct",
        description: "[framework] is our backend framework"
      },
      {
        label: "Different Framework",
        description: "I'll specify the actual framework"
      },
      {
        label: "No Backend Framework",
        description: "This detection is incorrect"
      }
    ]
  }]
})
```

### B. Database & ORM Validation

Use **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "I detected [tech_stack.database] with [detected ORM from dependencies]. Is this your data layer?",
    header: "Database",
    multiSelect: false,
    options: [
      {
        label: "Correct",
        description: "[database] + [ORM] is accurate"
      },
      {
        label: "Different Database",
        description: "I'll specify the database"
      },
      {
        label: "Different ORM",
        description: "I'll specify the ORM/query builder"
      },
      {
        label: "Both Incorrect",
        description: "I'll provide correct database info"
      }
    ]
  }]
})
```

### C. Testing Framework Validation

Use **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "I found [tech_stack.testing or 'no testing framework'] for testing. Is this correct?",
    header: "Testing",
    multiSelect: false,
    options: [
      {
        label: "Correct",
        description: "[testing framework] is what we use"
      },
      {
        label: "Different Framework",
        description: "I'll specify the test framework"
      },
      {
        label: "No Testing Setup",
        description: "We don't have automated tests yet"
      }
    ]
  }]
})
```

### D. Frontend Framework Validation (if detected)

If `tech_stack.frontend` is not "TODO":

Use **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "I detected [tech_stack.frontend] for the frontend. Is this accurate?",
    header: "Frontend",
    multiSelect: false,
    options: [
      {
        label: "Correct",
        description: "[frontend framework] is our frontend"
      },
      {
        label: "Different Framework",
        description: "I'll specify the frontend framework"
      },
      {
        label: "No Frontend",
        description: "This is backend-only/API-only"
      }
    ]
  }]
})
```

**Store all tech stack corrections** from "Other" responses

---

## Step 6: Confidence & Manual Review TODOs

**Present confidence levels and collect manual review preferences:**

Use **AskUserQuestion** tool:

```
AskUserQuestion({
  questions: [{
    question: "Analysis confidence levels:\n\n" +
             "• Features: [confidence.features]\n" +
             "• Tech Stack: [confidence.tech_stack]\n\n" +
             "Which areas should I mark for manual review with TODO markers?",
    header: "Review TODOs",
    multiSelect: true,
    options: [
      {
        label: "Feature Descriptions",
        description: "Add TODOs for refining feature descriptions and purpose"
      },
      {
        label: "Deployment Infrastructure",
        description: "Add TODOs for documenting hosting, CI/CD, monitoring"
      },
      {
        label: "Third-Party Services",
        description: "Add TODOs for documenting external API integrations"
      },
      {
        label: "Architecture Details",
        description: "Add TODOs for architecture pattern refinement"
      },
      {
        label: "None - All Good",
        description: "No additional TODO markers needed"
      }
    ]
  }]
})
```

**Store TODO preferences** - track which areas user wants marked for manual review

---

## Step 7: Collect & Organize User Corrections

**Aggregate all validation responses:**

Create a corrections object:
```json
{
  "project_name": {
    "original": "[detected name]",
    "corrected": "[user provided name or null]",
    "changed": true/false
  },
  "features": {
    "confirmed": ["Feature 1", "Feature 2"],
    "rejected": ["Incorrect Feature"],
    "added": ["User Added Feature"],
    "total_confirmed": 5,
    "total_rejected": 1
  },
  "architecture_patterns": {
    "status": "correct|incorrect|incomplete",
    "corrections": "[user corrections or null]"
  },
  "tech_stack": {
    "backend": {
      "original": "[detected]",
      "corrected": "[corrected or null]",
      "changed": true/false
    },
    "database": {
      "original": "[detected]",
      "corrected": "[corrected or null]",
      "changed": true/false
    },
    "testing": {
      "original": "[detected]",
      "corrected": "[corrected or null]",
      "changed": true/false
    },
    "frontend": {
      "original": "[detected]",
      "corrected": "[corrected or null]",
      "changed": true/false
    }
  },
  "manual_review_todos": ["Feature Descriptions", "Deployment Infrastructure"]
}
```

---

## Step 8: Update Product Documentation

**Apply all user corrections to the generated documentation files:**

### A. Update mission.md

If project name changed:
```bash
# Update project name in mission.md
sed -i '' 's/Product Mission: [old_name]/Product Mission: [new_name]/g' context-os/product/mission.md
```

If features were rejected or added, regenerate the "Goal" and "Core Problems" sections based on confirmed features only.

### B. Update roadmap.md

Remove rejected features from Phase 1:
```bash
# For each rejected feature, remove its line from roadmap.md
```

Add any new features provided by user to "In Progress" section.

### C. Update tech-stack.md

Apply tech stack corrections:
```bash
# Update framework if changed
sed -i '' 's/**Backend:** [old_framework]/**Backend:** [new_framework]/g' context-os/product/tech-stack.md

# Update database if changed
sed -i '' 's/**Primary Database:** [old_db]/**Primary Database:** [new_db]/g' context-os/product/tech-stack.md

# Update testing framework if changed
sed -i '' 's/**Test Framework:** [old_test]/**Test Framework:** [new_test]/g' context-os/product/tech-stack.md
```

### D. Add TODO Markers

Based on manual review preferences, add TODO sections:

If "Deployment Infrastructure" selected:
```bash
# Add to tech-stack.md if not already present
cat >> context-os/product/tech-stack.md << 'EOF'

## TODO: Complete Deployment Infrastructure Documentation

**Hosting:** Document hosting platform and configuration
**CI/CD:** Document continuous integration and deployment pipeline
**Monitoring:** Document logging, monitoring, and alerting tools
EOF
```

If "Feature Descriptions" selected:
```bash
# Add note to mission.md
echo "\n## TODO: Refine Feature Descriptions\n\nReview and refine the feature descriptions in roadmap.md to ensure they accurately capture purpose and scope." >> context-os/product/mission.md
```

### E. Update feature-map.md

Remove rejected features, keep only confirmed features in the mapping table.

---

## Step 9: Generate Validation Report

Create a comprehensive validation report:

```bash
cat > context-os/integration/validation-report.md << 'EOF'
# Validation Report

**Date:** [current timestamp]
**Validated By:** Developer
**Confidence Before:** Features [confidence.features], Tech Stack [confidence.tech_stack]

---

## Validation Results

### Project Overview
- **Project Name:** [original] → [corrected or "Confirmed"]
- **Status:** [✅ Confirmed / ⚠️ Corrected]

### Features Validation

**Discovered:** [total count] features
**Confirmed:** [confirmed count] features ([percentage]%)
**Rejected:** [rejected count] features
**Added by User:** [added count] features

**Confirmed Features:**
[For each confirmed feature:]
- ✅ [Feature Name]

**Rejected Features:**
[For each rejected feature:]
- ❌ [Feature Name]
  - **Reason:** User indicated this is not implemented or inaccurate

**User-Added Features:**
[For each user-added feature:]
- ➕ [Feature Name]
  - **Source:** User correction

### Architecture Patterns

**Status:** [✅ All Correct / ⚠️ Some Incorrect / ℹ️ Incomplete]

**Validated Patterns:**
[List confirmed patterns]

**Corrections:**
[User corrections if any]

### Technology Stack Validation

| Component | Original Detection | User Confirmation | Status |
|-----------|-------------------|-------------------|--------|
| Backend | [detected] | [corrected or "Confirmed"] | [✅/⚠️] |
| Database | [detected] | [corrected or "Confirmed"] | [✅/⚠️] |
| ORM | [detected] | [corrected or "Confirmed"] | [✅/⚠️] |
| Testing | [detected] | [corrected or "Confirmed"] | [✅/⚠️] |
| Frontend | [detected] | [corrected or "Confirmed"] | [✅/⚠️] |

### Manual Review Areas

**User requested TODO markers for:**
[List selected TODO areas]

---

## User Corrections Summary

**Total Corrections:** [count]

[For each correction:]
### [Section]
- **Original:** [original value]
- **Corrected To:** [corrected value]
- **Applied:** ✅

---

## Updated Documentation Files

- `context-os/product/mission.md` - [✅ Updated / ℹ️ No changes]
- `context-os/product/roadmap.md` - [✅ Updated / ℹ️ No changes]
- `context-os/product/tech-stack.md` - [✅ Updated / ℹ️ No changes]
- `context-os/integration/feature-map.md` - [✅ Updated / ℹ️ No changes]

---

## Validation Statistics

- **Accuracy Score:** [confirmed/(confirmed+rejected) * 100]%
- **Features Accuracy:** [feature accuracy]%
- **Tech Stack Accuracy:** [tech accuracy]%
- **Corrections Applied:** [total corrections]
- **TODO Markers Added:** [TODO count]

---

## Next Steps

1. Review updated product documentation files
2. Address TODO markers in:
   [List TODO areas]
3. Continue with Context-OS workflows:
   - Run `/shape-spec` to add new features
   - Run `/write-spec` for detailed specifications
EOF
```

---

## Step 10: Display Validation Summary

**Present final validation summary to user:**

```
════════════════════════════════════════════════════════════════
✅ VALIDATION COMPLETE!

Codebase analysis has been validated and product docs updated.

📊 Validation Statistics:
   - Features: [confirmed]/[total] confirmed ([percentage]%)
   - Tech Stack: [corrections] correction(s) applied
   - Overall Accuracy: [accuracy]%

📝 Corrections Applied:
   [If corrections > 0:]
   - [list key corrections]
   [If corrections = 0:]
   - No corrections needed - analysis was accurate!

📁 Updated Files:
   - context-os/product/mission.md [if updated]
   - context-os/product/roadmap.md [if updated]
   - context-os/product/tech-stack.md [if updated]
   - context-os/integration/feature-map.md [if updated]
   - context-os/integration/validation-report.md (NEW)

⚠️ Manual Review Needed:
   [List TODO areas if any, or "None - all validated!"]

📋 Validation Report:
   See context-os/integration/validation-report.md for complete details

🚀 Ready for Next Steps:
   1. Review updated product documentation
   2. Run /shape-spec to add new features
   3. Run /write-spec for detailed specifications

════════════════════════════════════════════════════════════════
```

---

## Validation Complete!

All user feedback has been collected, corrections have been applied to product documentation, and a comprehensive validation report has been generated.

The `/integrate` command has successfully:
1. ✅ Analyzed your existing codebase
2. ✅ Generated product documentation
3. ✅ Validated findings with you
4. ✅ Applied all corrections
5. ✅ Created validation report

**Your project is now ready to use Context-OS for spec-driven development!**

---

## Integration Complete! 🎉

You've successfully integrated Context-OS with your existing project.

**Generated & Validated Documentation:**
- ✅ `context-os/product/mission.md` - Product vision (validated)
- ✅ `context-os/product/roadmap.md` - Feature roadmap (validated)
- ✅ `context-os/product/tech-stack.md` - Technology stack (validated)
- ✅ `context-os/integration/integration-guide.md` - Your next steps guide
- ✅ `context-os/integration/feature-map.md` - Feature mapping (validated)
- ✅ `context-os/integration/validation-report.md` - Validation summary

**Your Validation:**
All product documentation has been validated with you and updated based on your feedback. See `validation-report.md` for details on confirmed features, applied corrections, and accuracy statistics.

**What to do next:**
1. **Review** the validated docs and address any TODO markers
2. **Create specs** for new features using `/shape-spec` or `/write-spec`
3. **Set up standards** by editing files in `context-os/standards/`

See `context-os/integration/integration-guide.md` for complete next steps!
