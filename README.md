# Config Server for Demo Dynamic Logger

A simple Spring Cloud Config Server for testing the auto-refresh feature of the configurable-logger library.

## Quick Start

1. **Start the server:**
   ```bash
   mvn spring-boot:run
   ```

2. The server will start on port **8888**

3. **Test it:**
   ```bash
   curl http://localhost:8888/demo-dynamic-logger/default
   ```

## Configuration Files

Configuration files are stored in the `config-repo/` directory:
- `demo-dynamic-logger.yml` - Configuration for the demo application

Edit files in `config-repo/` to change configuration, then refresh the client application.

## How It Works

1. Config Server serves configuration from `config-repo/` directory
2. Demo application (`demo-dynamic-logger`) connects to this server
3. When you edit configuration files and call `/actuator/refresh`, the library automatically reloads

## Usage with Demo Application

1. Start this Config Server (port 8888)
2. Start the demo application (port 8080)
3. Edit `config-repo/demo-dynamic-logger.yml`
4. Call `POST http://localhost:8080/actuator/refresh`
5. Library auto-reloads configuration! ✨

