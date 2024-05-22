# SocketClient (C++)

The `SocketLogoClient` class uses [Unix socket](https://man7.org/linux/man-pages/man2/socket.2.html) on Linux and [Winsock*](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2) on Windows systems to create the TCP connection between the client and Imagine so the user doesn't have to do it manually.

\* To use Winsock, define the `WINSOCK` preprocessor symbol!

Alongside the required files for the [LogoApi C++ library](https://github.com/Qkrisi/LogoAPI/wiki/C--_English), also download the following files into a folder called Clients:

- [Clients/SocketLogoClient.hpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/Clients/SocketLogoClient.hpp)
- [Clients/SocketLogoClient.cpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/Clients/SocketLogoClient.cpp)

Instead of CLogo++.hpp, import SocketLogoClient.hppt (`#include "Clients/SocketLogoClient.hpp`)

To establish and manage the connection, create an instance of the `SocketLogoClient` class.

Connect to the server using `SocketLogoClient::Connect` and terminate it using `SocketLogoClient::Stop`.

The following example creates a client, sends a `forward 50` command to the turtle on Page1 and closes the connection after 10 seconds (meanwhile it prints the incoming messages from the server).
```cpp
#include <iostream>
#include <time.h>

#include "Clients/SocketLogoClient.hpp"

void OnMessage(LogoClient* client, const String& sender, MessageTypeReceive messageType, const String& message) {
    std::cout << '[' << sender << "] " << message << std::endl;
    client->SendMessage(SND_MESSAGE, "[ACK] " + message, sender);
}

int main() {
    SocketLogoClient logoClient("CPPClient", OnMessage);
    if(!logoClient.Connect("127.0.0.1", 51)) {
        std::cout << "Connection failed" << std::endl;
        return 0;
    }

    logoClient.SendMessage(SND_COMMAND, "page1't1'forward 50", logoClient.GetServerName());
    clock_t start = clock();
    int elapsed = 0;
    while(elapsed < 10)
    {
        logoClient.Update();
        elapsed = (clock() - start) / CLOCKS_PER_SEC;
    }
    logoClient.Stop();

    return 0;
}
```

# API Reference

## SocketLogoCLient class

Establishes and manages the TCP/IP connection between the client program and Imagine.

Inherits the [LogoClient](https://github.com/Qkrisi/LogoAPI/wiki/C--#logoclient-oszt%C3%A1ly) class, so the communication usage (constructors, functions) is the same.

****

```cpp
int Connect(const char* host, uint16_t port = 51);
int Connect(const String& host, uint16_t port = 51);
```

Connect to the server (automatically sends a join request upon a successful connection)

Return value: 1, if the connection was sucessful, otherwise 0

**Arguments:**
| Name  | Type                            | Description                               |
|------|----------------------------------|--------------------------------------|
| host | `const char*`<br>`const String&` | The IP-address of the server                    |
| port | `uint16_t`                       | The port used by Imagine (default: 51) |

****

```cpp
void Stop();
```

Terminate the connection and dispose the underlying socket
