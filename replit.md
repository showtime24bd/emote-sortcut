# Free Fire Bot Project

## Overview
This is a Free Fire game automation bot written in Python. The bot connects to Garena Free Fire servers, authenticates via OAuth, and provides automated chat responses and emote functionality for in-game squad interactions.

**Created**: October 27, 2025  
**Status**: Imported from GitHub and configured for Replit environment

## Project Structure
```
hero/
├── main.py              # Main entry point with bot logic
├── xC4.py               # Cryptography and packet handling utilities
├── xHeaders.py          # API request handlers and token management
└── Pb2/                 # Protobuf compiled modules
    ├── DEcwHisPErMsG_pb2.py
    ├── Fo_pb2.py
    ├── GenWhisperMsg_pb2.py
    ├── MajoRLoGinrEq_pb2.py
    ├── MajoRLoGinrEs_pb2.py
    ├── PorTs_pb2.py
    ├── sQ_pb2.py
    └── Team_msg_pb2.py
```

## Key Features
- Automated Garena OAuth login
- TCP connection to Free Fire game servers
- Protobuf packet encryption/decryption
- Auto-join squad chats
- Automated chat responses to commands
- Emote functionality for target players

## Technical Details

### Dependencies
- **Python Version**: 3.10
- **Core Libraries**:
  - `aiohttp` - Async HTTP client/server
  - `pycryptodome` - AES encryption for packet handling
  - `protobuf` - Protocol buffer serialization
  - `protobuf-decoder` - Hex packet parsing
  - `cfonts` - Console text formatting
  - `PyJWT` - JWT token handling
  - `psutil`, `pytz`, `requests`, `urllib3`

### External Services
The bot connects to:
- `connect.garena.com` - OAuth authentication
- `loginbp.ggblueshark.com` - Free Fire login servers
- `clientbp.common.ggbluefox.com` - Free Fire API endpoints
- Azure-hosted token services (token refresh)

### How It Works
1. Authenticates using hardcoded UID and password via Garena OAuth
2. Receives JWT token and encryption keys (AES-CBC)
3. Establishes TCP connections to game servers (Online and Chat ports)
4. Listens for incoming chat messages and squad invitations
5. Responds to commands like `/5`, `@a`, `/x/`, `leave`, etc.
6. Sends encrypted protobuf packets for emotes and messages

### Entry Point
The bot starts via `python hero/main.py` which:
- Runs `asyncio.run(StarTinG())`
- Connects to Free Fire with hardcoded credentials
- Maintains persistent TCP connections
- Auto-reconnects on disconnection

## Running the Bot

### Start Command
```bash
python hero/main.py
```

The bot will:
1. Authenticate with Garena
2. Connect to Free Fire servers
3. Display ASCII banner "REDZED"
4. Show bot status and target account info
5. Listen for chat commands

### Available Commands (In-Game)
- `/5` - Send squad invitation
- `/x/[code]` - Join squad by code
- `@a [uid] [emote_id]` - Send emote to player(s)
- `leave` - Exit squad
- `/s` - Friend search
- `hi`, `hello`, `fen`, `salam` - Greeting response

## Important Notes

### Security Warnings
⚠️ **This bot has several security concerns**:
- Hardcoded credentials in source code (UID/password)
- Disables SSL certificate verification
- Hardcoded AES encryption keys in plaintext
- Fetches tokens from external unverified sources
- May violate Free Fire Terms of Service

### Configuration
- **Account Credentials**: Hardcoded in `main.py` line 527
- **Token Storage**: `token.txt` file (auto-refreshed every 5 hours)
- **Encryption Keys**: Hardcoded in `xC4.py` line 12

## Recent Changes
- October 27, 2025: Imported from GitHub
- Configured Python 3.10 environment
- Installed all dependencies via pip
- Created `.gitignore` for Python projects
- Set up workflow for console-based execution

## Credits
- Original Author: REDZED
- Contributors: Delta Rage Exe, Parahex, Codex, C4 Team Official
