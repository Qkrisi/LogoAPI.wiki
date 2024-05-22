# LogoApi C documentation

To use the LogoApi C library, download the following files and import CLogo.h (`#include "CLogo.h"`):

- [CLogo.h](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.h)
- [CLogo.c](https://github.com/Qkrisi/LogoAPI/blob/master/C/src/CLogo.c)

In your source file implement the following functions based on your TCP client of choice (signatures listed below):
- `LogoAvailable_C`: Check if there's an incoming message
- `LogoRead_C`: Receive message
- `LogoWrite_C`: Send message

Use the `LogoData` structure to manage the connection (`create_logo_data`).

The following example creates a client, sends a `forward 50` command to the turtle on Page1 and closes the connection after 10 seconds (meanwhile it prints the incoming messages from the server).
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
	/*Create TCP connection*/
	
	LogoData logoData = create_logo_data("CClient");
	logoData.OnMessage = OnMessage;
	
	logo_join(&logoData);
	logo_send_message_single(&logoData, SND_COMMAND, "Page1't1'forward 50", logo_server(&logoData));
	
	clock_t start = clock();
	int elapsed = 0;
	while(elapsed < 10)
	{
		logo_update(&logoData);
		elapsed = (clock() - start) / CLOCKS_PER_SEC;
	}

	/*Close TCP connection*/
	
	logo_free(&logoData);
	return 0;
}
```

# Functions to be implemented by the user

```c
int LogoAvailable_C(LogoData* logoData);
```

Check if there's an incoming message available

Return value: 1 if there's a message available, 0 otherwise

**Arguments:**
| Name      | Type       | Description              |
|----------|-------------|---------------------|
| logoData | `LogoData*` | LogoData reference |

****

```c
size_t LogoRead_C(LogoData* logoData, char* buffer, size_t length);
```

Read an incoming TCP message

Return value: The number of bytes read

**Arguments:**
| Name      | Type       | Description                                      |
|----------|-------------|---------------------------------------------|
| logoData | `LogoData*` | LogoData reference                         |
| buffer   | `char*`     | The buffer to write the read bytes into |
| length   | `size_t`    | Length of `buffer`                             |

****

```c
void LogoWrite_C(LogoData* logoData, const char* msg, size_t length);
```

Send TCP message

**Arguments:**
| Name      | Type         | Description                        |
|----------|---------------|-------------------------------|
| logoData | `LogoData*`   | LogoData reference           |
| msg      | `const char*` | The content of the message to send |
| length   | `size_t`      | Length of `msg`                  |


****

# API Reference

## LogoData structure

Stores values required for the communication between the client program and Imagine.

****

```c
char* OriginalName;
```

The requested name of the client (null-terminated)

The client will attempt to connect to the server using this name - the name given by the server can differ from this in the case of a duplicate -> value of `Name`

****

```c
char* Name;
```

The name of the client given by the server (null-terminated)

****

```c
size_t BufferSize;
````

The size of the buffer used for the communication (default: 1024 - `create_logo_data`)

****

```c
int Connected;
```

1 if the connection is alive, 0 otherwise

****

```c
char** Clients;
```

Names of the clients connected (including the server (index 0) and the current client) - null terminated strings

****

```c
size_t NumClients;
```

The number of peers connected (length of `Clients`)

****

```c
void (*OnMessage)(struct LogoData*, const char*, MessageTypeReceive, const char*);
```

Function pointer to call in the event of a received message

**Arguments:**

| Name (example) | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData reference                                                    |
| sender      | `const char*`                | The name of the sender (null-terminated)                                   |
| messageType | `MessageTypeReceive` (`int`) | The type of the received message (a value of the `MessageTypeReceive` enumeration) |
| message     | `const char*`                | The content of the received message (null-terminated)                             |

****

## Enumerations

### MessageTypeSend

Enumeration representing the types of outgoing messages

| Name               | Value (hex) | Description                                                                                                |
|-------------------|-------------|-------------------------------------------------------------------------------------------------------|
| SND_MESSAGE       | 0x57        | Standard message (calls the `onReceive` event of the Net object)                                       |
| SND_COMMAND       | 0x52        | Command to execute (receives an error messages, if `RunEnabled` is not checked on the Net object) |
| SND_RESULT        | 0x4C        | Return value of a function (equivalent of the `output` command in Imagine)                                    |
| SND_JOIN          | 0x61        | Request to join (use the `logo_join` procedure!)                                            |
| SND_QUERY_CLIENTS | 0x55        | Query the names of the connected clients (use the `logo_update_clients` procedure!)                          |

