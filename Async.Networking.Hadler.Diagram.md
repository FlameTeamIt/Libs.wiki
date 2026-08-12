## Диаграмма классов

```mermaid
---
  config:
    class:
      hideEmptyMembersBox: true
---
classDiagram
    class Handler {
        +Handle pushUdp()
        +Handle pushTcp()
        -Internal *internal
    }
    class Internal {
        -Udp udp
        -Tcp tcp
        -Registrar registrar
        -Workers workers
    }
    class Udp {
        -udp::Storage storage
    }
    namespace udp {
        class udp.Storage["Storage"] {
            -HandlerEndpointUdpData~Servers~ servers
            -HandlerEndpointUdpData~Clients~ clients
        }
        class udp.HandlerEndpointUdpData~Container~["HandlerEndpointUdpData &lt; typename Container &gt; "] {
            +templates::UniquePointer~Container~ container
        }
    }
    namespace tcp {
        class tcp.Storage["Storage"] {
        }
    }
    Handler --o Internal

    Internal --o Udp
    Internal --o Tcp
    Internal --o Workers

    Udp --o udp.Storage

    udp.Storage --o udp.HandlerEndpointUdpData : Servers, Clients

    Tcp --o tcp.Storage
```