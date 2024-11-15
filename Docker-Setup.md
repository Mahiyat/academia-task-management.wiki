# Setting up Docker Desktop and Docker Compose

## Prerequisites
- **Operating System**: Windows 10/11 (Pro, Enterprise, or Education), macOS, or a supported Linux distribution.
- **Hardware**: 
  - Windows/macOS: 4GB+ RAM
  - Linux: Check Docker's official documentation for specific requirements.
- **Virtualization**: Ensure that virtualization is enabled in your BIOS/UEFI settings.

---

## Step 1: Install Docker Desktop

### For Windows:
1. Download the Docker Desktop installer from the [official Docker website](https://www.docker.com/products/docker-desktop).
2. Run the installer and follow the on-screen instructions.
3. After installation:
   - Start Docker Desktop.
   - Sign in with a Docker Hub account or create one if needed.

### For macOS:
1. Download the Docker Desktop DMG file from the [official Docker website](https://www.docker.com/products/docker-desktop).
2. Open the downloaded file and drag the Docker Desktop icon into the `Applications` folder.
3. Launch Docker Desktop and sign in to your Docker Hub account.

### For Linux:
1. Install Docker Engine by following the instructions for your distribution on the [Docker Linux documentation page](https://docs.docker.com/engine/install/).
2. Install `docker-compose` (often included with recent Docker installations):
   ```bash
   sudo apt-get install docker-compose-plugin
   ```

---

## Step 2: Verify Docker Installation
1. Open a terminal or command prompt.
2. Run:
   ```bash
   docker --version
   ```
   This should return the installed Docker version.
3. Check Docker Compose:
   ```bash
   docker compose version
   ```

---

## Step 3: Set Up Docker Compose

### Creating a `docker-compose.yml` File
1. Create a project folder and navigate to it:
   ```bash
   mkdir my-docker-project
   cd my-docker-project
   ```
2. Create a `docker-compose.yml` file in the folder:
   ```yaml
   version: '3.8'

   services:
     web:
       image: nginx:latest
       ports:
         - "8080:80"
     app:
       image: python:3.9-slim
       volumes:
         - ./app:/app
       working_dir: /app
       command: python app.py
   ```
   This configuration sets up two services: a web server (nginx) and a Python application.

---

## Step 4: Running Docker Compose
1. Start your services:
   ```bash
   docker-compose up
   ```
   Use the `-d` flag to run in detached mode:
   ```bash
   docker-compose up -d
   ```

2. Stop services:
   ```bash
   docker-compose down
   ```

---

## Additional Commands
- List all running containers:
  ```bash
  docker ps
  ```
- View logs for a service:
  ```bash
  docker-compose logs
  ```
- Restart services:
  ```bash
  docker-compose restart
  ```

---

## Resources
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Reference](https://docs.docker.com/compose/)
