# Overview

openfsd consists of two modules ran as separate processes:
1. The FSD server itself
2. An HTTP server running a REST API and a basic frontend

FSD conventionally listens on port 6809/tcp. Sweatbox clients connect to 6810/tcp. Openfsd makes no distinction between a "normal" and "sweatbox" connection—they are both treated identically. You may configure as many listen addresses as you'd like.

The FSD server module exposes a lightweight HTTP server allowing a separate REST HTTP server process to obtain real-time information on the network e.g. as who is currently connected, kicking users, etc. The API for this system is proprietary and is not designed to be interacted with directly by the end-user.

# Docker

A sample compose file is provided, orchestrating a complete openfsd deployment utilizing an SQLite database shared by both processes. Most people running a small server should consider using this deployment scheme, ensuring that they periodically back up the SQLite `.db` file.

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/renorris/openfsd.git
   cd openfsd
   ```

2. **Start with Docker Compose**:
   ```bash
   docker-compose up -d
   ```

# Windows

## Option 1: Docker Desktop

Windows users may run the above Docker Compose deployment via Docker Desktop. After installing Docker Desktop, download the openfsd repository and navigate to the root directory. Run the same command `docker-compose up -d`.

## Option 2: Batch File

A batch file is provided to run a simple openfsd server using SQLite for persistent storage. Simply download the batch file, place it in the folder you would like the database file to reside, and run it.