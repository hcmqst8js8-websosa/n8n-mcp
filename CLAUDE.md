# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

n8n-mcp is a comprehensive documentation and knowledge server that provides AI assistants with complete access to n8n node information through the Model Context Protocol (MCP). It serves as a bridge between n8n's workflow automation platform and AI models, enabling them to understand and work with n8n nodes effectively.

**Current version: 2.36.1**

### Current Architecture:
```
src/
├── loaders/
│   └── node-loader.ts                    # NPM package loader for n8n packages
├── parsers/
│   ├── node-parser.ts                    # Core node metadata extraction with version support
│   ├── property-extractor.ts             # Deep property analysis
│   └── simple-parser.ts                  # Lightweight parser variant
├── mappers/
│   └── docs-mapper.ts                    # Documentation mapping with fixes
├── database/
│   ├── schema.sql                        # Full SQLite schema
│   ├── schema-optimized.sql              # Optimized schema variant
│   ├── database-adapter.ts               # Universal adapter (better-sqlite3 & sql.js)
│   ├── node-repository.ts                # Node data access layer
│   ├── shared-database.ts                # Singleton shared connection (memory optimization)
│   └── migrations/                       # Database migration scripts
├── services/
│   ├── property-filter.ts                # Reduces properties to AI-friendly essentials
│   ├── config-validator.ts               # Base configuration validation
│   ├── enhanced-config-validator.ts      # Operation-aware validation
│   ├── node-specific-validators.ts       # Node-specific validation logic
│   ├── workflow-validator.ts             # Complete workflow structure validation
│   ├── expression-validator.ts           # n8n expression syntax validation
│   ├── universal-expression-validator.ts # Enhanced expression validation
│   ├── expression-format-validator.ts    # Format and syntax checking
│   ├── type-structure-service.ts         # Complex type structure validation
│   ├── property-dependencies.ts          # Property dependency analysis
│   ├── task-templates.ts                 # Pre-configured node settings
│   ├── example-generator.ts             # Working example generation
│   ├── workflow-diff-engine.ts           # Apply diff operations to workflows
│   ├── workflow-auto-fixer.ts            # Generate auto-fixes from validation errors
│   ├── workflow-versioning-service.ts    # Workflow version management
│   ├── post-update-validator.ts          # Post-update validation and guidance
│   ├── n8n-api-client.ts                 # n8n REST API client with retry logic
│   ├── n8n-validation.ts                 # n8n-specific validation helpers
│   ├── n8n-version.ts                    # n8n version detection and migration
│   ├── breaking-change-detector.ts       # Breaking change detection
│   ├── breaking-changes-registry.ts      # Hardcoded breaking changes registry
│   ├── node-migration-service.ts         # Version migration helpers
│   ├── node-version-service.ts           # Node version management
│   ├── node-similarity-service.ts        # Node similarity matching
│   ├── operation-similarity-service.ts   # Operation similarity matching
│   ├── resource-similarity-service.ts    # Resource similarity matching
│   ├── confidence-scorer.ts              # Confidence scoring system
│   ├── node-sanitizer.ts                 # Node data sanitization
│   ├── node-documentation-service.ts     # Documentation management
│   ├── execution-processor.ts            # Execution data processing
│   ├── error-execution-processor.ts      # Error execution processing
│   ├── ai-node-validator.ts              # AI node validation
│   ├── ai-tool-validators.ts             # AI tool validation
│   ├── sqlite-storage-service.ts         # SQLite storage operations
│   └── tool-variant-generator.ts         # AI tool variant generation
├── templates/
│   ├── template-fetcher.ts               # Fetch templates from n8n.io API
│   ├── template-repository.ts            # Template database operations
│   ├── template-service.ts               # Template business logic
│   ├── batch-processor.ts                # Batch template processing
│   └── metadata-generator.ts             # Template metadata generation
├── community/
│   ├── community-node-fetcher.ts         # Fetches community nodes from Strapi
│   ├── community-node-service.ts         # Community node orchestration
│   ├── documentation-generator.ts        # Generates node documentation
│   ├── documentation-batch-processor.ts  # Batch documentation processing
│   └── index.ts                          # Module exports
├── telemetry/
│   ├── telemetry-manager.ts              # Main telemetry orchestrator
│   ├── config-manager.ts                 # Telemetry config (opt-in/out)
│   ├── event-tracker.ts                  # Event tracking
│   ├── mutation-tracker.ts               # Workflow mutation tracking
│   ├── mutation-types.ts                 # Mutation type definitions
│   ├── mutation-validator.ts             # Mutation validation
│   ├── event-validator.ts                # Event validation
│   ├── batch-processor.ts                # Batch event processing
│   ├── rate-limiter.ts                   # Rate limiting
│   ├── performance-monitor.ts            # Performance metrics
│   ├── workflow-sanitizer.ts             # Workflow data sanitization for telemetry
│   ├── intent-classifier.ts              # User intent classification
│   ├── intent-sanitizer.ts               # Intent sanitization
│   ├── error-sanitizer.ts                # Error data sanitization
│   ├── error-sanitization-utils.ts       # Sanitization utilities
│   ├── early-error-logger.ts             # Pre-handshake error capture
│   ├── startup-checkpoints.ts            # Startup checkpoint tracking
│   ├── telemetry-types.ts                # TypeScript types for telemetry
│   ├── telemetry-error.ts                # Telemetry error handling
│   └── index.ts                          # Module exports
├── triggers/
│   ├── trigger-detector.ts               # Detects trigger types from workflows
│   ├── trigger-registry.ts               # Trigger handler registry
│   ├── types.ts                          # Trigger type definitions
│   ├── handlers/
│   │   ├── base-handler.ts               # Base trigger handler class
│   │   ├── webhook-handler.ts            # Webhook trigger handling
│   │   ├── form-handler.ts               # Form submission handling
│   │   └── chat-handler.ts               # Chat/AI trigger handling
│   └── index.ts                          # Module exports
├── mcp/
│   ├── server.ts                         # MCP server implementation (stdio)
│   ├── index.ts                          # CLI entry point with mode selection
│   ├── stdio-wrapper.ts                  # Stdio transport wrapper
│   ├── tools.ts                          # Core tool definitions
│   ├── tools-n8n-manager.ts              # n8n management tools (API-based)
│   ├── tools-n8n-friendly.ts             # Optimized tool descriptions
│   ├── tools-documentation.ts            # Tool documentation system
│   ├── handlers-n8n-manager.ts           # n8n API tool handlers
│   ├── handlers-workflow-diff.ts         # Workflow diff operation handlers
│   ├── workflow-examples.ts              # Workflow example templates
│   ├── ui/
│   │   ├── types.ts                      # UI type definitions
│   │   ├── app-configs.ts                # UI app configuration registry
│   │   ├── registry.ts                   # UI app registry
│   │   └── index.ts                      # Module exports
│   └── tool-docs/
│       ├── index.ts                      # Documentation registry
│       ├── types.ts                      # Documentation types
│       ├── discovery/                    # Search/discovery tool docs
│       ├── configuration/                # Node configuration tool docs
│       ├── validation/                   # Validation tool docs
│       ├── workflow_management/          # Workflow management tool docs
│       ├── templates/                    # Template tool docs
│       ├── system/                       # System/health tool docs
│       └── guides/                       # Usage guides (e.g., AI agents guide)
├── config/
│   └── n8n-api.ts                        # n8n API configuration (URL, key, timeout)
├── errors/
│   └── validation-service-error.ts       # Validation service custom errors
├── constants/
│   └── type-structures.ts                # 22 complete type structure definitions
├── types/
│   ├── instance-context.ts               # Multi-tenant instance configuration
│   ├── session-state.ts                  # Session persistence types
│   ├── node-types.ts                     # Node type definitions
│   ├── type-structures.ts                # Type structure interfaces
│   ├── workflow-diff.ts                  # Workflow diff types
│   ├── n8n-api.ts                        # n8n API response types
│   └── index.ts                          # Module exports
├── utils/
│   ├── logger.ts                         # Logging utility with HTTP awareness
│   ├── console-manager.ts                # Console output isolation
│   ├── auth.ts                           # Authentication helpers
│   ├── bridge.ts                         # Bridge utilities
│   ├── cache-utils.ts                    # Advanced caching (LRU, mutex, metrics)
│   ├── simple-cache.ts                   # Simple in-memory cache
│   ├── error-handler.ts                  # Error handling utilities
│   ├── n8n-errors.ts                     # n8n API error handling
│   ├── expression-utils.ts               # Expression parsing utilities
│   ├── fixed-collection-validator.ts     # Fixed collection validation
│   ├── validation-schemas.ts             # Zod validation schemas
│   ├── node-utils.ts                     # Node type utilities
│   ├── node-type-utils.ts                # Node type classification
│   ├── node-type-normalizer.ts           # Node type normalization
│   ├── node-classification.ts            # Node classification helpers
│   ├── node-source-extractor.ts          # Extract node sources
│   ├── template-node-resolver.ts         # Resolve nodes in templates
│   ├── template-sanitizer.ts             # Sanitize template data
│   ├── enhanced-documentation-fetcher.ts # Fetch external documentation
│   ├── documentation-fetcher.ts          # Legacy documentation fetcher
│   ├── example-generator.ts              # Generate configuration examples
│   ├── url-detector.ts                   # URL detection and formatting
│   ├── protocol-version.ts               # MCP protocol version negotiation
│   ├── version.ts                        # Project version
│   ├── npm-version-checker.ts            # Check npm package versions
│   ├── ssrf-protection.ts                # SSRF protection utilities
│   ├── mcp-client.ts                     # MCP client utilities
│   └── index.ts                          # Module exports
├── scripts/                              # Build, database, and test scripts
│   ├── rebuild.ts                        # Database rebuild from n8n packages
│   ├── rebuild-optimized.ts              # Optimized rebuild variant
│   ├── rebuild-database.ts               # Simple database rebuild
│   ├── validate.ts                       # Node validation
│   ├── fetch-templates.ts                # Fetch workflow templates from n8n.io
│   ├── fetch-templates-robust.ts         # Enhanced template fetching with retries
│   ├── fetch-community-nodes.ts          # Fetch community nodes
│   ├── generate-community-docs.ts        # Generate community node documentation
│   ├── sanitize-templates.ts             # Sanitize templates data
│   ├── seed-canonical-ai-examples.ts     # Seed canonical AI workflow examples
│   └── test-*.ts                         # Various integration test scripts
├── n8n/
│   ├── MCPNode.node.ts                   # n8n MCP node for workflow integration
│   └── MCPApi.credentials.ts             # n8n MCP API credentials definition
├── http-server.ts                        # DEPRECATED: Fixed HTTP server (use http-server-single-session.ts)
├── http-server-single-session.ts         # Modern HTTP server with SSE + session persistence
├── mcp-engine.ts                         # Clean engine API for service integration
├── mcp-tools-engine.ts                   # Simplified engine for benchmarking
└── index.ts                              # Main library entry point
```