### MessageTypeReceive

Enumeration representing the types of incoming messages

| Name         | Value (hex) | Description                                                             |
|-------------|-------------|--------------------------------------------------------------------|
| RCV_MESSAGE | 0x77        | Standard message                                                    |
| RCV_COMMAND | 0x72        | Command to execute                                              |
| RCV_RESULT  | 0x6C        | Return value of a function (equivalent of the `output` command in Imagine) |
| RCV_JOINED  | 0x62        | Client joined successfully (`logo_update` handles it)                         |
| RCV_CLIENTS | 0x76        | Response to `SND_QUERY_CLIENTS` (`logo_update` handles it)               |

## Functions

```c
LogoData create_logo_data(char* name);
```

Create a `LogoData`, setting the default values.

Return value: The created `LogoData`

**Arguments:**

| Name | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| name        | `char*`                      | The requested name of the client (null-terminated) - `OriginalName`                        |

****

```c
void logo_free(LogoData* logoData);
```

Free the allocations of `ŀogoData`

**Arguments:**

| Name | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData reference                                                    |

****

```c
void logo_reset(LogoData* logoData);
```

Reset the values of `logoData` before a reconnection

**Arguments:**

| Name | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData reference                                                    |


****

```c
void logo_send_message(LogoData* logoData, MessageTypeSend messageType, const char* message, const char** clients, size_t numClients);
```

Send a message to the specified clients (or server)

**Arguments:**

| Name | Type                     | Description                                                       |
|-------------|---------------------------|--------------------------------------------------------------|
| logoData    | `LogoData*`               | LogoData reference                                          |
| messageType | `MessageTypeSend` (`int`) | The type of message to send (A value of the `MessageTypeSend` enumeration) |
| message     | `const char*`             | The content of the message (null-terminated)                           |
| clients     | `const char**`            | The names of the clients that will receive the message (the names are null-terminated; can also be the name of the server)          |
| numClients  | `size_t`                  | The number of clients to receive the message (length of `clients`)                  |

****

```c
void logo_send_message_single(LogoData* logoData, MessageTypeSend messageType, const char* message, const char* client);
```

Send a message to a single client (or the server)

**Arguments:**

| Name | Type                     | Description                                                       |
|-------------|---------------------------|--------------------------------------------------------------|
| logoData    | `LogoData*`               | LogoData reference                                          |
| messageType | `MessageTypeSend` (`int`) | The type of message to send (A value of the `MessageTypeSend` enumeration) |
| message     | `const char*`             | The content of the message (null végződés)                           |
| client      | `const char**`            | The name of the client that will receive the message (null-terminated; can also be the name of the server)                |

****

```c
void logo_join(LogoData* logoData);
```

Send a join request to the server (required before sending or receiving messages)

Client names will be queried automatically upon a successful join.

**Arguments:**

| Name | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData reference                                                    |

****

```c
void logo_update_clients(LogoData* logoData);
```

Query the names of the clients connected

**Arguments:**

| Name | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData reference                                                    |

****

```c
void logo_update(LogoData* logoData);
```

Query and process incoming messages - call this frequently!

**Arguments:**

| Name | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData reference                                                    |

****

```c
const char* logo_server(LogoData* logoData);
```

Return value: The name of the server (null-terminated)

**Arguments:**

| Name | Type                        | Description                                                                 |
|-------------|------------------------------|------------------------------------------------------------------------|
| logoData    | `LogoData*`                  | LogoData reference                                                    |

****

```c
size_t logo_to_string_C(const char* str, char* destination, size_t length);
```

Convert a string to a string usable as an argument in Imagine (example: `A B C` -> `"A\ B\ C`)

Return value: The length of the converted string

**Arguments:**

| Name         | Type         | Description                                                                             |
|-------------|---------------|------------------------------------------------------------------------------------|
| str         | `const char*` | The string to convert                                                             |
| destination | `char*`       | The buffer to write the converted string into<br>Length is at least `length * 2 + 1` |
| length      | `size_t`      | Length of `str`                                                                       |
