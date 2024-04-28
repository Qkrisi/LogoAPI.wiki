# LogoApi használata C nyelven

A C könyvtár használatához töltsük le az alábbi fájlokat:

- [CLogo.h](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.h)
- [CLogo.c](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.c)

Importálás (`#include "CLogo.h"`) után implementáljuk az alábbi függvényeket a kapcsolathoz használt könyvtárnak megfelelően (pontos definíciók lejjebb):
- `LogoAvailable_C`: Van-e olvasandó adat?
- `LogoRead_C`: Adat olvasása (fogadása)
- `LogoWrite_C`: Adat (üzenet) írása (küldése)

A kapcsolat létrehozásához használjuk a `LogoData` struktúrát (`create_logo_data()`)!

Az alábbi példa létrehoz egy klienst, kiad egy `elõre 50` utasítást a lap1-en lévő teknőcnek, majd 10 másodperc múlva bezárja a kapcsolatot (közben pedig kiír minden esetleges üzenetet a szervertől).

```c
#include <stdio.h>
#include <time.h>
#include "CLogo.h"

int LogoAvailable_C(LogoData* logoData) {/*...*/}
size_t LogoRead_C(LogoData* logoData, char* buffer, size_t length) {/*...*/}
void LogoWrite_C(LogoData* logoData, const char* msg, size_t length) {/*...*/}

void OnMessage(LogoData* logoData, const char* sender, MessageTypeReceive messageType, const char* message)
{
	printf("[%s] %s\n", sender, message);
	
	char response[1024];
	sprintf(response, "[ACK] %s", message);
	logo_send_message_single(logoData, SND_MESSAGE, response, sender);
}

int main(void)
{
	/*TCP kapcsolat létrehozása*/
	
	LogoData logoData = create_logo_data("CKliens");
	logoData.OnMessage = OnMessage;
	
	logo_join(&logoData);
	logo_send_message_single(&logoData, SND_COMMAND, "lap1't1'elõre 50", logo_server(&logoData));
	
	clock_t start = clock();
	int elapsed = 0;
	while(elapsed < 10)
	{
		logo_update(&logoData);
		elapsed = (clock() - start) / CLOCKS_PER_SEC;
	}
	
	logo_free(&logoData);
	
	/*TCP kapcsolat bezárása*/
	return 0;
}
```

# Felhasználó által implementálandó függvények

```c
int LogoAvailable_C(LogoData* logoData);
```

Ellenőrzi, hogy van-e a bejövő TCP üzenet

Visszatérési érték: 1, ha van olvasandó adat, különben 0

**Paraméterek:**
| Név      | Típus       | Leírás              |
|----------|-------------|---------------------|
| logoData | `LogoData*` | LogoData referencia |

****

```c
size_t LogoRead_C(LogoData* logoData, char* buffer, size_t length);
```

Bejövő TCP üzenet olvasása

Visszatérési érték: A beolvasott bájtok száma

**Paraméterek:**
| Név      | Típus       | Leírás                                      |
|----------|-------------|---------------------------------------------|
| logoData | `LogoData*` | LogoData referencia                         |
| buffer   | `char*`     | A buffer, amibe a beolvasott bájtokat írjuk |
| length   | `size_t`    | `buffer` hossza                             |

****

```c
void LogoWrite_C(LogoData* logoData, const char* msg, size_t length);
```

TCP üzenet küldése

**Paraméterek:**
| Név      | Típus         | Leírás                        |
|----------|---------------|-------------------------------|
| logoData | `LogoData*`   | LogoData referencia           |
| msg      | `const char*` | Az elküldendő üzenet tartalma |
| length   | `size_t`      | `msg` hossza                  |


****

# API Referencia

## LogoData struktúra

Kommunikációt biztosító értékeket tároló struktúra.

****

```c
char* OriginalName;
```

A kért név (null végződés)

Ezzel a névvel fog a kliens csatlakozni a szerverhez - a szerver által adott név változhat duplikált név esetén -> `Name`

****

```c
char* Name;
```

A szerver által kiosztott név (null végződés)

****

