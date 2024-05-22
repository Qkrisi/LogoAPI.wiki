# LogoApi Python documentation

To use the Python library, download the [py_logo.py](https://github.com/Qkrisi/LogoAPI/blob/master/Python/py_logo.py) file and import the `py_logo` module (`import py_logo`).

Let's create an instance of the `LogoClient` class - this will be the client that handles the communication with the server created in Imagine.

Use the object's `connect` procedure to connect, `send_message` to send a message and `discoonect` to terminate the connection.

The following example creates a client, sends a `forward 50` command to the turtle on Page1 and closes the connection after 10 seconds (meanwhile it prints the incoming messages from the server).
```py
import py_logo
import time

def on_msg(client, sender, message_type, message):
	print(f"[{sender}] {message}")
	client.send_message(py_logo.MessageTypeSend.MESSAGE, "[ACK] " + message, sender)

client = py_logo.LogoClient("PythonClient", "localhost", 51, on_message = on_msg)
client.connect()

client.send_message(py_logo.MessageTypeSend.COMMAND, "Page1't1'forward 50", client.server, wait = True)
time.sleep(10)
client.disconnect()
```

# API Reference

## LogoClient class

The class managing the connection between the Python program and Imagine.

Init parameters:

| Name          | Type                                 | Description                                                                                                                                                                      |
|--------------|---------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name         | `str`                                 | Name of the client                                                                                                                                                               |
| host         | `str`                                 | IP-address of the server                                                                                                                                                          |
| port         | `int`                                 | Port used by Imagine (default: 51)                                                                                                                                           |
| on_message   | (optional, keyword)<br>procedure   | Procedure to call when a message is received (signature listed below)                                                                                                                                       |
| on_error     | (optional, keyword)<br>procedure   | Procedure to call when an error occurs (signature listed below)                                                                                                                                          |
| buffer_size  | (optional, keyword)<br>`int`       | The size of the buffer used for the communication (default: 1024)                                                                                                               |
| refresh_rate | (optional, keyword)<br>`int`       | The refresh rate in which the names of the connected clients are updated locally (default: 60)<br>If the value is less than 1, the names of the clients won't be updated automatically. |

### `LogoClient.name` (property)
Type: `str`

The name of the client provided by the server (can be different from the requested name, if there is already a client with the same name connected).

### `LogoClient.peers` (property)
Type: `tuple[str]`

The names of the connected clients (including the server (index 0) and the current client)

### `LogoClient.clients` (property)
Type: `tuple[str]`

The names of the connected clients (including the current client)

### `LogoClient.server` (property)
Type: `str` (`None`, if the connection isn't active)

The name of the server

### `LogoClient.connected` (property)
Type: `bool`

True if the connection has been successful and is active, false otherwise.

### `LogoClient.closed` (property)
Type: `bool`

True if the connection isn't active, false otherwise.

### `LogoClient.connect()`

Create a socket and connect to the server (blocks the thread, until the connection succeeds or fails)

### `LogoClient.disconnect()`

Close the connection

### `LogoClient.close()`

Close the connection and dispose the underlying socket

### `LogoClient.update_clients()`

Update the names of the connected clients

If the value of the `refresh_rate` init parameter is at least 1, this is called automatically every `refresh_rate` seconds.

### `LogoClient.send_message(message_type, message, *clients, wait)`

Send a message to the given client(s).

**Arguments:**

| Név          | Típus                                      | Leírás                                                                                                                                            |
|--------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| message_type | `int`                                      | Type of the message (a value of `MessageTypeSend`)                                                                                                 |
| message      | `str`                                      | Content of the message                                                                                                                                 |
| clients      | `tuple[str]` (asterisk parameter - `str`) | The names of the clients that will receive the message (can be the name of the server)                                                                                                                         |
| wait         | (optional, keyword)<br>`bool`           | If true, `send_message` blocks the thread until Imagine sends a response.<br>Default: false |

Return type: `tuple[tuple[str, str]]` (`None`, if `wait` is false)

The returned value is a tuple of the received responses: The first value of `tuple[str, str]` is the name of the client sending the response, the second value is the content of the response.

If `wait` is false, `on_message` will be called in the event of a response.

## on_message

Procedure provided by the user, which will be called in the event of a message.

Return value: `None`

**Arguments:**

| Name (example)  | Type        | Description                                                     |
|--------------|--------------|------------------------------------------------------------|
| client       | `LogoClient` | The client object receiving the message                            |
| sender       | `str`        | The name of the sender client (or server)                       |
| message_type | `int`        | A type of the received message (a value of `MessageTypeReceive`) |
| message      | `str`        | The content of the message                                         |

## on_error

Procedure provided by the user, which will be called in the event of an error.

Return value: `None`


**Arguments**:

| Name (example) | Type       | Description           |
|-------------|-------------|------------------|
| error       | `Exception` | The caught exception |

## MessageTypeSend class

Constant values representing the types of outgoing messages.

| Name     | Value (hex) | Description                                                                                         |
|---------|-------------|------------------------------------------------------------------------------------------------|
| MESSAGE | 0x57        | Standard message (calls the `onReceive` event of the Net object)                                  |
| COMMAND | 0x52        | Command to execute (receives an error messages, if `RunEnabled` is not checked on the Net object) |
| RESULT  | 0x4C        | Return value of a function (equivalent of the `output` command in Imagine)                             |

## MessageTypeReceive class

Constant values representing the types of incoming messages.

| Name     | Value (hex) | Description                                                                                         |
|---------|-------------|------------------------------------------------------------------------------------------------|
| MESSAGE | 0x77        | Standard message                                  |
| COMMAND | 0x72        | Command to execute |
| RESULT  | 0x6C        | Return value of a function (equivalent of the `output` command in Imagine)                             |

## `to_string(message)`

Convert a string to a string usable as an argument in Imagine (example: `A B C` -> `"A\ B\ C`)

Returned value: `str` - the converted string

**Arguments**:

| Name | Type       | Description           |
|-------------|-------------|------------------|
| message       | `str` | The string to convert |
