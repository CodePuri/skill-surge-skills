# skill-surge-skills

11 original curated skills for AI agent tooling, used by [skill-surge](https://github.com/CodePuri/skill-surge).

## Skills

| Skill | Description |
|---|---|
| [node-api-design](node-api-design/) | REST API design patterns for Node.js |
| [auth-systems](auth-systems/) | Auth implementation patterns (JWT, sessions, OAuth) |
| [database-patterns](database-patterns/) | Repository pattern, migrations, transactions |
| [error-handling](error-handling/) | Error types, result patterns, graceful degradation |
| [security-hardening](security-hardening/) | Input validation, rate limiting, CORS, helmet |
| [git-workflow](git-workflow/) | Commit strategy, branch management, code review |
| [testing-strategies](testing-strategies/) | Test pyramid, unit/integration/e2e patterns |
| [accessibility-first](accessibility-first/) | ARIA, keyboard nav, contrast, screen reader testing |
| [system-design](system-design/) | Scalability, caching, message queues, microservices |
| [project-planning](project-planning/) | Scope, milestones, estimation, prioritization |
| [react-patterns](react-patterns/) | Component patterns, state management, performance |

## Installation

These skills are bundled with skill-surge. To install via the CLI:

```bash
npm install -g skill-surge
skill-surge init
```

Or add individually:

```bash
npx skills add codepuri/skill-surge-skills#node-api-design
npx skills add codepuri/skill-surge-skills#auth-systems
npx skills add codepuri/skill-surge-skills#database-patterns
# ... etc
```

## License

MIT