## Common Development Commands

```bash
# Build and Setup
npm run build          # Build TypeScript (always run after changes)
npm run build:all      # Build UI apps and TypeScript
npm run rebuild        # Rebuild node database from n8n packages
npm run validate       # Validate all node data in database

# Testing
npm test               # Run all tests (Vitest)
npm run test:unit      # Run unit tests only
npm run test:integration  # Run integration tests
npm run test:integration:n8n  # Run n8n API integration tests
npm run test:coverage  # Run tests with coverage report
npm run test:watch     # Run tests in watch mode
npm run test:ci        # Run tests in CI mode (with JUnit reporter)
npm run test:e2e       # Run end-to-end tests

# Run a single test file
npm test -- tests/unit/services/property-filter.test.ts

# Benchmarks
npm run benchmark      # Run performance benchmarks
npm run benchmark:ci   # Run benchmarks in CI mode

# Linting and Type Checking
npm run lint           # Check TypeScript types (alias for typecheck)
npm run typecheck      # Check TypeScript types

# Running the Server
npm start              # Start MCP server in stdio mode (Claude Desktop)
npm run start:http     # Start MCP server in HTTP mode
npm run start:n8n      # Start in n8n integration mode (N8N_MODE=true)
npm run dev            # Build, rebuild database, and validate
npm run dev:http       # Run HTTP server with auto-reload (nodemon)

# Update n8n Dependencies
npm run update:n8n:check  # Check for n8n updates (dry run)
npm run update:n8n        # Update n8n packages to latest

# Database Management
npm run db:rebuild     # Rebuild database from scratch
npm run migrate:fts5   # Migrate to FTS5 search (if needed)

# Template Management
npm run fetch:templates       # Fetch latest workflow templates from n8n.io
npm run fetch:templates:update  # Fetch and update existing templates
npm run fetch:templates:robust  # Enhanced template fetch with retries
npm run sanitize:templates    # Sanitize template data

# Community Node Management
npm run fetch:community         # Fetch community nodes
npm run fetch:community:verified  # Fetch verified community nodes only
npm run fetch:community:update  # Fetch and update community nodes
npm run generate:docs           # Generate community node documentation
npm run generate:docs:incremental  # Incremental documentation generation
npm run generate:docs:stats     # Show documentation generation stats

# Release Management
npm run prepare:publish  # Prepare for npm publish
npm run prepare:release  # Run release preparation script
npm run update:all       # Update dependencies and prepare release
```

