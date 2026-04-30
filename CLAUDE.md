# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

CheckUser system for Luanti (Minetest) servers. Collects client data (IP addresses, protocol versions, RTT, language, window sizes) to detect alternate accounts.

## Architecture

Two-component system:
- **Luanti mod** (`init.lua`, `src/*.lua`): Runs on game servers, collects player session data via `core.get_player_information()` and `core.get_player_window_information()`, sends to web server via HTTP
- **Web server** (`web/*`): Central API receiving data from multiple servers, provides authenticated query interface

## Key Constraints (from doc/PLAN.md)

- All data is sensitive personal information; access must be authenticated and logged
- Data purged after 90 days (configurable), logs after 180 days
- Periodic jobs required for data purge (max 24h delay acceptable)
- Data deletion: flagged → hidden 3 days → purged (revertible during 3-day window)
- Web sessions expire after 30 minutes inactivity
- TOTP two-factor authentication required

## Data Flow

1. Player joins → mod collects connection info → sends to web server
2. After 10 seconds → mod collects RTT/window info → sends to web server
3. Web server stores with session key for cross-referencing

## Repository Status

Early development phase. Currently contains only `mod.conf` and `doc/PLAN.md`. No implementation files yet.

## Testing

No test framework configured yet.
