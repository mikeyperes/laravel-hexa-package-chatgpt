# .

ChatGPT/OpenAI — API integration for AI chat completions, content generation, and conversational AI features.

## Identity

- Kind: Laravel support package
- Version: `3.1.18`
- Composer name: `hexawebsystems/laravel-hexa-package-chatgpt`
- PHP namespace: `hexa_package_chatgpt`
- Requires: `php` ^8.2, `hexawebsystems/laravel-hexa-core` *
- Installed: in a Hexa Core app, `packages/hexawebsystems/.`

## Features

- **ChatGptController** (`src/Http/Controllers/ChatGptController.php`): handles raw view and API endpoints for the ChatGPT package.
- **ChatGptServiceProvider** (`src/Providers/ChatGptServiceProvider.php`): registers ChatGPT package services, routes, views.

## How it is used

Pages and endpoints:

- `GET /settings/chatgpt` (`settings.chatgpt`)
- `POST /settings/chatgpt/save` (`settings.chatgpt.save`)
- `POST /settings/chatgpt/test` (`settings.chatgpt.test`)
- `POST /settings/chatgpt/models/sync` (`settings.chatgpt.models.sync`)
- `POST /settings/chatgpt/models/purge-sync` (`settings.chatgpt.models.purge-sync`)
- `POST /chatgpt/chat` (`chatgpt.chat`)

## Settings

Config `config/chatgpt.php`: `version`, `models`.

## What it calls

- Outside services: `api.openai.com`, `platform.openai.com`.

## Code layout

- Service provider: `hexa_package_chatgpt\Providers\ChatGptServiceProvider`.
- Folders: `src/Http/Controllers/`, `src/Providers/`, `src/Services/`.
- Views: `resources/views/` (2 entries).

## Tests

`tests/` holds 2 test file(s). Run them from the host app with `php artisan test packages/hexawebsystems/./tests`.