```c
size_t BufferSize;
````

A kommunikációhoz használt bufferek mérete (alapérték 1024 - `create_logo_data`).

****

```c
int Connected;
```

1, ha a kapcsolat aktív, különben 0

****

```c
char** Clients;
```

A kapcsolatban jelen lévő szereplők nevei (a nevek null végződésűek)

1. kliens (0. index) = szerver

****

```c
size_t NumClients;
```

A kapcsolatban jelen lévő szereplők száma (`Clients` hossza)

****

```c
void (*OnMessage)(struct LogoData*, const char*, MessageTypeReceive, const char*);
```

Meghívott procedúra, amikor üzenet érkezett a kliens számára.

**Paraméterek:**

| Név (minta) | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData referencia                                                    |
| sender      | `const char*`                | A feladó kliens neve (null végződés)                                   |
| messageType | `MessageTypeReceive` (`int`) | A beérkező üzenet típusa (`MessageTypeReceive` enumráció egyik értéke) |
| message     | `const char*`                | A beérkező üzenet tartalma (null végződés)                             |

****

## Enumerációk

### MessageTypeSend

Kimenő üzenetek típusainak enumerációja

| Név               | Érték (hex) | Leírás                                                                                                |
|-------------------|-------------|-------------------------------------------------------------------------------------------------------|
| SND_MESSAGE       | 0x57        | Egyszerű üzenet (a háló objektum `haFogad` eseményét hívja meg)                                       |
| SND_COMMAND       | 0x52        | Végrehajtandó parancs (hibaüzenetet kap vissza, ha `Végrehajtható` nincs bejelölve a háló objektumon) |
| SND_RESULT        | 0x4C        | Függvény visszatérési értéke (Imagine-beli `eredmény` megfelelője)                                    |
| SND_JOIN          | 0x61        | Csatlakozási kérelem (használjuk a `logo_join` függvényt!)                                            |
| SND_QUERY_CLIENTS | 0x55        | Kliensek nevének lekérdezése (használjuk a `logo_update_clients` függvényt!)                          |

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

```c
LogoData create_logo_data(char* name);
```

`LogoData` érték készítése, alapértékek beállítása

Visszatérési érték: A kész `LogoData` érték

**Paraméterek:**

| Név | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| name        | `char*`                      | A kliens (null végződésű) neve (`OriginalName`)                        |

****

```c
void logo_free(LogoData* logoData);
```

`logoData` által használt memóriafoglalatok felszabadítása

**Paraméterek:**

| Név | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData referencia                                                    |

****

```c
void logo_reset(LogoData* logoData);
```

`logoData` értékei visszaállítása újracsatlakozáshoz

**Paraméterek:**

| Név | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData referencia                                                    |


****

```c
void logo_send_message(LogoData* logoData, MessageTypeSend messageType, const char* message, const char** clients, size_t numClients);
```

Üzenet küldése a megadott klienseknek (lehet a szervernek is)

**Paraméterek:**

| Név | Típus                     | Leírás                                                       |
|-------------|---------------------------|--------------------------------------------------------------|
| logoData    | `LogoData*`               | LogoData referencia                                          |
| messageType | `MessageTypeSend` (`int`) | Az üzenet típusa (`MessageTypeSend` enumeráció egyik értéke) |
| message     | `const char*`             | Az üzenet tartalma (null végződés)                           |
| clients     | `const char**`            | A címzett kliensek nevei (a nevek null végződésűek)          |
| numClients  | `size_t`                  | A címzett kliensek száma (`clients` hossza)                  |

****

```c
void logo_send_message_single(LogoData* logoData, MessageTypeSend messageType, const char* message, const char* client);
```

Üzenet küldése 1 kliensnek (lehet a szerver is)

**Paraméterek:**

| Név | Típus                     | Leírás                                                       |
|-------------|---------------------------|--------------------------------------------------------------|
| logoData    | `LogoData*`               | LogoData referencia                                          |
| messageType | `MessageTypeSend` (`int`) | Az üzenet típusa (`MessageTypeSend` enumeráció egyik értéke) |
| message     | `const char*`             | Az üzenet tartalma (null végződés)                           |
| client      | `const char**`            | A címzett kliens neve (a nevek null végződés)                |

****

```c
void logo_join(LogoData* logoData);
```

Csatlakozási kérelem küldése a szervernek

Sikeres csatlakozás után a kliensek nevei is le lesznek kérdezve automatikusan.

**Paraméterek:**

| Név | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData referencia                                                    |

****

```c
void logo_update_clients(LogoData* logoData);
```

Kliensek neveinek lekérdezése a szervertől

**Paraméterek:**

| Név | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData referencia                                                    |

****

```c
void logo_update(LogoData* logoData);
```

Új üzenetek lekérdezése és feldolgozása - rendszeres meghívást igényel

**Paraméterek:**

| Név | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData referencia                                                    |

****

```c
const char* logo_server(LogoData* logoData);
```

Visszatérési érték: A szerver neve (null végződés)

**Paraméterek:**

| Név | Típus                        | Leírás                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData referencia                                                    |

****

```c
size_t logo_to_string_C(const char* str, char* destination, size_t length);
```

Szöveg átalakítása Imagine-ben paraméterként használható szöveggé (pl. `A B C` -> `"A\ B\ C`)

Visszatérési érték: Az átalakított szöveg hossza

**Paraméterek:**

| Név         | Típus         | Leírás                                                                             |
|-------------|---------------|------------------------------------------------------------------------------------|
| str         | `const char*` | Az átalakítandó szöveg                                                             |
| destination | `char*`       | A buffer, amibe az átalakított szöveg írva lesz<br>Hossza legalább `length * 2 + 1` |
| length      | `size_t`      | `str` hossza                                                                       |
