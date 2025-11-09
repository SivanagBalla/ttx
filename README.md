# TTX - Telnet Multiplexer

A client-server utility that allows multiple users to share the same telnet session simultaneously. The server multiplexes input/output between a single telnet connection and multiple clients.

## Features

- **Multiple Connections**: Multiple clients can connect to the same telnet session
- **Primary/Secondary Model**: First client is primary; others are secondary
- **Read-Write by Default**: Secondary clients have read-write enabled by default
- **Command Mode**: Server-side commands accessible via Ctrl+]
- **Session Management**: Automatic cleanup when primary client disconnects
- **Logging**: Comprehensive logging to file and console
- **Configuration**: JSON config file with sensible defaults

## Architecture

```
Client 1 (Primary) ──┐
Client 2 (RO)       ├─→ TTX Server (ttxd) ──→ Telnet Session ──→ Router
Client 3 (RW)       ┘         ↓
                           Logging
```

## Installation

No special installation required. Just ensure the scripts are executable:

```bash
chmod +x ttxd ttx
```

## Requirements

- **Server (ttxd)**: Python 3.11 at `/nobackup/siballa/py311/bin/python3`
- **Client (ttx)**: Python 3.5+ (system level)
- Linux telnet command
- Terminal with raw mode support (for client)

## Usage

### Starting the Server

```bash
# Start with defaults (port 6000)
./ttxd

# Start with custom port
./ttxd -p 7000

# Start with debug logging
./ttxd -l DEBUG
```

Server will create `ttxd.conf` and `ttxd.log` in the current directory.

### Connecting Clients

```bash
# Connect as primary (first client) or secondary read-only
./ttx <router-ip> <router-port>

# Connect as secondary with read-write enabled
./ttx <router-ip> <router-port> -rw

# Connect to custom server
./ttx <router-ip> <router-port> -s server-host -p 7000
```

### Example Session

```bash
# Terminal 1: Start server
$ ./ttxd
Created default config file: ttxd.conf
TTX Server listening on 0.0.0.0:6000

# Terminal 2: Primary client
$ ./ttx 192.168.1.1 23
[Connected to telnet session]

# Terminal 3: Secondary client (read-only)
$ ./ttx 192.168.1.1 23
[1 more client active]

# Terminal 4: Secondary client with write access
$ ./ttx 192.168.1.1 23 -rw
[2 more clients active]
```

## Command Mode

Press **Ctrl+]** to enter command mode. Available commands:

| Command  | Alias | Description |
|----------|-------|-------------|
| `quit`   | `q`   | Exit client (if primary, closes telnet session for all) |
| `prim`   |       | Make current client primary |
| `second` |       | Demote current client to secondary, promote next client |
| `clist`  |       | List all connected clients with status |
| `enable` |       | Enable input from secondary client (read-write mode) |
| `disable`|       | Disable input from secondary client (read-only mode) |
| `send break` | `send brk` | Send telnet break signal to session |

Unknown commands will show an error and list available commands.

### Command Mode Example

```
[Press Ctrl+]]
telnet> clist

=== Client List ===
* 1. main:0.1 [RW] idle:0d-00:00:05
+ 2. main:1.0 [RW] idle:0d-00:00:00
  3. 127.0.0.1:54322 [RO] idle:0d-00:02:00
===================

Note: '*' = primary client, '+' = current client, idle time format is Xd-HH:MM:SS

telnet> quit
Closing session...
Disconnected
```

## Configuration

The server uses `ttxd.conf` (JSON format) in the current directory:

```json
{
  "port": 6000,
  "loglevel": "INFO"
}
```

Configuration can be overridden with command-line options.

## Behavior Details

### Primary Client Disconnect
- Sends quit command to telnet session
- Disconnects all secondary clients
- Closes the telnet session

### Secondary Client Disconnect
- Does not affect telnet session
- Does not affect other clients
- If only secondary clients remain, the first becomes primary

### Read-Only vs Read-Write
- **Primary**: Always has read-write access
- **Secondary (default)**: Read-write enabled by default
- **Secondary with `-rw`**: Explicitly enable read-write (redundant, kept for compatibility)
- Use `enable`/`disable` commands in command mode to toggle during session
- Read-only clients will be notified if they type >5 chars or hit enter 3 times

## Logging

Server logs to:
- **Console**: Real-time status messages
- **ttxd.log**: Detailed logs with timestamps

Log levels: DEBUG, INFO, WARNING, ERROR

## Troubleshooting

### Connection Refused
- Check if server is running: `ps aux | grep ttxd`
- Verify port is not in use: `netstat -an | grep 6000`
- Check firewall settings

### Client Can't Connect to Router
- Verify router IP and port are correct
- Check if telnet command works manually
- Review server logs: `tail -f ttxd.log`

### Input Not Working
- Check if you're in read-only mode using `clist` command (Ctrl+])
- Use `enable` command in command mode to enable input
- Primary client always has input enabled

### Terminal Display Issues
- Client uses raw mode; if disconnected abnormally, run: `reset`
- Or reconnect and disconnect cleanly with Ctrl+] then `quit` or `q`

### Paste Not Working
- Paste support is enabled by default
- Large pastes are sent as a batch to the telnet session
- If you see only the first character, ensure you're using the latest version

## Architecture Notes

- Server uses `select()` for async I/O multiplexing
- Telnet process spawned with `subprocess.Popen`
- TCP connections between server and clients
- Unbuffered I/O for real-time responsiveness
- Automatic cleanup of dead connections
- Client uses non-blocking I/O for paste support
- Tmux pane detection via PID and tty matching

## License

Internal tool - use at your own discretion.

## Author

Created for router management via shared telnet sessions.
