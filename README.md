# Distributed File Sharing System

A distributed file-sharing application developed in Python using a TCP server-client architecture. The system allows multiple clients to securely upload, download, delete, and manage files through a command-line interface.

The application utilizes multithreading, TLS encryption, password authentication, chunk-based file transfers, and network performance monitoring to provide reliable and secure communication between clients and a centralized server.

Developed for CNT 3004 - Computer Networks at Florida Polytechnic University.

## Features

- TCP-based server-client communication.
- Multithreaded server supporting concurrent client connections.
- TLS 1.2+ encrypted communication.
- Secure password authentication using salted PBKDF2-HMAC-SHA256 hashing with 300,000 iterations.
- File uploading, downloading, and deletion.
- Directory listing, creation, and deletion.
- Automatic file naming based on file type.
- Chunk-based file transfers using 1 MiB chunks.
- Support for large file transfers.
- Real-time transfer progress and performance statistics.
- Dictionary-based transfer history.
- Path traversal protection.
- Active file transfer monitoring.
- Temporary `.part` files during uploads.

## Technologies

| Technology | Purpose |
|------------|---------|
| Python 3.10+ | Application development |
| TCP | Reliable network communication |
| TLS / SSL | Encrypted communication |
| OpenSSL | Certificate generation |
| JSON | Client-server messages and user storage |
| Threading | Concurrent client connections |
| PBKDF2-HMAC-SHA256 | Password hashing |
| Google Cloud Platform | Cloud server hosting |
| Git / GitHub | Version control and collaboration |

## Project Structure

```text
Distributed-File-Sharing/
├── client/
│   └── client.py
├── server/
│   ├── server.py
│   ├── client_handler.py
│   ├── performance_monitor.py
│   ├── certs/
│   ├── storage/
│   └── users.json
├── tools/
│   ├── create_user.py
│   └── generate_certificate.sh
└── README.md
```

The certificate, private key, user database, and storage directories are generated or configured during setup.

## System Architecture

The application follows a centralized server-client architecture. Multiple clients establish TCP connections to a central server, which processes requests through individual threads.

```mermaid
flowchart TD
    C1[Client 1] -->|TCP / TLS| S[Server]
    C2[Client 2] -->|TCP / TLS| S
    C3[Client 3] -->|TCP / TLS| S
    S --> H[Client Handler]
    H --> A[Authentication]
    H --> F[File Storage]
    H --> P[Performance Monitoring]
    A --> U[User Database]
    P --> T[Transfer History]
```

### Server

The server is responsible for accepting client connections, managing individual client threads, authenticating users, and processing file management requests.

### Client

The client provides a command-line interface that allows users to authenticate with the server and perform file operations. It also displays transfer progress and performance statistics.

### Network Analysis

The network analysis component records information about completed file transfers, including file size, transfer duration, transfer speed, and transfer type.

## Requirements

- Python 3.10 or newer
- OpenSSL
- Git
- Git Bash or another compatible shell for certificate generation

