# Java MCP Server Example

This repository contains an example of a Java server implementing the Model Context Protocol (MCP). It includes a basic shopping list example.

## Project Structure

- `src/main/java`: Contains the main Java source code.
- `src/main/resources`: Contains application resources like properties files.
- `model-context-protocol/shoppinglist/starter-stdio-server`: Seems to be related to a shopping list MCP server example.

## Getting Started

Open your terminal in the project's root directory and run:

```bash
./mvnw spring-boot:run
```

(Or `mvn spring-boot:run` if you don't have the Maven wrapper, or use your IDE's run command).

You should see some Spring Boot startup logs (which will be minimal on the console due to our `application.properties` settings). If there are no major errors, your MCP server is running and waiting for an MCP client to connect via STDIO.

add below settings to your MCP server on visual studio code's extension.

```json
{
  "servers": {
    "shopping-list-server": {
      "type": "stdio",
      "command": "java",
      "args": [
        "-jar",
        "D:/Projects/GenAI Projects/spring-boot-mcp-server-example-main/target/mcp-shopping-list-0.0.1-SNAPSHOT.jar"
      ]
    }
  },
  "inputs": []
}
```
