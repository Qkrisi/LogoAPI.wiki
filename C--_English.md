# LogoApi C++ documentation

To use the C++ library, download the following files and import CLogo++.hpp (`#include "CLogo++.hpp"`):

- [CLogo.h](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.h)
- [CLogo.c](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.c)
- [CLogo++.hpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo++.hpp)
- [CLogo++.cpp](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo++.cpp)

In your source file implement the following functions based on your TCP client of choice (signatures listed below):
- `LogoAvailable_CXX`: Check if there's an incoming message
- `LogoRead_CXX`: Receive message
- `LogoWrite_CXX`: Send message

The above step can be skipped, if we use the [SocketLogoClient](https://github.com/Qkrisi/LogoAPI/wiki/SocketClient_English) class.

To manage the connection, let's create an instance of the `LogoClient` class.

The following example creates a client, sends a `forward 50` command to the turtle on Page1 and closes the connection after 10 seconds (meanwhile it prints the incoming messages from the server).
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
	/*Create TCP connection*/

	LogoClient logoClient("CPPClient", OnMessage);
	
	logoClient.Join();
	logoClient.SendMessage(SND_COMMAND, "Page1't1'forward 50", logoClient.GetServerName());
	
	clock_t start = clock();
	int elapsed = 0;
	while(elapsed < 10)
	{
		logoClient.Update();
		elapsed = (clock() - start) / CLOCKS_PER_SEC;
	}
	
	/*Close TCP connection*/
	
	return 0;
}
```

# Functions to be implemented by the user

```cpp
int LogoAvailable_CXX(LogoClient* logoClient);
```

Check if there's an incoming message available

Return value: 1 if there's a message available, 0 otherwise

**Arguments:**
| Name      | Type       | Description              |
|----------|-------------|---------------------|
| logoClient | `LogoClient*` | LogoClient reference |

****

```cpp
size_t LogoRead_CXX(LogoClient* logoClient, char* buffer, size_t length);
```

Read an incoming TCP message

Return value: The number of bytes read

**Arguments:**
| Name      | Type       | Description              |
|----------|-------------|---------------------|
| logoClient | `LogoClient*` | LogoClient reference |
| buffer   | `char*`     | The buffer to write the read bytes into |
| length   | `size_t`    | Length of `buffer`                             |

****

```cpp
void LogoWrite_CXX(LogoClient* logoClient, const char* msg, size_t length);
```

Send TCP message

**Arguments:**
| Name      | Type       | Description              |
|----------|-------------|---------------------|
| logoClient | `LogoClient*` | LogoClient reference |
| msg      | `const char*` | The content of the message to send |
| length   | `size_t`      | Length of `msg`                  |

****

# API Reference

## String class

When using Arduino (the `ARDUINO` symbol is defined), it will be [String](https://www.arduino.cc/reference/en/language/variables/data-types/stringobject/), otherwise [std::string](https://cplusplus.com/reference/string/string/)

## LogoClient class

Object to manage the communication between the client program and Imagine

****

```cpp
explicit LogoClient::LogoClient(char* name, size_t bufferSize = 1024);
explicit LogoClient::LogoClient(String name, size_t bufferSize = 1024);
LogoClient::LogoClient(char* name, void (*onMessage)(LogoClient*, const char*, MessageTypeReceive, const char*), size_t bufferSize = 1024);
LogoClient::LogoClient(String name, void (*onMessage)(LogoClient*, const String&, MessageTypeReceive, const String&), size_t bufferSize = 1024);
```

LogoClient constructor

**Arguments:**
| Name        | Type                 | Description                                                         |
|------------|-----------------------|----------------------------------------------------------------|
| name       | `char*`<br>`String` | The name of the client                                                  |
| onMessage  | Function pointer      | Function pointer to be called in the event of a received message |
| bufferSize | `size_t`              | The size of the buffer to be used for the communication (default: 1024)    |

**Arguments of `onMessage`**
| Name (example) | Type                              | Description                                                                |
|-------------|------------------------------------|-----------------------------------------------------------------------|
| logoClient  | `LogoClient*`                      | LogoClient reference                                                 |
| sender      | `const char*`<br>`const String&` | The name of the sender (null-terminated)                                  |
| messageType | `MessageTypeReceive` (`int`)         | The type of the received message (a value of the `MessageTypeReceive` enumeration) |
| message     | `const char*`<br>`const String&` | The content of the received message (null-terminated)                              |

****

```cpp
enum LogoClient::OnMessageMode;
```

The value of the used function pointer in the `OnMessage` union

Only needs be changed when changing the type of the pointer.

**Possible values:**
| Name          | Value | Description                                                        |
|--------------|-------|---------------------------------------------------------------|
| LogoClient::MSGMODE_NONE | 0     | There is no function called in the event of an incoming message                        |
| LogoClient::MSGMODE_CHAR | 1     | The called function expects `const char*` for the sender name and message content |
| LogoClient::MSGMODE_STR  | 2     | The called function expects `const String&` for the sender name and message content |

****

```cpp
union {
	void (*OnMessageChar)(LogoClient*, const char*, MessageTypeReceive, const char*);
	void (*OnMessageStr)(LogoClient*, const String&, MessageTypeReceive, const String&);
} LogoClient::OnMessage;
```

Function pointer to be called in the event of an incoming message

**Arguments:**
| Name (example) | Type                              | Description                                                                |
|-------------|------------------------------------|-----------------------------------------------------------------------|
| logoClient  | `LogoClient*`                      | LogoClient reference                                                 |
| sender      | `const char*`<br>`const String&` | The name of the sender (null-terminated)                                  |
| messageType | `MessageTypeReceive` (`int`)         | The type of the received message (a value of the `MessageTypeReceive` enumeration) |
| message     | `const char*`<br>`const String&` | The content of the received message (null-terminated)                              |

**Type of the used function pointer:**
| Name           | Expected value of `OnMessageMode` |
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

Send a message to the specified client(s)

**Arguments:**
| Name         | Type                            | Description                                                          |
|-------------|----------------------------------|-----------------------------------------------------------------|
| messageType | `MessageTypeSend` (`int`)        | The type of message to send (A value of the `MessageTypeSend` enumeration)    |
| message     | `const char*`<br>`const String&` | The content of the message (null-terminated)                              |
| clients     | `const char**`<br>`String*`      | The names of the clients that will receive the message (the names are null-terminated; can also be the name of the server) |
| numClients  | `size_t`                         | When there are multiple, the number of clients to receive the message (length of `clients`) |
| client      | `const char*`<br>`String`        | The name of the client that will receive the message (null-terminated; can also be the name of the server)                        |

****

```cpp
void LogoClient::Join();
```

Send a join request to the server (required before sending or receiving messages)

Client names will be queried automatically upon a successful join.

****

```cpp
void LogoClient::UpdateClients();
```

Query the names of the clients connected

****

```cpp
void LogoClient::Update();
```

Query and process incoming messages - call this frequently!

****

```cpp
int LogoClient::Connected();
```

Return value: 1 if the connection is alive, 0 otherwise

****

```cpp
String LogoClient::GetName();
```

Return value: The name of the client given by the server (null-terminated)

****

```cpp
String LogoClient::GetServerName();
```

Return value: The name of the server (null-terminated)

****

```cpp
String LogoClient::GetClient(int clientIndex);
```

Return value: The name of the client with the index of `clientIndex` (the name of the server, if `clientIndex` = 0)

**Arguments:**
| Name         | Type                            | Description                                                          |
|-------------|----------------------------------|-----------------------------------------------------------------|
| clientIndex | `int`        | The index of the client to get the name of    |

****

```cpp
size_t LogoClient::GetNumClients();
```

Return value: The number of peers connected

****

## Enumerations (CLogo.h)

### MessageTypeSend

Enumeration representing the types of outgoing messages

| Name               | Value (hex) | Description                                                                                                |
|-------------------|-------------|-------------------------------------------------------------------------------------------------------|
| SND_MESSAGE       | 0x57        | Standard message (calls the `onReceive` event of the Net object)                                       |
| SND_COMMAND       | 0x52        | Command to execute (receives an error messages, if `RunEnabled` is not checked on the Net object) |
| SND_RESULT        | 0x4C        | Return value of a function (equivalent of the `output` command in Imagine)                                    |
| SND_JOIN          | 0x61        | Request to join (use the `LogoClient::Join` procedure!)                                            |
| SND_QUERY_CLIENTS | 0x55        | Query the names of the connected clients (use the `LogoClient::UpdateClients` procedure!)                          |

### MessageTypeReceive

Enumeration representing the types of incoming messages

| Name         | Value (hex) | Description                                                             |
|-------------|-------------|--------------------------------------------------------------------|
| RCV_MESSAGE | 0x77        | Standard message                                                    |
| RCV_COMMAND | 0x72        | Command to execute                                              |
| RCV_RESULT  | 0x6C        | Return value of a function (equivalent of the `output` command in Imagine) |
| RCV_JOINED  | 0x62        | Client joined successfully (`LogoClient::Update` handles it)                         |
| RCV_CLIENTS | 0x76        | Response to `SND_QUERY_CLIENTS` (`LogoClient::Update` handles it)               |


## Functions

```cpp
String logo_to_string_CXX(const String& str);
```

Convert a string to a string usable as an argument in Imagine (example: `A B C` -> `"A\ B\ C`)

Return value: The converted string

**Arguments:**

| Name | Type           | Description                 |
|-----|-----------------|------------------------|
| str | `const String&` | The string to convert |
