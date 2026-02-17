# Changelog

All notable changes to the CodeApps Toolkit plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-02-17

### Initial Release

#### Added
- **Specialized Agents**
  - `codeapps-expert`: Coordinator agent for orchestrating workflows
  - `codeapps-init`: Project initialization specialist
  - `codeapps-dataverse`: Dataverse integration specialist
  - `codeapps-connector`: Power Platform connector specialist
  - `codeapps-deploy`: Deployment and ALM specialist

- **Workflow Skills**
  - `init-codeapp`: Initialize new Code Apps projects
  - `add-datasource`: Add Dataverse tables or Power Platform connectors
  - `deploy-codeapp`: Deploy to Power Platform with validation

- **Code Generation Skills**
  - `gen-service`: Generate service layer wrappers
  - `gen-hook`: Generate React Query hooks
  - `gen-component`: Generate Fluent UI v9 components

- **Troubleshooting & Validation**
  - `fix-codeapp-issue`: Diagnose and fix common issues
  - `codeapps-validator`: Comprehensive project validation
  - `build-lint-validator`: TypeScript and ESLint validation

- **Templates & Scripts**
  - Production-ready TypeScript templates
  - Service layer templates for Dataverse and connectors
  - React Query hooks with cache management
  - Fluent UI v9 component templates
  - Validation scripts and working examples (1,600+ lines)

#### Features
- Autonomous workflow execution from single prompts
- Multi-source support (Dataverse and Power Platform connectors)
- Persistent memory for learning and improvement
- Comprehensive error handling and validation
- Best practices built into all generated code

#### Documentation
- Comprehensive README with usage examples
- Detailed INSTALLATION guide
- Agent and skill documentation
- Troubleshooting guides
- Common patterns and workflows

---

## [Unreleased]

### Planned Features
- Additional connector templates (SQL Server, Dynamics 365, etc.)
- Advanced ALM workflows (multi-environment deployment)
- Performance optimization tools
- Enhanced testing utilities
- Additional UI component templates

---

## Version History

- **1.0.0** - 2026-02-17: Initial release with core agents, skills, and templates

---

For detailed documentation, see [README.md](README.md)
