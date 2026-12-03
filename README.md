# C++ File Manager

A terminal-based utility for practicing filesystem operations, text manipulation and compression.

## Requirements

C++17 compiler, zlib and OpenSSL development headers.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/file-manager-cpp.git
cd file-manager-cpp
# Debian/Ubuntu: sudo apt install g++ make zlib1g-dev libssl-dev
g++ -std=c++17 src/main.cpp -o filemanager -lz -lcrypto
./filemanager
```

## Features and usage

The menu supports creating, writing, reading, deleting, editing lines, listing, searching, renaming, compressing and backing up files. Options 11 and 12 are encryption/decryption placeholders; 13 exits.

## Project structure

src/main.cpp — implementation; makefile — build configuration; filemanager — checked-in binary (prefer rebuilding).

## Limitations and development notes

Encryption and decryption are not implemented. Work in a disposable directory: operations can modify or delete existing files. Do not treat backups or compression as encryption.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
