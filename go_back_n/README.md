# Go-Back-N ARQ – Client/Server Simulation

A small Python simulation of the **Go-Back-N** sliding-window protocol over a TCP socket on `localhost:12345`.

## Files
| File | Role |
|------|------|
| `svr.py` | Receiver (server). Accepts in-order packets, sends cumulative acknowledgements, and ignores packets chosen to be dropped. |
| `cl.py` | Sender (client). Sends packets within the window, waits for acknowledgements, and resends the whole window on timeout. |

## How to run
1. Start the receiver first:
   ```bash
   python svr.py
   ```
2. In another terminal, start the sender:
   ```bash
   python cl.py
   ```
3. Enter the prompts in the sender:
   - **Total number of packets** – how many packets to send
   - **Window size** – number of packets sent before waiting for an ACK
   - **Packets to be dropped** – space-separated packet numbers to simulate loss

## How it works
- The sender transmits every packet in the current window.
- The receiver accepts a packet only if it is the next one in order, then sends an ACK for it.
- If a packet is lost or out of order, the receiver re-sends the last ACK.
- On a timeout the sender marks the whole window to be re-sent (the "go back" step).
- The sender prints the total number of transmissions when it finishes.

## Requirements
Python 3 (standard library only: `socket`, `time`, `select`, `struct`, `json`).
