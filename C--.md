# LogoApi használata C++ nyelven

A C++ könyvtár használatához töltsük le az alábbi fájlokat:

- [CLogo.h](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.h)
- [CLogo.c](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.c)
- [CLogo++.hpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo++.hpp)
- [CLogo++.cpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo++.cpp)

Importálás (`#include "CLogo++.hpp"`) után implementáljuk az alábbi függvényeket a kapcsolathoz használt könyvtárnak megfelelően (pontos definíciók lejjebb):
- `LogoAvailable_CXX`: Van-e olvasandó adat?
- `LogoRead_CXX`: Adat olvasása (fogadása)
- `LogoWrite_CXX`: Adat (üzenet) írása (küldése)

Ez a lépés kihagyható, ha használjuk a [SocketLogoClient](https://github.com/Qkrisi/LogoAPI/wiki/SocketKliens) osztályt!

A kapcsolat létrehozásához használjuk a `LogoClient` osztályt!

Az alábbi példa létrehoz egy klienst, kiad egy `elõre 50` utasítást a lap1-en lévő teknőcnek, majd 10 másodperc múlva bezárja a kapcsolatot (közben pedig kiír minden esetleges üzenetet a szervertől).

```cpp
#include <iostream>
#include <time.h>
#include "CLogo++.hpp"

int LogoAvailable_CXX(LogoClient* logoClient) {/*...*/}
size_t LogoRead_CXX(LogoClient* logoClient, char* buffer, size_t length) {/*...*/}
void LogoWrite_CXX(LogoClient* logoClient, const char* msg, size_t length) {/*...*/}

void OnMessage(LogoClient* client, const String& sender, MessageTypeReceive messageType, const String& message)
{
	std::cout << '[' << sender << "] " << message << std::endl;
	client->SendMessage(SND_MESSAGE, "[ACK] " + message, sender);
}

int main()
{
	/*TCP kapcsolat létrehozása*/

	LogoClient logoClient("CPPKliens", OnMessage);
	
	logoClient.Join();
	logoClient.SendMessage(SND_COMMAND, "lap1't1'elõre 50", logoClient.GetServerName());
	
	clock_t start = clock();
	int elapsed = 0;
	while(elapsed < 10)
	{
		logoClient.Update();
		elapsed = (clock() - start) / CLOCKS_PER_SEC;
	}
	
	/*TCP kapcsolat bezárása*/
	
	return 0;
}
```

# Felhasználó által implementálandó függvények

```cpp
int LogoAvailable_CXX(LogoClient* logoClient);
```

Ellenőrzi, hogy van-e a bejövő TCP üzenet

Visszatérési érték: 1, ha van olvasandó adat, különben 0

**Paraméterek:**
| Név      | Típus       | Leírás              |
|----------|-------------|---------------------|
| logoClient | `LogoClient*` | LogoClient referencia |

****

```cpp
size_t LogoRead_CXX(LogoClient* logoClient, char* buffer, size_t length);
```

Bejövő TCP üzenet olvasása

Visszatérési érték: A beolvasott bájtok száma

**Paraméterek:**
| Név      | Típus       | Leírás              |
|----------|-------------|---------------------|
| logoClient | `LogoClient*` | LogoClient referencia |
| buffer   | `char*`     | A buffer, amibe a beolvasott bájtokat írjuk |
| length   | `size_t`    | `buffer` hossza                             |

****

```cpp
void LogoWrite_CXX(LogoClient* logoClient, const char* msg, size_t length);
```

TCP üzenet küldése

**Paraméterek:**
| Név      | Típus       | Leírás              |
|----------|-------------|---------------------|
| logoClient | `LogoClient*` | LogoClient referencia |
| msg      | `const char*` | Az elküldendő üzenet tartalma |
| length   | `size_t`      | `msg` hossza                  |

****

# API Referencia

## String osztály

Arduino használata esetén (az `ARDUINO` szimbólum definiálva van) [String](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/), különben [std::string](https://cplusplus.com/reference/string/string/)

## LogoClient osztály

Objektum a kommunikáció kezelésére

****

```cpp
explicit LogoClient::LogoClient(char* name, size_t bufferSize = 1024);
explicit LogoClient::LogoClient(String name, size_t bufferSize = 1024);
LogoClient::LogoClient(char* name, void (*onMessage)(LogoClient*, const char*, MessageTypeReceive, const char*), size_t bufferSize = 1024);
LogoClient::LogoClient(String name, void (*onMessage)(LogoClient*, const String&, MessageTypeReceive, const String&), size_t bufferSize = 1024);
```

LogoClient konstruktor

**Paraméterek:**
| Név        | Típus                 | Leírás                                                         |
|------------|-----------------------|----------------------------------------------------------------|
| name       | `char*`<br>`String` | A kliens neve                                                  |
| onMessage  | Procedúra mutató      | Mutató a procedúrára, amit meg lesz hívva bejövő üzenet esetén |
| bufferSize | `size_t`              | A kommunikációhoz használt bufferek mérete (alapérték 1024)    |

**`onMessage` paraméterei:**
| Név (minta) | Típus                              | Leírás                                                                |
|-------------|------------------------------------|-----------------------------------------------------------------------|
| logoClient  | `LogoClient*`                      | LogoClient referencia                                                 |
| sender      | `const char*`<br>`const String&` | A feladó kliens neve (null végződés)                                  |
| messageType | `MessageTypeReceive` (`int`)         | A bejövő üzenet típusa (`MessageTypeReceive` enumeráció egyik értéke) |
| message     | `const char*`<br>`const String&` | A bejövő üzenet tartalma (null végződés)                              |

****

```cpp
enum LogoClient::OnMessageMode;
```

`OnMessage` használt értéke (procedúramutató típusa)

Állítani csak a mutatótípus megvlátoztatásakor kell.

**Lehetséges értékek:**
| Név          | Érték | Leírás                                                        |
|--------------|-------|---------------------------------------------------------------|
| LogoClient::MSGMODE_NONE | 0     | Nincs procedúra meghívva üzenet esetén                        |
| LogoClient::MSGMODE_CHAR | 1     | `const char*` típusú kliensnevet és üzenetet váró procedúra   |
| LogoClient::MSGMODE_STR  | 2     | `const String&` típusú kliensnevet és üzenetet váró procedúra |

****

```cpp
union {
	void (*OnMessageChar)(LogoClient*, const char*, MessageTypeReceive, const char*);
	void (*OnMessageStr)(LogoClient*, const String&, MessageTypeReceive, const String&);
} LogoClient::OnMessage;
```

Procedúramutató a meghívandó eljárásra beérkező üzenet esetén

**Paraméterek:**
| Név (minta) | Típus                              | Leírás                                                                |
|-------------|------------------------------------|-----------------------------------------------------------------------|
| logoClient  | `LogoClient*`                      | LogoClient referencia                                                 |
| sender      | `const char*`<br>`const String&` | A feladó kliens neve (null végződés)                                  |
| messageType | `MessageTypeReceive` (`int`)         | A bejövő üzenet típusa (`MessageTypeReceive` enumeráció egyik értéke) |
| message     | `const char*`<br>`const String&` | A bejövő üzenet tartalma (null végződés)                              |

**Használt procedúramutató típusa:**
| Név           | `OnMessageMode` várt értéke |
|---------------|-----------------------------|
| OnMessageChar | MSGMODE_CHAR                |
| OnMessageStr  | MSGMODE_STR                 |

****

```cpp
void LogoClient::SendMessage(MessageTypeSend messageType, const char* message, const char** clients, size_t numClients);
void LogoClient::SendMessage(MessageTypeSend messageType, const char* message, const char* client);
void LogoClient::SendMessage(MessageTypeSend messageType, const String& message, String* clients, size_t numClients);
void LogoClient::SendMessage(MessageTypeSend messageType, const String& message, String client);
```

Üzenet küldése 1 vagy több kliensnek (lehet a szerver is)

**Paraméterek:**
| Név         | Típus                            | Leírás                                                          |
|-------------|----------------------------------|-----------------------------------------------------------------|
| messageType | `MessageTypeSend` (`int`)        | Az üzenet típusa (`MessageTypeSend` enumeráció egyik értéke)    |
| message     | `const char*`<br>`const String&` | Az üzenet tartalma (null végződés)                              |
| clients     | `const char**`<br>`String*`      | A címzett kliensek (null végződésű) nevei (több címzett esetén) |
| numClients  | `size_t`                         | Több címzett esetén a címzett kliensek száma (`clients` hossza) |
| client      | `const char*`<br>`String`        | A címzett kliens (null végződésű) neve (1 címzett esetén)                        |

****

```cpp
void LogoClient::Join();
```

Csatlakozási kérelem küldése

Sikeres csatlakozás után a kliensek nevei is le lesznek kérdezve automatikusan.

****

```cpp
void LogoClient::UpdateClients();
```

Kliensek neveinek lekérdezése a szervertől

****

```cpp
void LogoClient::Update();
```

Új üzenetek lekérdezése és feldolgozása - rendszeres meghívást igényel

****

```cpp
int LogoClient::Connected();
```

Visszatérési érték: 1, ha a kapcsolat aktív, különben 0

****

```cpp
String LogoClient::GetName();
```

Visszatérési érték: A kliens szerver által kiosztott neve

****

```cpp
String LogoClient::GetServerName();
```

Visszatérési érték: A szerver neve

****

```cpp
String LogoClient::GetClient(int clientIndex);
```

Visszatérési érték: `clientIndex` indexű kliens neve (szerver neve, ha `clientIndex` = 0)

**Paraméterek:**
| Név         | Típus                            | Leírás                                                          |
|-------------|----------------------------------|-----------------------------------------------------------------|
| clientIndex | `int`        | A lekérdezendő kliens indexe    |

****

```cpp
size_t LogoClient::GetNumClients();
```

Visszatérési érték: A kapcsolatban jelen lévő kliensek száma

****

## Enumerációk (CLogo.h)

### MessageTypeSend

Kimenő üzenetek típusainak enumerációja

| Név               | Érték (hex) | Leírás                                                                                                |
|-------------------|-------------|-------------------------------------------------------------------------------------------------------|
| SND_MESSAGE       | 0x57        | Egyszerű üzenet (a háló objektum `haFogad` eseményét hívja meg)                                       |
| SND_COMMAND       | 0x52        | Végrehajtandó parancs (hibaüzenetet kap vissza, ha `Végrehajtható` nincs bejelölve a háló objektumon) |
| SND_RESULT        | 0x4C        | Függvény visszatérési értéke (Imagine-beli `eredmény` megfelelője)                                    |
| SND_JOIN          | 0x61        | Csatlakozási kérelem (használjuk a `LogoClient::Join` függvényt!)                                            |
| SND_QUERY_CLIENTS | 0x55        | Kliensek nevének lekérdezése (használjuk a `LogoClient::UpdateClients` függvényt!)                          |

### MessageTypeReceive

Bejövő üzenetek típusainak enumerációja

| Név         | Érték (hex) | Leírás                                                             |
|-------------|-------------|--------------------------------------------------------------------|
| RCV_MESSAGE | 0x77        | Egyszerű üzenet                                                    |
| RCV_COMMAND | 0x72        | Végrehajtandó parancs                                              |
| RCV_RESULT  | 0x6C        | Függvény visszatérési értéke (Imagine-beli `eredmény` megfelelője) |
| RCV_JOINED  | 0x62        | Sikeres csatlakozás (`logo_update` kezeli)                         |
| RCV_CLIENTS | 0x76        | Válasz `SND_QUERY_CLIENTS`-re (`logo_update` kezeli)               |

## Függvények

```cpp
String logo_to_string_CXX(const String& str);
```

Szöveg átalakítása Imagine-ben paraméterként használható szöveggé (pl. `A B C` -> `"A\ B\ C`)

Visszatérési érték: Az átalakított szöveg

**Paraméterek:**

| Név | Típus           | Leírás                 |
|-----|-----------------|------------------------|
| str | `const String&` | Az átalakítandó szöveg |