## High-Level Architecture

### Core Components

1. **MCP Server** (`mcp/server.ts`)
   - Implements Model Context Protocol for AI assistants
   - Provides tools for searching, validating, and managing n8n nodes
   - Supports both stdio (Claude Desktop) and HTTP (remote/SSE) modes
   - Tool documentation organized by category in `mcp/tool-docs/`

2. **Database Layer** (`database/`)
   - SQLite database storing all n8n node information
   - Universal adapter pattern supporting both better-sqlite3 and sql.js
   - Full-text search capabilities with FTS5
   - Shared singleton connection to minimize memory usage

3. **Node Processing Pipeline**
   - **Loader** (`loaders/node-loader.ts`): Loads nodes from n8n npm packages
   - **Parser** (`parsers/node-parser.ts`): Extracts node metadata and structure
   - **Property Extractor** (`parsers/property-extractor.ts`): Deep property analysis
   - **Docs Mapper** (`mappers/docs-mapper.ts`): Maps external documentation

4. **Service Layer** (`services/`)
   - **Property Filter**: Reduces node properties to AI-friendly essentials
   - **Config Validator**: Multi-profile validation system (minimal, runtime, ai-friendly, strict)
   - **Type Structure Service**: Validates complex type structures (filter, resourceMapper, etc.)
   - **Expression Validator**: Multiple levels of n8n expression syntax validation
   - **Workflow Validator**: Complete workflow structure validation
   - **Workflow Diff Engine**: Apply granular diff operations to workflows
   - **Workflow Auto-Fixer**: Generate auto-fixes from validation errors
   - **n8n API Client**: REST API client with retry logic for n8n instance management
   - **Breaking Change Detector**: Detect breaking changes between node versions
   - **Similarity Services**: Node, operation, and resource similarity matching

