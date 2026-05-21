# Mochi MCP Server

MCP server for [Mochi](https://mochi.cards) flashcard integration, allowing you to manage your flashcards through the Model Context Protocol.

## Features

- Create, update, and delete flashcards
- Create cards from templates with automatic field name-to-ID mapping
- Add attachments (images, audio) to cards
- Get cards due for review
- List flashcards, decks, and templates

## Usage with Claude Desktop

Add the following to your `claude_desktop_config.json`:

### NPX (recommended)

```json
{
  "mcpServers": {
    "mochi": {
      "command": "npx",
      "args": ["-y", "@fredrika/mcp-mochi"],
      "env": {
        "MOCHI_API_KEY": "<YOUR_TOKEN>"
      }
    }
  }
}
```

### Local Development

```json
{
  "mcpServers": {
    "mochi": {
      "command": "node",
      "args": ["/path/to/mcp-mochi/dist/index.js"],
      "env": {
        "MOCHI_API_KEY": "<YOUR_TOKEN>"
      }
    }
  }
}
```

## Local Development Setup

1. Clone and install dependencies:
   ```bash
   git clone https://github.com/fredrika/mcp-mochi.git
   cd mcp-mochi
   npm install
   ```

2. Build the project:
   ```bash
   npm run build
   ```

3. Test with MCP Inspector:
   ```bash
   MOCHI_API_KEY=<YOUR_TOKEN> npx @modelcontextprotocol/inspector node dist/index.js
   ```

## Available Tools

### Flashcards

| Tool | Description |
|------|-------------|
| `mochi_create_flashcard` | Create a new flashcard. Supports `pos`, `archived`, `reviewReverse`, and a raw `fields` map for template-backed cards. |
| `mochi_create_card_from_template` | Create a flashcard using a template, mapping field names → IDs automatically. |
| `mochi_get_flashcard` | Fetch a single flashcard by ID (returns full data including timestamps and review history). |
| `mochi_list_flashcards` | List flashcards, optionally filtered by deck. |
| `mochi_update_flashcard` | Update content, deck, template, fields, tags, pos, reviewReverse, archive/trash state, or add attachments. |
| `mochi_delete_flashcard` | Permanently delete a flashcard and its attachments (cannot be undone). |
| `mochi_archive_flashcard` | Archive or unarchive a flashcard. |
| `mochi_add_attachment` | Add a base64-encoded attachment (image, audio, PDF, etc.) to an existing card. |
| `mochi_remove_attachment` | Remove an attachment from a card. |
| `mochi_get_due_cards` | Get flashcards due for review (optionally filtered by deck/date). |

### Decks

| Tool | Description |
|------|-------------|
| `mochi_create_deck` | Create a new deck. Supports `parentId`, `sort`, display config, and `reviewReverse`. |
| `mochi_get_deck` | Fetch a single deck by ID. |
| `mochi_list_decks` | List decks. Pass `includeArchived: true` to include archived/trashed decks. |
| `mochi_update_deck` | Rename, move, archive, trash, or change display config on a deck. |
| `mochi_archive_deck` | Archive or unarchive a deck. |
| `mochi_delete_deck` | Permanently delete a deck and its cards (cannot be undone). |

### Templates

| Tool | Description |
|------|-------------|
| `mochi_create_template` | Create a template. The Mochi API has no template update/delete — only create + read. |
| `mochi_list_templates` | List all templates with their field definitions. |
| `mochi_get_template` | Get a single template by ID. |

## Resources

| URI | Description |
|-----|-------------|
| `mochi://decks` | List of all decks |
| `mochi://templates` | List of all templates |

## Prompts

| Prompt | Description |
|--------|-------------|
| `write-flashcard` | Generates a well-structured flashcard following best practices (atomic questions, cloze deletions, etc.) |

## Examples

### Create a simple flashcard

```json
{
  "tool": "mochi_create_flashcard",
  "params": {
    "content": "What is MCP?\n---\nModel Context Protocol - a protocol for providing context to LLMs",
    "deckId": "<DECK_ID>"
  }
}
```

### Create a card from template

```json
{
  "tool": "mochi_create_card_from_template",
  "params": {
    "templateId": "<TEMPLATE_ID>",
    "deckId": "<DECK_ID>",
    "fields": {
      "Front": "What is the capital of France?",
      "Back": "Paris"
    }
  }
}
```

### Get today's due cards

```json
{
  "tool": "mochi_get_due_cards",
  "params": {}
}
```
