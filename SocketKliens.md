# SocketKliens (C++)

A `SocketLogoClient` osztály [Unix socketet](https://man7.org/linux/man-pages/man2/socket.2.html), vagy a [Winsock*](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2) könyvtárat használva létesít kapcsolatot a szerverrel, így azt nem kell nekünk létrehozni manuálisan.

\* Winsock (Windows rendszerhez) használatához definiáljuk a `WINSOCK` előfordító szimbólumot!

A [szükséges C++ könyvtárak](https://github.com/Qkrisi/LogoAPI/wiki/C--) mellé töltsük le az alábbi fájlokat:

- [Clients/SocketLogoClient.hpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/Clients/SocketLogoClient.hpp)
- [Clients/SocketLogoClient.cpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/Clients/SocketLogoClient.cpp)

A használathoz importáljuk `SocketLogoClient.hpp`-t (`#include "Clients/SocketLogoClient.hpp`)

`SocketLogoClient::Connect` használatával tudunk csatlakozni, `SocketLogoClient::Stop` használatával pedig bontani tudjuk a kapcsolatot a szerverrel.

Az alábbi példa létrehoz egy klienst, kiad egy `elõre 50` utasítást a lap1-en lévő teknőcnek, majd 10 másodperc múlva bezárja a kapcsolatot (közben pedig kiír minden esetleges üzenetet a szervertől).

```cpp
#include <iostream>
#include <time.h>

#include "Clients/SocketLogoClient.hpp"

void OnMessage(LogoClient* client, const String& sender, MessageTypeReceive messageType, const String& message) {
    std::cout << '[' << sender << "] " << message << std::endl;
    client->SendMessage(SND_MESSAGE, "[ACK] " + message, sender);
}

int main() {
    SocketLogoClient logoClient("CPPKliens", OnMessage);
    if(!logoClient.Connect("127.0.0.1", 51)) {
        std::cout << "Sikertelen csatlakozás" << std::endl;
        return 0;
    }

    logoClient.SendMessage(SND_COMMAND, "lap1't1'e 50", logoClient.GetServerName());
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

# API Referencia

## SocketLogoCLient osztály

TCP/IP kapcsolatot teremt a program és az Imagine között.

Örökíti a [LogoClient](https://github.com/Qkrisi/LogoAPI/wiki/C--#logoclient-oszt%C3%A1ly) osztályt, így a kommunikáció használati módja (konstruktorok, függvények) ugyanaz.

****

```cpp
int Connect(const char* host, uint16_t port = 51);
int Connect(const String& host, uint16_t port = 51);
```

Csatlakozás a szerverhez (sikeres csatlakozás után automatikusan küld csatlakozási kérelmet is)

Visszatérési érték: 1, ha a csatlakozás sikeres, különben 0

**Paraméterek:**
| Név  | Típus                            | Leírás                               |
|------|----------------------------------|--------------------------------------|
| host | `const char*`<br>`const String&` | A szerver IP-címe                    |
| port | `uint16_t`                       | A szerver portja (alapállapotban 51) |

****

```cpp
void Stop();
```

Kapcsolat bontása és socket felszabadítása
