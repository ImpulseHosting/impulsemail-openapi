# ImpulseMail OpenAPI 3.1 Specification & `llms.txt`

Canonical OpenAPI 3.1 specification (`openapi.json`, **73 REST API endpoints**) and LLM-ready documentation indexes (`llms.txt`, `llms-full.txt`) for [ImpulseMail](https://impulsemail.io).

## Live URLs

- OpenAPI 3.1 JSON: https://api.impulsemail.io/openapi.json (mirror: https://docs.impulsemail.io/openapi.json)
- LLM Docs Index: https://docs.impulsemail.io/llms.txt
- Full LLM Reference: https://docs.impulsemail.io/llms-full.txt
- Hosted Remote OAuth 2.1 MCP (55 tools): https://mcp.impulsemail.io/mcp
- Agent Skill: https://api.impulsemail.io/SKILL.md

## Official Zero-Dependency SDKs

- **Node.js / TypeScript:** [`@impulsemail/sdk`](https://github.com/ImpulseHosting/impulsemail-node)
- **Python 3.9+:** [`impulsemail`](https://github.com/ImpulseHosting/impulsemail-python) (PyPI)
- **PHP 8.1+:** [`impulsemail/impulsemail-php`](https://github.com/ImpulseHosting/impulsemail-php) (Packagist)
- **Go 1.21+:** [`github.com/ImpulseHosting/impulsemail-go`](https://github.com/ImpulseHosting/impulsemail-go)
- **CLI:** [`@impulsemail/cli`](https://github.com/ImpulseHosting/impulsemail-cli) (`npx @impulsemail/cli` / `brew install ImpulseHosting/tap/impulsemail`)
- **Terraform:** [`ImpulseHosting/impulsemail`](https://github.com/ImpulseHosting/terraform-provider-impulsemail)
- **n8n:** [`n8n-nodes-impulsemail`](https://github.com/ImpulseHosting/n8n-nodes-impulsemail)

## Generate Typed Clients for Ruby, Java, C#/.NET, Rust, Swift, or Kotlin

```bash
# Ruby
npx @openapitools/openapi-generator-cli generate -i openapi.json -g ruby -o ./impulsemail-ruby

# Java
npx @openapitools/openapi-generator-cli generate -i openapi.json -g java -o ./impulsemail-java

# C# / .NET
npx @openapitools/openapi-generator-cli generate -i openapi.json -g csharp -o ./impulsemail-dotnet

# Rust
npx @openapitools/openapi-generator-cli generate -i openapi.json -g rust -o ./impulsemail-rust
```
