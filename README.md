# Go Forum Client

A terminal chat client for the L2E forum. Connect to a compatible server over TLS, enter a username when prompted, and exchange messages from an interactive terminal interface.

**🐹 Go 1.25+** · **🖥️ Bubble Tea v2** · **🔒 TLS** · **🐳 Docker**

## ✨ Features

- Send chat messages and view incoming chat, event, and command responses in a scrollable history.
- Compose messages up to 280 characters in a terminal interface that resizes with the window.
- Follow new messages automatically when the viewport is at the bottom while keeping your place when reading older messages.
- Verify the server’s TLS certificate using the trust certificate in `cert.pem`.

## 🚀 Quick start

You’ll need Go 1.25 or later, an interactive terminal, and network access to a compatible L2E forum server. The server runs separately from this client.

```sh
git clone https://github.com/devvyhac/go-forum-client-private.git
cd go-forum-client-private
go run .
```

Keep `cert.pem` in your current working directory when starting the client. Enter your username at the server prompt. The chat interface opens when the server confirms authentication.

To build a standalone executable, run the command for your platform from the repository root.

**Linux or macOS**

```sh
go build -o forum-client .
./forum-client
```

**Windows PowerShell**

```powershell
go build -o forum-client.exe .
.\forum-client.exe
```

The repository also contains a Linux x86-64 binary named `client`. The build commands above compile from source into a separate file.

### 🐳 Run with Docker

```sh
docker build -t go-forum-client .
docker run --rm -it go-forum-client
```

The image includes `cert.pem` in its working directory. Docker needs network access to the forum endpoint from inside the container. The `-it` flags provide the interactive terminal used by the username prompt and chat interface.

## ⌨️ Controls

| Key | Action |
| --- | --- |
| `Enter` | Send the current message. Blank messages are ignored. |
| `PgUp` / `PgDn` | Scroll through chat history. |
| `Esc` / `Ctrl+C` | Quit the chat interface. |

## 🔌 Connection settings

The client resolves `l2e-forum.local` and connects to the first IP address returned on TCP port `443`. If lookup fails or returns no addresses, it falls back to `10.2.0.213:443`. The endpoint is defined in [connect.go](connect.go). Changing it requires editing that file and rebuilding.

TLS verification uses the selected IP address, so the server certificate must include that IP in its Subject Alternative Name (SAN) and chain to a certificate trusted by `cert.pem`.

| Symptom | What to check |
| --- | --- |
| `Certificate Error` | Start the client from the directory containing `cert.pem`. |
| `Failed to append Certificate to pool!` | Check that `cert.pem` contains a valid PEM-encoded certificate. |
| Connection refused or timed out | Check that the forum server is reachable on TCP port `443` from your terminal or container. |
| TLS certificate verification error | Check the trust certificate, the server certificate’s validity dates, and its IP SAN against the selected address. |

## 🧩 Server protocol

The connection carries newline-delimited messages over TLS/TCP. The two directions use different payload formats.

| Phase | Server → client | Client → server |
| --- | --- | --- |
| Handshake | JSON with `type` and `message`. The client displays `prompt` messages and starts the chat interface on `auth_success`. | The username as a plain-text line in response to a prompt. |
| Chat | JSON with `type`, `sender`, and `content`. The client displays messages of type `chat`, `event`, and `command`. | Each submitted message as a plain-text line. |

After the handshake, a receiver goroutine reads server messages and passes them through a channel to the Bubble Tea update loop. Chat history stays in memory for the session.

## 🛠️ Development

| Technology | Role |
| --- | --- |
| Go | TLS networking, JSON decoding, and concurrent message handling |
| Bubble Tea v2 | Terminal application lifecycle and input handling |
| Bubbles v2 | Message composer and scrollable history viewport |
| Lip Gloss v2 | Terminal styling and layout |
| Docker | Build and run the client in a Go Alpine image |

| File | Responsibility |
| --- | --- |
| [main.go](main.go) | Application entry point, username handshake, and server message receiver |
| [connect.go](connect.go) | DNS lookup, certificate loading, and TLS connection |
| [chat.go](chat.go) | Terminal interface, key handling, and chat history |
| [helper.go](helper.go) | Bubble Tea commands for sending and receiving messages |
| [structures.go](structures.go) | Go types for server handshake and chat messages |
| [go.mod](go.mod) | Go version and dependency declarations |
| [Dockerfile](Dockerfile) | Container build and startup configuration |

```sh
go test ./...
go vet ./...
```

The repository currently has no automated tests. To smoke-test the client with a compatible server, connect, complete the username prompt, send a message, confirm an incoming message appears, and exit with `Esc`.
