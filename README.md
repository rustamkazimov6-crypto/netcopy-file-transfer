# Network File Transfer

A 3-component TCP file transfer system in Python with MD5 checksum verification.

## How It Works

1. **Client** computes MD5 hash of the file, sends the file to the server, then registers the checksum with the checksum server
2. **Server** receives and saves the file, then independently queries the checksum server to verify integrity
3. **Checksum Server** stores checksums with TTL expiry and handles concurrent connections via threading

## Features

- MD5 integrity verification after every transfer
- Checksum server with expiring entries and thread-safe in-memory storage
- Concurrent connections via threading + lock
- Outputs `CSUM OK` or `CSUM CORRUPTED`

## Tech Stack

Python, TCP sockets, hashlib (MD5), threading

## How to Run

Start checksum server:
```
python checksum_srv.py <host> <port>
```
Start file server:
```
python netcopy_srv.py <srv_host> <srv_port> <checksum_host> <checksum_port> <file_id> <output_path>
```
Run client:
```
python netcopy_cli.py <srv_host> <srv_port> <checksum_host> <checksum_port> <file_id> <filepath>
```

## Author

Rustam Kazimov - [github.com/rustamkazimov6-crypto](https://github.com/rustamkazimov6-crypto)
