# LogoApi használata Python nyelven

A Python könyvtár használatához töltsük le a [py_logo.py](https://github.com/Qkrisi/LogoAPI/blob/master/Python/py_logo.py) fájlt!

Importálás (`import py_logo`) csináljunk egy `LogoClient` objektumot - ez lesz a kliens, ami az Imagine-ben létrehozott szerverhez fog csatlakozni.

Csatlakozáshoz használjuk a kliens objektum `connect`, üzenetküldéshez a `send_message`, kapcsolatbontáshoz pedig a `disconnect` eljárásait.

Az alábbi példa létrehoz egy klienst, kiad egy `elõre 50` utasítást a lap1-en lévő teknőcnek, majd 10 másodperc múlva bezárja a kapcsolatot (közben pedig kiír minden esetleges üzenetet a szervertől).
```py
import py_logo
import time

def on_msg(client, sender, message_type, message):
	print(f"[{sender}] {message}")
	client.send_message(py_logo.MessageTypeSend.MESSAGE, "[ACK] " + message, sender)

client = py_logo.LogoClient("PythonKliens", "localhost", 51, on_message = on_msg)
client.connect()

client.send_message(py_logo.MessageTypeSend.COMMAND, "lap1't1'elõre 50", client.server, wait = True)
time.sleep(10)
client.disconnect()
```

# API Referencia

## LogoClient osztály

Python és Imagine közti kapcsolatot kezelő osztály

Inicializálási paraméterek:

| Név          | Típus                                 | Leírás                                                                                                                                                                      |
|--------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name         | `str`                                 | A kliens neve                                                                                                                                                               |
| host         | `str`                                 | A szerver IP-címe                                                                                                                                                           |
| port         | `int`                                 | A szerver portja (alapesetben 51)                                                                                                                                           |
| on_message   | (opcionális, kulcsszó)<br>procedúra   | A meghívandó procedúra üzenet esetén (pontos definíció lejjebb)                                                                                                                                       |
| on_error     | (opcionális, kulcsszó)<br>procedúra   | A meghívandó procedúra hiba esetén (pontos definíció lejjebb)                                                                                                                                          |
| buffer_size  | (opcionális, kulcsszó)<br>`int`       | A kommunikációhoz használt bufferek mérete (alapesetben 1024)                                                                                                               |
| refresh_rate | (opcionális, kulcsszó)<br>`int`       | A csatlakozott kliensnevek frissítésének frekvenciája másodpercben (alapesetben 60)<br>Ha 1-nél kisebb értéket adunk meg, a kliensnevek nem fognak automatikusan frissülni. |

### `LogoClient.name` (property)
Típus: `str`

A kliens szerver által kapott neve (különbözhet a megadott névtől, ha már csatlakozott a szerverhez ugyanazzal a névvel egy másik kliens).

### `LogoClient.peers` (property)
Típus: `tuple[str]`

A csatlakozott kliensek nevei (beleértve a szervert és a jelenlegi klienst is)

### `LogoClient.clients` (property)
Típus: `tuple[str]`

A csatlakozott kliensek nevei (beleértve a jelenlegi klienst is)

### `LogoClient.server` (property)
Típus: `str` (`None`, ha a kapcsolat nem aktív)

A szerver neve

### `LogoClient.connected` (property)
Típus: `bool`

Igaz, ha a kapcsolat létrejött és aktív, különben hamis

### `LogoClient.closed` (property)
Típus: `bool`

Igaz, ha a kapcsolat nem aktív, különben hamis

### `LogoClient.connect()`

Kapcsolat létrehozása és csatlakozás a szerverhez (blokkol, amíg a a csatlakozás nem történik meg)

### `LogoClient.disconnect()`

Kapcsolat bontása

### `LogoClient.close()`

Kapcsolat bontása és socket bezárása

### `LogoClient.update_clients()`

Csatlakozott kliensek listájának frissítése

Ha az objektum inicializálásakor `refresh_rate` értéke legalább 1, ez automatikusan történik `refresh_rate` másodpercenként.

### `LogoClient.send_message(message_type, message, *clients, wait)`

Üzenet küldése a megadott kliens(ek)nek

**Paraméterek:**

| Név          | Típus                                      | Leírás                                                                                                                                            |
|--------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| message_type | `int`                                      | Az üzenet típusa (`MessageTypeSend` egyik értéke)                                                                                                 |
| message      | `str`                                      | Az üzenet szövege                                                                                                                                 |
| clients      | `tuple[str]` (csillagos paraméter - `str`) | A címzett kliensek nevei (lehet a szerver neve is)                                                                                                                         |
| wait         | (opcionális, kulcsszó)<br>`bool`           | Ha igaz, `send_message` blokkolja a program futását, amíg válasz nem érkezik az Imagine-től, ha hamis, a program fut tovább<br>Alapállapot: hamis |

Visszatérési érték típusa: `tuple[tuple[str, str]]` (`None`, ha `wait` hamis)

A visszatérési érték megegyezik a kliensektől kapott válaszokkal: `tuple[str, str]` első értéke a választ küldő kliens neve, második értéke pedig a válasz tartalma.

Ha `wait` hamis, `on_message` meg lesz hívva, ha válasz érkezik.

## on_message

Felhasználó által megadott procedúra, ami akkor van meghívva, ha a kliens üzenetet kap

Visszatérési érték: `None`

**Paraméterek:**

| Név (minta)  | Típus        | Leírás                                                     |
|--------------|--------------|------------------------------------------------------------|
| client       | `LogoClient` | A kliens, aki az üzenetet kapta                            |
| sender       | `str`        | A feladó kliens (vagy szerver) neve                       |
| message_type | `int`        | A kapott üzenet típusa (`MessageTypeReceive` egyik értéke) |
| message      | `str`        | Az üzenet tartalma                                         |

## on_error

Felhasználó által megadott procedúrarocedúra, ami akkor van meghívva, ha valamilyen hiba keletkezik egy üzenet küldése vagy fogadása során

Visszatérési érték: `None`


**Paraméterek:**:

| Név (minta) | Típus       | Leírás           |
|-------------|-------------|------------------|
| error       | `Exception` | Az elkapott hiba |

## MessageTypeSend osztály

Konstans értékek tára, amelyek a kimenő üzenetek típusait adják meg

| Név     | Érték (hex) | Leírás                                                                                         |
|---------|-------------|------------------------------------------------------------------------------------------------|
| MESSAGE | 0x57        | Egyszerű üzenet (háló objektum `haFogad` eseményét hívja meg)                                  |
| COMMAND | 0x52        | Végrehajtandó parancs (hibaüzenetet kap vissza, ha `Végrehajtható` nincs bejelölve a háló objektumon) |
| RESULT  | 0x4C        | Függvény visszatérési értéke (Imagine-beli `eredmény` megfelelője)                             |

## MessageTypeReceive osztály

Konstans értékek tára, amelyek a beérkező üzenetek típusait adják meg

| Név     | Érték (hex) | Leírás                                                                                         |
|---------|-------------|------------------------------------------------------------------------------------------------|
| MESSAGE | 0x77        | Egyszerű üzenet                                  |
| COMMAND | 0x72        | Végrehajtandó parancs |
| RESULT  | 0x6C        | Függvény visszatérési értéke (Imagine-beli `eredmény` megfelelője)                             |

## `to_string(message)`

Szöveg átalakítása Imagine-ben paraméterként használható szöveggé (pl. `A B C` -> `"A\ B\ C`)

Visszatérési érték: `str` - az átalakított szöveg

**Paraméterek**:

| Név | Típus       | Leírás           |
|-------------|-------------|------------------|
| message       | `str` | Az átalakítandó szöveg |