The application uses Python's standard library and does not require additional pip packages.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sparsh41/Computer_Networks_Project.git
cd Computer_Networks_Project
```

### 2. Generate the TLS Certificate

From the repository root, run:

```bash
bash tools/generate_certificate.sh
```

This generates the certificate and private key required for encrypted server-client communication.

### 3. Create a User Account

```bash
python tools/create_user.py student1 --database server/users.json
```

Enter a password when prompted.

Additional users can be created by repeating this command with a different username.

### 4. Start the Server

```bash
cd server
python server.py --host 127.0.0.1 --port 5000
```

Keep the server terminal running while using the client.

### 5. Connect the Client

Open a separate terminal from the repository root:

```bash
python client/client.py localhost 5000 --ca server/certs/server.crt
```

Enter the username and password created during setup.

Once authenticated, the client will display the server command prompt.

## Client Commands

| Command | Description |
|---------|-------------|
| `help` | Display available commands |
| `dir` | List server files and directories |
| `upload LOCAL_FILE` | Upload a file to the server |
| `download REMOTE_FILE` | Download a file from the server |
| `download REMOTE_FILE LOCAL_FILE` | Download a file with a specified local filename |
| `delete REMOTE_FILE` | Delete a file from the server |
| `subfolder create DIRECTORY` | Create a directory |
| `subfolder delete DIRECTORY` | Delete a directory |
| `exit` | Disconnect from the server |

### Example Usage

```text
Server> upload image.png
Server> dir
Server> download IM001.png downloaded.png
Server> subfolder create testing
Server> subfolder delete testing
Server> delete IM001.png
Server> exit
```

## File Naming Conventions

Uploaded files are automatically assigned filenames based on their file type. This provides consistent file organization and helps prevent naming conflicts.

| File Type | Prefix | Example |
|-----------|--------|---------|
| Text | TS | TS001.txt |
| Image | IM | IM001.png |
| Audio | AU | AU001.mp3 |
| Video | VD | VD001.mp4 |

Clients can use the `dir` command to identify the filenames assigned by the server.

## Network Communication Protocol

The application utilizes TCP to provide reliable and ordered data transmission between the client and server.

Control messages are encoded using UTF-8 JSON and preceded by a four-byte unsigned network-order length header. This allows the receiving application to determine the size of each incoming message.

File data is transferred separately as raw bytes using chunk-based streaming. This reduces memory consumption and allows larger files to be transferred without loading the entire file into memory.

TLS encryption protects communication when enabled.

## Security

The application implements several security mechanisms:

- TLS encryption protects network communication.
- Passwords are stored using salted PBKDF2-HMAC-SHA256 hashes.
- Invalid authentication attempts are rejected.
- File path validation prevents path traversal.
- Active transfer monitoring helps prevent deletion of files currently being processed.
- Temporary upload files help prevent incomplete transfers from being treated as completed files.

Private keys, credentials, and user databases should not be committed to the repository.

## Performance Monitoring

The application collects and displays the following metrics:

- Filename
- File size
- Transfer duration
- Upload and download speed
- Transfer type

Completed transfer information is stored in a shared dictionary named `transfer_history`. Threading locks are used to protect the dictionary from concurrent modification.

Transfer history is currently stored in memory during server execution. Permanent CSV or database storage could be implemented in the future.

## Experimental Results

The application was tested locally using image, text, audio, and video test files to evaluate transfer performance.

| File Type | File Size | Upload Time (s) | Upload Speed (MB/s) | Download Time (s) | Download Speed (MB/s) |
|-----------|-----------|-----------------|---------------------|-------------------|-----------------------|
| Image | 47.79 KB | 0.01 | 5.79 | 0.01 | 8.09 |
| Text | 25 MB | 0.09 | 278.75 | 0.17 | 150.10 |
| Audio | 512 MB | 1.49 | 344.00 | 3.09 | 165.69 |
| Video | 2 GB | 5.89 | 347.69 | 13.54 | 151.23 |

### Performance Analysis

The video test file achieved the highest upload speed at 347.69 MB/s, while the audio test file achieved the highest download speed at 165.69 MB/s.

Larger files generally achieved higher transfer speeds because communication and processing overhead may have a greater proportional impact on smaller files.

The text, audio, and video files achieved higher upload speeds than download speeds, demonstrating differences in performance depending on the direction of the file transfer.

These experiments were conducted locally. Performance may differ when utilizing a Google Cloud server.

The audio and video experiments utilized synthetic test files to evaluate file transfer capacity rather than media playback functionality.

## Functional Testing

| Test | Result |
|------|--------|
| Image upload and download | Passed |
| Text upload and download | Passed |
| Audio test file upload and download | Passed |
| Video test file upload and download | Passed |
| Directory listing | Passed |
| Subfolder creation | Passed |
| Subfolder deletion | Passed |
| Invalid authentication rejection | Passed |
| Nonexistent file rejection | Passed |
| Path traversal protection | Passed |

## Google Cloud Deployment

The server application is designed to operate on a Google Cloud Compute Engine virtual machine.

For cloud deployment:

1. Create a Compute Engine virtual machine.
2. Install Python and OpenSSL.
3. Clone the project repository.
4. Generate a TLS certificate valid for the server's IP address or hostname.
5. Create authorized user accounts.
6. Configure firewall rules to permit TCP port 5000 from authorized clients.
7. Start the server.

```bash
cd server
python server.py --host 0.0.0.0 --port 5000
```

Clients can connect remotely using:

```bash
python client/client.py SERVER_IP 5000 --ca server/certs/server.crt
```

Replace `SERVER_IP` with the server's external IP address or hostname. The client must have a trusted certificate matching the remote server's identity.

## Troubleshooting

### Certificate and Private Key Mismatch

If the server displays a `KEY_VALUES_MISMATCH` error, generate a new matching certificate and private key.

From the server directory using Git Bash:

```bash
mkdir -p certs

MSYS2_ARG_CONV_EXCL="*" openssl req -x509 -newkey rsa:2048 \
-nodes -keyout certs/local.key \
-out certs/local.crt \
-days 365 \
-subj "/CN=localhost" \
-addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

Start the server using the generated files:

```bash
python server.py --host 127.0.0.1 --port 5000 \
--cert certs/local.crt --key certs/local.key
```

Connect the client from the repository root:

```bash
python client/client.py localhost 5000 --ca server/certs/local.crt
```

### Authentication Failed

Verify that the user exists in the server's user database and that the correct password is being entered.

Create or update a test account from the repository root:

```bash
python tools/create_user.py student1 --database server/users.json
```

### Connection Refused

Verify that:

- The server is running.
- The correct IP address and port are being used.
- Firewall rules permit the connection.

### File Does Not Exist

Use the `dir` command to identify the filename assigned by the server before attempting to download or delete a file.

## Future Work

Potential improvements to the application include:

- Graphical user interface.
- Persistent CSV or database performance logging.
- System response time monitoring.
- Resumable file transfers.
- Improved upload overwrite handling.
- User-specific file access permissions.
- Improved concurrent client scalability.
- AI-based file transfer duration predictions.
- Automated performance benchmarking.

## Contributors

| Member | Responsibilities |
|--------|------------------|
| Sparsh Rangwala | Server-side development, server logic, debugging, and documentation |
| Dat Ngo | Network analysis module, performance analysis, and documentation |
| Frank Rosello | Client-side testing, client logic explanation, experimental data collection, and documentation |

## Course Information

- University: Florida Polytechnic University
- Course: CNT 3004 - Computer Networks
- Section: 1
- Semester: Fall 2026

## Conclusion

The distributed file-sharing system demonstrates the practical implementation of TCP networking, multithreading, authentication, encrypted communication, and network performance analysis. The project provides a foundation for developing secure and scalable distributed network applications.
