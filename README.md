# Todos and Documentation

Centralized repository for task tracking, documentation, meeting notes, and architectural decisions for the Mac management system and all related projects.

## Structure

```
todos-and-docs/
├── tasks/           # Task tracking (markdown files)
├── docs/            # Documentation
├── meetings/        # Meeting notes
└── decisions/       # Architecture Decision Records (ADRs)
```

## Purpose

This repository serves as the single source of truth for:
- **Tasks**: Ongoing work, backlogs, and completed items
- **Documentation**: System architecture, guides, runbooks
- **Meetings**: Notes from planning and review sessions
- **Decisions**: ADRs documenting key architectural choices

## Task Tracking

Tasks are organized by project and priority:

```
tasks/
├── agent-system/
│   ├── backlog.md
│   ├── in-progress.md
│   └── completed.md
├── credential-vault/
├── k8s-orchestrator/
└── system/
    ├── weekly-goals.md
    └── quarterly-objectives.md
```

## Documentation

### System Architecture
- Overview of all components
- Integration diagrams
- Data flow charts
- Security architecture

### Guides
- Setup guides for each component
- Development workflows
- Troubleshooting guides
- Best practices

### Runbooks
- Incident response procedures
- Deployment procedures
- Backup and recovery
- Disaster recovery

## Meeting Notes

Format:
```markdown
# Meeting - YYYY-MM-DD

**Attendees**: List
**Duration**: HH:MM

## Agenda
1. Topic 1
2. Topic 2

## Discussion
Notes...

## Action Items
- [ ] Task 1 (@owner)
- [ ] Task 2 (@owner)

## Next Meeting
Date and topics
```

## Architecture Decision Records (ADRs)

ADRs document significant architectural decisions following this format:

```markdown
# ADR-XXX: Title

**Status**: Accepted | Proposed | Deprecated
**Date**: YYYY-MM-DD
**Deciders**: List

## Context
What is the issue we're seeing that is motivating this decision or change?

## Decision
What is the change we're making?

## Consequences
What becomes easier or more difficult as a result?

## Alternatives Considered
What other options were evaluated?
```

## Integration with Agents

The agent-system can:
- Auto-generate task lists from agent activities
- Update documentation based on code changes
- Create ADRs for significant architectural decisions
- Track agent performance metrics

## Usage

### Create a New Task

```bash
echo "## Task: Implement feature X" > tasks/agent-system/backlog.md
```

### Create an ADR

```bash
cp decisions/template.md decisions/adr-001-use-rust-for-agents.md
```

### Update Documentation

```bash
vi docs/architecture/agent-system.md
```

## Search

Use grep or ripgrep to search across all documentation:

```bash
rg "kubernetes" docs/
rg "TODO" tasks/
```

## Automation

Planned automations:
- Daily task summary reports
- Automatic ADR generation from major commits
- Documentation health checks
- Stale task cleanup

## Contributing

When adding documentation:
1. Use clear, descriptive titles
2. Include dates and authors
3. Keep formatting consistent
4. Link to related docs
5. Update the index

## Index

- [System Architecture](docs/architecture/overview.md)
- [Agent System Guide](docs/guides/agent-system.md)
- [Credential Vault Guide](docs/guides/credential-vault.md)
- [K8s Orchestrator Guide](docs/guides/k8s-orchestrator.md)
- [Current Sprint](tasks/system/current-sprint.md)
