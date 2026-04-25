# Architecture Overview

Tachyon relies on a strict separation of concerns, ensuring your Minecraft servers are never weighed down by heavy database computations.

- `tachyon-service`: The standalone backend microservice (Quarkus/Java) handling gRPC, DB connections, and S3.
- `tachyon-api`: The lightweight client API.
- `tachyon-minecraft-plugin`: The Spigot/Paper implementation to connect your servers to the backend.

```mermaid
graph LR
    subgraph Minecraft Network
        P1(Plugin A) --> API(Tachyon API)
        P2(Plugin B) --> API
        API --> Core(Tachyon Core)
    end

    Core -- gRPC Streams --> Service(Tachyon Microservice)

    subgraph Backend
        Service -- Fast Cache --> Redis[(Redis)]
        Service -- Persistence --> Mongo[(MongoDB)]
        Service -- Archives --> S3[AWS S3]
    end
```
