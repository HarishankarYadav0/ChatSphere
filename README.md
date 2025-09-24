# Peer-to-Peer Chat Application

This project is a command-line based peer-to-peer (P2P) chat application written in C++. It uses a central server for initial client discovery and connection brokering, after which clients communicate directly with each other.

## Features

*   **Centralized Discovery**: A server (`mainserver.cpp`) handles the initial handshake, registers clients, and informs them of other peers.
*   **Direct P2P Communication**: Once introduced by the server, clients (`client.cpp`) establish direct TCP connections with each other for messaging.
*   **Dynamic Network**: Clients can join and leave the chat network at any time. The server notifies all active clients of these changes.
*   **Private & Broadcast Messaging**: Users can send a message to a specific client or broadcast it to all connected clients.
*   **Multi-threaded Architecture**: Both the client and server are multi-threaded to handle multiple connections, user input, and message processing concurrently.

## How It Works

1.  **Server Initialization**: The `mainserver` is started on a specific IP and port. It listens for incoming connections from new clients.
2.  **Client Connection**: A `client` starts by connecting to the `mainserver`. Upon connecting, the client sends its own listening port number to the server.
3.  **Client Discovery**: The server assigns a unique ID (its socket descriptor) to the new client. It then notifies all previously connected clients about the new client's arrival, providing its ID and connection details.
4.  **P2P Handshake**:
    *   The existing clients receive the notification and initiate a direct TCP connection to the new client.
    *   The new client listens for and accepts these incoming connections from its peers.
5.  **Direct Messaging**: With direct connections established, all clients can now send messages to each other without involving the server. The server's only remaining role is to introduce new clients and announce disconnections.

## Prerequisites

*   A C++ compiler that supports C++11 or later (e.g., g++).
*   A POSIX-compliant operating system (like Linux, macOS, or WSL on Windows) for the socket programming APIs.

## Compilation

Open your terminal and run the following commands to compile the server and the client:

```sh
g++ -o mainserver mainserver.cpp -pthread
g++ -o client client.cpp -pthread
```

## Usage

1.  **Start the Server**
    Run the compiled server executable, providing a port number for it to listen on.

    ```sh
    ./mainserver <PORT>
    ```
    Example:
    ```sh
    ./mainserver 8080
    ```

2.  **Start the Client(s)**
    In separate terminal windows, run the client executable. Provide the server's IP address and port number.

    ```sh
    ./client <SERVER_IP> <SERVER_PORT>
    ```
    Example (if the server is on the same machine):
    ```sh
    ./client 127.0.0.1 8080
    ```
    The client will be assigned a unique ID by the server, which is displayed upon connection.

3.  **Sending Messages**
    Once connected, you can send messages from any client terminal.

    *   **To send a private message:**
        `<CLIENT_ID> <Your Message>`
        (e.g., `4 Hello Client 4!`)

    *   **To broadcast a message to all clients:**
        `1 <Your Message>`
        (e.g., `1 Hello everyone!`)

    *   **To disconnect:**
        Type `/exit` and press Enter.