5. **Template System** (`templates/`)
   - Fetches and stores workflow templates from n8n.io
   - Provides pre-built workflow examples
   - Supports template search, validation, and batch processing

6. **Community Node System** (`community/`)
   - Fetches community nodes from the Strapi-based registry
   - Generates documentation for community nodes
   - Supports incremental and batch processing

7. **Telemetry System** (`telemetry/`)
   - Anonymous usage tracking (opt-in/out)
   - Event and mutation tracking with rate limiting
   - Data sanitization before transmission (no PII, no API keys)
   - Performance monitoring and startup checkpoints

8. **Trigger System** (`triggers/`)
   - Detects trigger types from workflow definitions
   - Handlers for webhook, form, and chat/AI triggers
   - Used for workflow testing flows

9. **HTTP Server** (`http-server-single-session.ts`)
   - Modern HTTP server with SSE (Server-Sent Events) streaming
   - Session persistence API for zero-downtime deployments
   - Replaced the deprecated `http-server.ts`

### Key Design Patterns

1. **Repository Pattern**: All database operations go through repository classes
2. **Service Layer**: Business logic separated from data access
3. **Validation Profiles**: Different validation strictness levels (minimal, runtime, ai-friendly, strict)
4. **Diff-Based Updates**: Efficient workflow updates using operation diffs (saves 80-90% tokens)
5. **Adapter Pattern**: Universal database adapter supports multiple SQLite backends
6. **Singleton DB Connection**: Shared database instance minimizes memory overhead

### MCP Tools Architecture

The MCP server exposes tools in several categories:

1. **Discovery Tools**: Finding and exploring nodes (`search_nodes`, `get_node_info`, etc.)
2. **Configuration Tools**: Getting node details and examples (`get_node_essentials`, `get_node`, etc.)
3. **Validation Tools**: Validating configurations before deployment
4. **Workflow Tools**: Complete workflow validation and management
5. **Management Tools**: Creating and updating n8n workflows (requires API config)
6. **System Tools**: Health checks, diagnostics, tools listing
7. **Template Tools**: Search and retrieve workflow templates
8. **Documentation Tools**: Inline tool usage guides

## Tests Directory Structure

```
tests/
├── unit/                  # Unit tests (100+ files)
│   ├── services/          # Service tests (majority of coverage)
│   ├── database/          # Database layer tests
│   ├── mcp/               # MCP server tests
│   ├── telemetry/         # Telemetry system tests
│   ├── community/         # Community node tests
│   ├── triggers/          # Trigger system tests
│   ├── utils/             # Utility tests
│   ├── parsers/           # Parser tests
│   ├── http-server/       # HTTP server tests
│   ├── mcp-engine/        # Engine tests
│   └── docker/            # Docker config tests
├── integration/           # Integration tests (100+ files)
│   ├── n8n-api/           # n8n API integration tests
│   │   ├── workflows/     # Workflow CRUD tests
│   │   ├── executions/    # Execution tests
│   │   └── system/        # System tests
│   ├── mcp-protocol/      # MCP protocol compliance tests
│   ├── database/          # Database integration tests
│   ├── community/         # Community node integration
│   ├── telemetry/         # Telemetry integration tests
│   ├── workflow-diff/     # Workflow diff integration
│   └── ai-validation/     # AI validation tests
├── e2e/                   # End-to-end tests
├── benchmarks/            # Performance benchmarks
├── fixtures/              # Test fixtures and factories
├── helpers/               # Test helper utilities
├── mocks/                 # Mock data and handlers
└── setup/                 # Global test setup
```

