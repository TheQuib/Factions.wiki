# Setup & Installation

Factions is designed to run on Linux. Docker is the recommended method for ease of use and portability. A local run option is also available.

---

## Docker (Recommended)

### Requirements

- [Docker Engine](https://docs.docker.com/engine/install/) installed on your system

### Steps

1. Clone the repository:

```bash
git clone https://github.com/TheQuib/Factions
cd Factions
```

2. Create the database file:

```bash
touch factions.db
```

3. Start the container:

```bash
docker compose up -d
```

4. Open your browser to [http://localhost:8000](http://localhost:8000).

### Building the Image Locally

If you prefer to build the Docker image yourself rather than pulling it:

```bash
docker compose up -d --build
```

### Stopping Factions

```bash
docker compose down
```

---

## Running Locally

### Requirements

- Python 3.12 or newer

### Steps

1. Clone the repository:

```bash
git clone https://github.com/TheQuib/Factions
cd Factions
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Create the database file:

```bash
touch factions.db
```

4. Start the server:

```bash
./run.sh           # runs on port 8000 by default
./run.sh 8001      # specify a custom port
```

5. Open your browser to [http://localhost:8000](http://localhost:8000) (or whatever port you specified).

---

## Troubleshooting

**Port already in use?**
Pass a different port to `run.sh` or update the port mapping in `docker-compose.yml`.

**`factions.db` missing?**
The server expects the database file to exist before starting. Run `touch factions.db` from the project root.

**Docker permission errors on Linux?**
You may need to add your user to the `docker` group: `sudo usermod -aG docker $USER`, then log out and back in.
