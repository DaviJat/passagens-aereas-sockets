# Airline Ticket Sales over TCP/IP Sockets

**English** | [Português](README.pt-BR.md)

Client-server system for buying tickets between ten Brazilian cities. Client and server communicate through TCP/IP sockets and a custom JSON protocol, without any networking framework.

University project for the Concurrency and Connectivity course (TEC 502) at the State University of Feira de Santana (UEFS), Brazil, developed in 2024 by Davi Jatobá Galdino and Gabriel Sena Barbosa.

## Features

- Finds the 10 shortest routes between two cities, direct or with connections.
- Buys a complete route and updates the tickets of each leg.
- Serves several clients at the same time, with one thread per connection.
- Tkinter interface built from the server's responses.
- Client simulator, with no interface, for tests with several containers.

## Tech stack

Python, `socket`, `threading`, Tkinter, NetworkX, Docker and Docker Compose.

## Protocol

Each request opens a connection, receives a response and closes. The client sends the method and its data:

```json
{
  "method": "trechos_disponiveis",
  "data": { "origem": "São Paulo", "destino": "Rio de Janeiro" }
}
```

| Method | Description |
| --- | --- |
| `menu_principal` | Returns the main screen |
| `escolher_destino` | Returns the origin and destination selection |
| `trechos_disponiveis` | Lists the routes between the two cities |
| `comprar_rota` | Buys the chosen route |

The server responds with `page_layout`, the list of buttons, selects and messages that the client must display.

## How to run

### With Docker

Starts the server and six simulated clients:

```bash
cd VendePass
docker compose up --build
```

### With the graphical interface

Requires Python 3 with Tkinter. Start the server:

```bash
pip install networkx
cd VendePass/servidor
python servidor.py
```

The terminal shows the server's IP and port. In another terminal, open the client and enter them:

```bash
cd VendePass/cliente
python cliente.py
```

Tickets are saved in `distancias.plk`. To restore the initial amounts, delete this file and restart the server.

## Project structure

```text
.
├── VendePass/           # Final system
│   ├── cliente/         # Graphical interface and simulator
│   └── servidor/        # Server, routes and purchase rules
├── cliente-servidor/    # Communication prototypes
├── Trecho/              # Route search prototype
└── docs/                # Project report
```

The [full report](docs/relatorio.md), in Portuguese, describes the design decisions and tests.