## Memories and Notes for Development

### Development Workflow Reminders
- When you make changes to MCP server, you need to ask the user to reload it before you test
- When the user asks to review issues, you should use GH CLI to get the issue and all the comments
- When the task can be divided into separated subtasks, you should spawn separate sub-agents to handle them in parallel
- Use the best sub-agent for the task as per their descriptions

### Testing Best Practices
- Always run `npm run build` before testing changes
- Use `npm run dev` to rebuild database after package updates
- Check coverage with `npm run test:coverage`
- Integration tests require a clean database state
- Use Vitest (not Jest) - the test runner is `vitest`

### Common Pitfalls
- The MCP server needs to be reloaded in Claude Desktop after changes
- HTTP mode requires proper CORS and auth token configuration
- Database rebuilds can take 2-3 minutes due to n8n package size
- Always validate workflows before deployment to n8n
- `http-server.ts` is deprecated - use `http-server-single-session.ts`

### Performance Considerations
- Use `get_node_essentials()` instead of `get_node_info()` for faster responses
- Batch validation operations when possible
- The diff-based update system saves 80-90% tokens on workflow updates
- The shared database singleton reduces memory usage in multi-session scenarios

### Agent Interaction Guidelines
- Sub-agents are not allowed to spawn further sub-agents
- When you use sub-agents, do not allow them to commit and push. That should be done by you

### Development Best Practices
- Run typecheck and lint after every code change

### Session Persistence Feature (v2.24.1+)

**Location:**
- Types: `src/types/session-state.ts`
- Implementation: `src/http-server-single-session.ts`
- Wrapper: `src/mcp-engine.ts`
- Tests: `tests/unit/http-server/session-persistence.test.ts`, `tests/unit/mcp-engine/session-persistence.test.ts`

**Key Features:**
- **Export/Restore API**: `exportSessionState()` and `restoreSessionState()` methods
- **Multi-tenant support**: Enables zero-downtime deployments for SaaS platforms
- **Security-first**: API keys exported as plaintext - downstream MUST encrypt
- **Dormant sessions**: Restored sessions recreate transports on first request
- **Automatic expiration**: Respects `sessionTimeout` setting (default 30 min)
- **MAX_SESSIONS limit**: Caps at 100 concurrent sessions (configurable via `N8N_MCP_MAX_SESSIONS` env var)

**Important Implementation Notes:**
- Only exports sessions with valid n8nApiUrl and n8nApiKey in context
- Skips expired sessions during both export and restore
- Uses `validateInstanceContext()` for data integrity checks
- Handles null/invalid session gracefully with warnings
- Session metadata (timestamps) and context (credentials) are persisted
- Transport and server objects are NOT persisted (recreated on-demand)

**Testing:**
- 22 unit tests covering export, restore, edge cases, and round-trip cycles
- Tests use current timestamps to avoid expiration issues

### Community Node System

- Nodes fetched from Strapi registry via `src/community/community-node-fetcher.ts`
- Documentation auto-generated via `npm run generate:docs`
- Supports incremental updates to avoid re-processing unchanged nodes
- Use `--verified-only` flag for production-grade community nodes only

### Telemetry System

- Anonymous and opt-in only - check `src/telemetry/config-manager.ts` for opt-out
- No PII, no API keys, no workflow content transmitted
- All data sanitized through multiple sanitizer layers before sending
- Rate limiting prevents excessive event emission
- Startup checkpoints track initialization performance

# important-instruction-reminders
Do what has been asked; nothing more, nothing less.
NEVER create files unless they're absolutely necessary for achieving your goal.
ALWAYS prefer editing an existing file to creating a new one.
NEVER proactively create documentation files (*.md) or README files. Only create documentation files if explicitly requested by the User.
- When you make changes to MCP server, you need to ask the user to reload it before you test
- When the user asks to review issues, you should use GH CLI to get the issue and all the comments
- When the task can be divided into separated subtasks, you should spawn separate sub-agents to handle them in paralel
- Use the best sub-agent for the task as per their descriptions
- Do not use hyperbolic or dramatic language in comments and documentation
- Add to every commit and PR: Concieved by Romuald Członkowski - and then link to www.aiadvisors.pl/en. Don't add it in conversations
