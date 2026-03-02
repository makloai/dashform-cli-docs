# dashform-cli

A TypeScript CLI for interacting with the [Dashform](https://getaiform.com) API. Manage your forms and authentication from the terminal.

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Authentication](#authentication)
- [Commands](#commands)
  - [auth login](#auth-login)
  - [auth whoami](#auth-whoami)
  - [auth logout](#auth-logout)
  - [forms list](#forms-list)
  - [forms get](#forms-get)
  - [forms create](#forms-create)
  - [forms update](#forms-update)
  - [forms delete](#forms-delete)
  - [config](#config)
- [Output Formats](#output-formats)
- [Configuration](#configuration)
- [Development](#development)
- [Testing](#testing)

---

## Features

- API key authentication with secure local storage
- Full CRUD operations on forms
- Human-readable table output or machine-readable JSON
- Strict TypeScript with Zod-validated API responses
- XDG-compliant configuration directory

---

## Requirements

- Node.js >= 24
- pnpm (or npm/yarn)

---

## Installation

```bash
# Clone the repository
git clone <repo-url>
cd dashform-cli

# Install dependencies
pnpm install

# Build
pnpm build

# Link globally (optional)
npm link
```

---

## Quick Start

```bash
# 1. Authenticate
dashform auth login --api-key <your-api-key>

# 2. Verify authentication
dashform auth whoami

# 3. List your forms
dashform forms list

# 4. Create a form
dashform forms create --name "Contact Form" --description "A simple contact form"
```

---

## Authentication

dashform-cli uses API keys to authenticate requests to the Dashform API. Your API key is stored locally at `~/.config/dashform/config.json` with file permissions restricted to your user only (`0o600`).

The API key is sent as the `x-api-key` header on every request.

---

## Commands

### `auth login`

Store an API key for authenticating future requests.

```
dashform auth login [options]
```

| Option | Description |
|--------|-------------|
| `--api-key <key>` | API key to store |
| `--base-url <url>` | Override the default API base URL |

If `--api-key` is not provided, you will be prompted to enter it interactively.

**Example:**
```bash
dashform auth login --api-key sk_live_abc123
```

---

### `auth whoami`

Display information about the currently authenticated user.

```
dashform auth whoami [options]
```

| Option | Description |
|--------|-------------|
| `--json` | Output as JSON instead of a table |

**Example:**
```bash
dashform auth whoami
dashform auth whoami --json
```

**Output fields:** `id`, `email`, `name`, `emailVerified`, `createdAt`

---

### `auth logout`

Remove the stored API key.

```
dashform auth logout
```

---

### `forms list`

List all forms accessible to the authenticated user.

```
dashform forms list [options]
```

| Option | Description |
|--------|-------------|
| `--json` | Output as JSON instead of a table |

**Example:**
```bash
dashform forms list
dashform forms list --json
```

**Output fields:** `id`, `name`, `description`, `public_id`, `created_at`

---

### `forms get`

Retrieve a single form by its ID or public ID.

```
dashform forms get <id> [options]
```

| Argument | Description |
|----------|-------------|
| `<id>` | Form ID or public ID |

| Option | Description |
|--------|-------------|
| `--json` | Output as JSON instead of a table |

**Example:**
```bash
dashform forms get abc123
dashform forms get abc123 --json
```

**Output fields:** `id`, `name`, `description`, `public_id`, `created_at`, `updated_at`, `organization_id`, `user_id`

---

### `forms create`

Create a new form.

```
dashform forms create [options]
```

| Option | Required | Description |
|--------|----------|-------------|
| `--name <name>` | Yes | Form name |
| `--description <description>` | No | Form description |
| `--type <type>` | No | Form type: `structured` or `dynamic` |
| `--tone <tone>` | No | Tone or style for the form |
| `--json` | No | Output as JSON instead of a table |

**Example:**
```bash
dashform forms create --name "Contact Form"
dashform forms create --name "Survey" --description "Annual survey" --type structured --tone formal
```

---

### `forms update`

Update an existing form. At least one update option must be provided.

```
dashform forms update <id> [options]
```

| Argument | Description |
|----------|-------------|
| `<id>` | Form ID or public ID |

| Option | Description |
|--------|-------------|
| `--name <name>` | New form name |
| `--description <description>` | New description |
| `--type <type>` | New type: `structured` or `dynamic` |
| `--tone <tone>` | New tone or style |
| `--clear-tone` | Remove the current tone (cannot be combined with `--tone`) |
| `--json` | Output as JSON instead of a table |

**Example:**
```bash
dashform forms update abc123 --name "Updated Contact Form"
dashform forms update abc123 --type dynamic --tone casual
dashform forms update abc123 --clear-tone
```

---

### `forms delete`

Delete a form. The `--yes` flag is required as a confirmation guard.

```
dashform forms delete <id> [options]
```

| Argument | Description |
|----------|-------------|
| `<id>` | Form ID or public ID |

| Option | Required | Description |
|--------|----------|-------------|
| `-y, --yes` | Yes | Confirm deletion |
| `--json` | No | Output as JSON instead of a table |

**Example:**
```bash
dashform forms delete abc123 --yes
```

---

### `config`

Show the current CLI configuration. The API key is masked in the output.

```
dashform config
```

**Output fields:** `baseUrl`, `apiKey` (shown as `***`), `outputFormat`, `timeoutMs`

---

## Output Formats

All commands that return data support two output formats:

| Format | Flag | Description |
|--------|------|-------------|
| Table | (default) | Human-readable ASCII table with colored headers |
| JSON | `--json` | Pretty-printed JSON for scripting and automation |

**Table output example:**
```
id          abc123
name        Contact Form
description A simple contact form
created_at  2024-01-15T10:00:00Z
```

**JSON output example (`--json`):**
```json
{
  "id": "abc123",
  "name": "Contact Form",
  "description": "A simple contact form",
  "created_at": "2024-01-15T10:00:00Z"
}
```

---

## Configuration

Configuration is stored at:

```
~/.config/dashform/config.json
# or $XDG_CONFIG_HOME/dashform/config.json if set
```

| Field | Default | Description |
|-------|---------|-------------|
| `baseUrl` | `https://getaiform.com` | Dashform API base URL |
| `apiKey` | `null` | Your API key |
| `outputFormat` | `table` | Default output format (`table` or `json`) |
| `timeoutMs` | `15000` | Request timeout in milliseconds |

The config file is created automatically on first login. File permissions are set to `0o600` (user read/write only).

---

## Development

```bash
# Install dependencies
pnpm install

# Run in development mode (no build required)
pnpm dev -- --help
pnpm dev -- auth whoami
pnpm dev -- forms list

# Type check
pnpm check-types

# Build for production
pnpm build
```

### Project Structure

```
dashform-cli/
├── src/
│   ├── cli.ts              # Command definitions and routing
│   ├── index.ts            # Entry point
│   ├── auth.ts             # Authentication helpers
│   ├── config.ts           # Config file management
│   ├── types.ts            # TypeScript type definitions
│   ├── output.ts           # Table and JSON output formatting
│   ├── http/
│   │   ├── client.ts       # HTTP request client
│   │   └── errors.ts       # HTTP error types
│   └── commands/
│       ├── auth/
│       │   ├── login.ts
│       │   ├── logout.ts
│       │   └── whoami.ts
│       └── forms/
│           ├── list.ts
│           ├── get.ts
│           ├── create.ts
│           ├── update.ts
│           └── delete.ts
├── tests/
│   └── config.test.ts
├── package.json
└── tsconfig.json
```

### Tech Stack

| Package | Purpose |
|---------|---------|
| [cac](https://github.com/cacjs/cac) | CLI framework |
| [zod](https://zod.dev) | API response validation |
| [picocolors](https://github.com/alexeyraspopov/picocolors) | Terminal colors |
| [tsx](https://github.com/privatenumber/tsx) | TypeScript execution for dev |
| [vitest](https://vitest.dev) | Unit testing |

---

## Testing

```bash
pnpm test
```

Tests are located in the `tests/` directory and use [Vitest](https://vitest.dev).
