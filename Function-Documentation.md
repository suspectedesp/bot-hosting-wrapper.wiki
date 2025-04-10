# Bot Hosting Wrapper - Function Documentation

This wiki page provides an overview of all functions available in the bot-hosting-wrapper module.
NOTE: This wiki page was automatically created by a module called pydoc-markdown


## Installation
```bash
pip install bot-hosting-wrapper
```

# Table of Contents

* [bot\_hosting\_wrapper](#bot_hosting_wrapper)
  * [\*](#bot_hosting_wrapper.*)
  * [\*](#bot_hosting_wrapper.*)
  * [\*](#bot_hosting_wrapper.*)
  * [\*](#bot_hosting_wrapper.*)
  * [webbrowser](#bot_hosting_wrapper.webbrowser)
  * [get\_auth\_id](#bot_hosting_wrapper.get_auth_id)
* [bot\_hosting\_wrapper.about](#bot_hosting_wrapper.about)
  * [requests](#bot_hosting_wrapper.about.requests)
  * [Fore](#bot_hosting_wrapper.about.Fore)
  * [datetime](#bot_hosting_wrapper.about.datetime)
  * [timezone](#bot_hosting_wrapper.about.timezone)
  * [Any](#bot_hosting_wrapper.about.Any)
  * [urls](#bot_hosting_wrapper.about.urls)
  * [server\_urls](#bot_hosting_wrapper.about.server_urls)
  * [Account](#bot_hosting_wrapper.about.Account)
    * [\_\_init\_\_](#bot_hosting_wrapper.about.Account.__init__)
    * [coins\_amount](#bot_hosting_wrapper.about.Account.coins_amount)
    * [affiliate\_data](#bot_hosting_wrapper.about.Account.affiliate_data)
    * [about](#bot_hosting_wrapper.about.Account.about)
    * [id\_check](#bot_hosting_wrapper.about.Account.id_check)
    * [sftp\_pass](#bot_hosting_wrapper.about.Account.sftp_pass)
    * [claimable](#bot_hosting_wrapper.about.Account.claimable)
  * [Server](#bot_hosting_wrapper.about.Server)
    * [\_\_init\_\_](#bot_hosting_wrapper.about.Server.__init__)
    * [change\_language](#bot_hosting_wrapper.about.Server.change_language)
    * [get\_info](#bot_hosting_wrapper.about.Server.get_info)
    * [show](#bot_hosting_wrapper.about.Server.show)
    * [delete](#bot_hosting_wrapper.about.Server.delete)
* [bot\_hosting\_wrapper.interactive](#bot_hosting_wrapper.interactive)
  * [requests](#bot_hosting_wrapper.interactive.requests)
  * [sys](#bot_hosting_wrapper.interactive.sys)
  * [datetime](#bot_hosting_wrapper.interactive.datetime)
  * [timezone](#bot_hosting_wrapper.interactive.timezone)
  * [os\_name](#bot_hosting_wrapper.interactive.os_name)
  * [system](#bot_hosting_wrapper.interactive.system)
  * [Interactive](#bot_hosting_wrapper.interactive.Interactive)
    * [\_\_init\_\_](#bot_hosting_wrapper.interactive.Interactive.__init__)
    * [cls](#bot_hosting_wrapper.interactive.Interactive.cls)
    * [get\_info](#bot_hosting_wrapper.interactive.Interactive.get_info)
* [bot\_hosting\_wrapper.panel](#bot_hosting_wrapper.panel)
  * [json](#bot_hosting_wrapper.panel.json)
  * [requests](#bot_hosting_wrapper.panel.requests)
  * [Panel](#bot_hosting_wrapper.panel.Panel)
    * [\_\_init\_\_](#bot_hosting_wrapper.panel.Panel.__init__)
    * [get\_serverlist](#bot_hosting_wrapper.panel.Panel.get_serverlist)
    * [get\_server\_uuid](#bot_hosting_wrapper.panel.Panel.get_server_uuid)
    * [get\_server\_identifier](#bot_hosting_wrapper.panel.Panel.get_server_identifier)
    * [get\_server\_name](#bot_hosting_wrapper.panel.Panel.get_server_name)
    * [get\_directory](#bot_hosting_wrapper.panel.Panel.get_directory)
    * [check\_permissions](#bot_hosting_wrapper.panel.Panel.check_permissions)
    * [check\_account](#bot_hosting_wrapper.panel.Panel.check_account)
    * [get\_2fa\_code](#bot_hosting_wrapper.panel.Panel.get_2fa_code)
    * [enable\_2fa](#bot_hosting_wrapper.panel.Panel.enable_2fa)
    * [disable\_2fa](#bot_hosting_wrapper.panel.Panel.disable_2fa)
    * [get\_server\_resources](#bot_hosting_wrapper.panel.Panel.get_server_resources)
* [bot\_hosting\_wrapper.vasync.about](#bot_hosting_wrapper.vasync.about)
  * [aiohttp](#bot_hosting_wrapper.vasync.about.aiohttp)
  * [Fore](#bot_hosting_wrapper.vasync.about.Fore)
  * [datetime](#bot_hosting_wrapper.vasync.about.datetime)
  * [timezone](#bot_hosting_wrapper.vasync.about.timezone)
  * [Any](#bot_hosting_wrapper.vasync.about.Any)
  * [urls](#bot_hosting_wrapper.vasync.about.urls)
  * [server\_urls](#bot_hosting_wrapper.vasync.about.server_urls)
  * [Account](#bot_hosting_wrapper.vasync.about.Account)
    * [\_\_init\_\_](#bot_hosting_wrapper.vasync.about.Account.__init__)
    * [coins\_amount](#bot_hosting_wrapper.vasync.about.Account.coins_amount)
    * [affiliate\_data](#bot_hosting_wrapper.vasync.about.Account.affiliate_data)
    * [about](#bot_hosting_wrapper.vasync.about.Account.about)
    * [id\_check](#bot_hosting_wrapper.vasync.about.Account.id_check)
    * [sftp\_pass](#bot_hosting_wrapper.vasync.about.Account.sftp_pass)
    * [claimable](#bot_hosting_wrapper.vasync.about.Account.claimable)
  * [Server](#bot_hosting_wrapper.vasync.about.Server)
    * [\_\_init\_\_](#bot_hosting_wrapper.vasync.about.Server.__init__)
    * [change\_language](#bot_hosting_wrapper.vasync.about.Server.change_language)
    * [get\_info](#bot_hosting_wrapper.vasync.about.Server.get_info)
    * [show](#bot_hosting_wrapper.vasync.about.Server.show)
    * [delete](#bot_hosting_wrapper.vasync.about.Server.delete)

<a id="bot_hosting_wrapper"></a>

# bot\_hosting\_wrapper

<a id="bot_hosting_wrapper.*"></a>

## \*

<a id="bot_hosting_wrapper.*"></a>

## \*

<a id="bot_hosting_wrapper.*"></a>

## \*

<a id="bot_hosting_wrapper.*"></a>

## \*

<a id="bot_hosting_wrapper.webbrowser"></a>

## webbrowser

<a id="bot_hosting_wrapper.get_auth_id"></a>

#### get\_auth\_id

```python
def get_auth_id() -> None
```

Prints a quick instruction on how to get the auth id

**Returns**:

  None

<a id="bot_hosting_wrapper.about"></a>

# bot\_hosting\_wrapper.about

<a id="bot_hosting_wrapper.about.requests"></a>

## requests

<a id="bot_hosting_wrapper.about.Fore"></a>

## Fore

<a id="bot_hosting_wrapper.about.datetime"></a>

## datetime

<a id="bot_hosting_wrapper.about.timezone"></a>

## timezone

<a id="bot_hosting_wrapper.about.Any"></a>

## Any

<a id="bot_hosting_wrapper.about.urls"></a>

#### urls

<a id="bot_hosting_wrapper.about.server_urls"></a>

#### server\_urls

<a id="bot_hosting_wrapper.about.Account"></a>

## Account Objects

```python
class Account()
```

<a id="bot_hosting_wrapper.about.Account.__init__"></a>

#### \_\_init\_\_

```python
def __init__(auth_id)
```

Initializes an Account object with the given auth id.

**Arguments**:

- `auth_id` _str_ - The auth id of the account.

<a id="bot_hosting_wrapper.about.Account.coins_amount"></a>

#### coins\_amount

```python
def coins_amount() -> (Any | dict[str, str] | str)
```

Gets the total amount of your coins.

**Returns**:

  The coin amount
  or a dictionary with an error message and status code if the request failed. {Error, Message}

<a id="bot_hosting_wrapper.about.Account.affiliate_data"></a>

#### affiliate\_data

```python
def affiliate_data() -> (dict[str, Any] | str)
```

Returns affiliate data (coins/referral, uses and your link)

**Returns**:

  If status code is 200 and no error occurs:

<a id="bot_hosting_wrapper.about.Account.about"></a>

#### about

```python
def about()
```

Will give you a quick overview of your account.
Returns a dictionary with account details or an 'error' message if something goes wrong.

<a id="bot_hosting_wrapper.about.Account.id_check"></a>

#### id\_check

```python
def id_check(about=False)
```

Checks if your Auth ID is valid.
Params:
about (bool): If True, print user info in the console. Default is False.

<a id="bot_hosting_wrapper.about.Account.sftp_pass"></a>

#### sftp\_pass

```python
def sftp_pass()
```

This will generate a new SFTP password

<a id="bot_hosting_wrapper.about.Account.claimable"></a>

#### claimable

```python
def claimable()
```

Check if free coins are claimable and the time left

<a id="bot_hosting_wrapper.about.Server"></a>

## Server Objects

```python
class Server()
```

<a id="bot_hosting_wrapper.about.Server.__init__"></a>

#### \_\_init\_\_

```python
def __init__(auth_id)
```

<a id="bot_hosting_wrapper.about.Server.change_language"></a>

#### change\_language

```python
def change_language(language=None, server_id: str = None)
```

Changes the programming language of a specified server.

Params:
language (str, required): The programming language to switch to (java, python, nodejs, lua, deno, nodemon).
server_id (str, required): The server ID.

**Returns**:

- `dict` - Success or error message.

<a id="bot_hosting_wrapper.about.Server.get_info"></a>

#### get\_info

```python
def get_info(specific_info=None,
             everything=False,
             selected_server_id: str = None) -> dict | str
```

Fetches details about a selected server.
Params:
specific_info (str, optional): The specific info to retrieve (e.g., "cpu", "ram").
everything (bool, optional): Whether to return all server info.
selected_server_id (str, optional): The server ID to query.

**Returns**:

  dict or str: A dictionary with server info if everything=True, or a specific info string.
  Returns a dictionary with an error message in case of failure.

<a id="bot_hosting_wrapper.about.Server.show"></a>

#### show

```python
def show()
```

Shows all your servers

<a id="bot_hosting_wrapper.about.Server.delete"></a>

#### delete

```python
def delete(server_id: int)
```

This function gets all your server ids and on your request deletes a certain one (only with your confirmation)
If server_id is provided, deletes that server directly; otherwise, prompts user for server selection.

<a id="bot_hosting_wrapper.interactive"></a>

# bot\_hosting\_wrapper.interactive

<a id="bot_hosting_wrapper.interactive.requests"></a>

## requests

<a id="bot_hosting_wrapper.interactive.sys"></a>

## sys

<a id="bot_hosting_wrapper.interactive.datetime"></a>

## datetime

<a id="bot_hosting_wrapper.interactive.timezone"></a>

## timezone

<a id="bot_hosting_wrapper.interactive.os_name"></a>

## os\_name

<a id="bot_hosting_wrapper.interactive.system"></a>

## system

<a id="bot_hosting_wrapper.interactive.Interactive"></a>

## Interactive Objects

```python
class Interactive()
```

<a id="bot_hosting_wrapper.interactive.Interactive.__init__"></a>

#### \_\_init\_\_

```python
def __init__(auth_id)
```

Initializes the interactive Class

**Arguments**:

- `auth_id` _str_ - The auth id of the account.

<a id="bot_hosting_wrapper.interactive.Interactive.cls"></a>

#### cls

```python
@staticmethod
def cls()
```

<a id="bot_hosting_wrapper.interactive.Interactive.get_info"></a>

#### get\_info

```python
def get_info() -> None
```

First gets all your servers, then you can select a certain one, and it shows you the specific info about it
Such as: Renewal, Identifier, Server ID, if its suspended, etc.

<a id="bot_hosting_wrapper.panel"></a>

# bot\_hosting\_wrapper.panel

<a id="bot_hosting_wrapper.panel.json"></a>

## json

<a id="bot_hosting_wrapper.panel.requests"></a>

## requests

<a id="bot_hosting_wrapper.panel.Panel"></a>

## Panel Objects

```python
class Panel()
```

<a id="bot_hosting_wrapper.panel.Panel.__init__"></a>

#### \_\_init\_\_

```python
def __init__(api_key, server_id=None)
```

Initialize Panel class.

**Arguments**:

- `api_key` _str_ - Bot-Hosting.net API key (https://control.bot-hosting.net/account/api)
- `server_id` _str_ - Optional, server ID for which to retrieve resources. Defaults to None.

<a id="bot_hosting_wrapper.panel.Panel.get_serverlist"></a>

#### get\_serverlist

```python
def get_serverlist(page=1)
```

<a id="bot_hosting_wrapper.panel.Panel.get_server_uuid"></a>

#### get\_server\_uuid

```python
def get_server_uuid(identifier=None, name=None)
```

<a id="bot_hosting_wrapper.panel.Panel.get_server_identifier"></a>

#### get\_server\_identifier

```python
def get_server_identifier(uuid=None, name=None)
```

<a id="bot_hosting_wrapper.panel.Panel.get_server_name"></a>

#### get\_server\_name

```python
def get_server_name(uuid=None, identifier=None)
```

<a id="bot_hosting_wrapper.panel.Panel.get_directory"></a>

#### get\_directory

```python
def get_directory(server_id=None, directory: str = None)
```

<a id="bot_hosting_wrapper.panel.Panel.check_permissions"></a>

#### check\_permissions

```python
def check_permissions()
```

<a id="bot_hosting_wrapper.panel.Panel.check_account"></a>

#### check\_account

```python
def check_account()
```

<a id="bot_hosting_wrapper.panel.Panel.get_2fa_code"></a>

#### get\_2fa\_code

```python
def get_2fa_code()
```

Generates a TOTP QR code image to allow the setup of 2FA

<a id="bot_hosting_wrapper.panel.Panel.enable_2fa"></a>

#### enable\_2fa

```python
def enable_2fa(totp_code)
```

Enables TOTP 2FA by sending a POST request to the provided URL.

**Arguments**:

- `totp_code` _str_ - The Time-based One-Time Password (TOTP) generated from GET /account/two-factor or the get_2fa_code function.
  

**Returns**:

  dict or str: The JSON response if successful, or an error message with the status code and content.

<a id="bot_hosting_wrapper.panel.Panel.disable_2fa"></a>

#### disable\_2fa

```python
def disable_2fa(password)
```

Enables TOTP 2FA by sending a POST request to the provided URL.

**Arguments**:

- `password` _str_ - Existing Password | there is no info on how to get it lol
  

**Returns**:

  bool or dict: true if successful, or an error message with the status code and content.
  
  Info:
  There is currently no way to obtain the password from the panel.

<a id="bot_hosting_wrapper.panel.Panel.get_server_resources"></a>

#### get\_server\_resources

```python
def get_server_resources(server_id)
```

Retrieves the current resource usage of a specified server.

**Arguments**:

- `server_id` _str_ - The unique identifier of the server. If not provided, the server_id attribute of the Panel instance will be used.
  

**Returns**:

- `dict` - A dictionary containing the formatted resource usage information. If an error occurs, it returns a dictionary with an "Error" key set to True.
  
  The returned dictionary has the following structure:
  {
  "Memory MB": "Memory usage GB",
  "Memory GB": "Memory usage in MB",
  "Network Inbound": "Inbound network traffic in MB",
  "Network Outbound": "Outbound network traffic in MB",
  "Disk Usage MB": "Disk usage in MB",
  "Disk GB": "Disk usage in GB"
  }
  Every value inside of the dictionary is currently a string

<a id="bot_hosting_wrapper.vasync.about"></a>

# bot\_hosting\_wrapper.vasync.about

<a id="bot_hosting_wrapper.vasync.about.aiohttp"></a>

## aiohttp

<a id="bot_hosting_wrapper.vasync.about.Fore"></a>

## Fore

<a id="bot_hosting_wrapper.vasync.about.datetime"></a>

## datetime

<a id="bot_hosting_wrapper.vasync.about.timezone"></a>

## timezone

<a id="bot_hosting_wrapper.vasync.about.Any"></a>

## Any

<a id="bot_hosting_wrapper.vasync.about.urls"></a>

#### urls

<a id="bot_hosting_wrapper.vasync.about.server_urls"></a>

#### server\_urls

<a id="bot_hosting_wrapper.vasync.about.Account"></a>

## Account Objects

```python
class Account()
```

<a id="bot_hosting_wrapper.vasync.about.Account.__init__"></a>

#### \_\_init\_\_

```python
def __init__(auth_id)
```

Initializes an Account object with the given auth id.

**Arguments**:

- `auth_id` _str_ - The auth id of the account.

<a id="bot_hosting_wrapper.vasync.about.Account.coins_amount"></a>

#### coins\_amount

```python
async def coins_amount() -> (Any | dict[str, str] | str)
```

Gets the total amount of your coins.

**Returns**:

  The coin amount
  or a dictionary with an error message and status code if the request failed. {Error, Message}

<a id="bot_hosting_wrapper.vasync.about.Account.affiliate_data"></a>

#### affiliate\_data

```python
async def affiliate_data() -> (dict[str, Any] | str)
```

Returns affiliate data (coins/referral, uses and your link)

**Returns**:

  If status code is 200 and no error occurs:

<a id="bot_hosting_wrapper.vasync.about.Account.about"></a>

#### about

```python
async def about()
```

Will give you a quick overview of your account.
Returns a dictionary with account details or an 'error' message if something goes wrong.

<a id="bot_hosting_wrapper.vasync.about.Account.id_check"></a>

#### id\_check

```python
async def id_check(about=False)
```

Checks if your Auth ID is valid.
Params:
about (bool): If True, print user info in the console. Default is False.

<a id="bot_hosting_wrapper.vasync.about.Account.sftp_pass"></a>

#### sftp\_pass

```python
async def sftp_pass()
```

This will generate a new SFTP password

<a id="bot_hosting_wrapper.vasync.about.Account.claimable"></a>

#### claimable

```python
async def claimable()
```

Check if free coins are claimable and the time left

<a id="bot_hosting_wrapper.vasync.about.Server"></a>

## Server Objects

```python
class Server()
```

<a id="bot_hosting_wrapper.vasync.about.Server.__init__"></a>

#### \_\_init\_\_

```python
def __init__(auth_id)
```

<a id="bot_hosting_wrapper.vasync.about.Server.change_language"></a>

#### change\_language

```python
async def change_language(language=None, server_id: str = None)
```

Changes the programming language of a specified server.

Params:
language (str, required): The programming language to switch to (java, python, nodejs, lua, deno, nodemon).
server_id (str, required): The server ID.

**Returns**:

- `dict` - Success or error message.

<a id="bot_hosting_wrapper.vasync.about.Server.get_info"></a>

#### get\_info

```python
async def get_info(specific_info=None,
                   everything=False,
                   selected_server_id: str = None) -> dict | str
```

Fetches details about a selected server.
Params:
specific_info (str, optional): The specific info to retrieve (e.g., "cpu", "ram").
everything (bool, optional): Whether to return all server info.
selected_server_id (str, optional): The server ID to query.

**Returns**:

  dict or str: A dictionary with server info if everything=True, or a specific info string.
  Returns a dictionary with an error message in case of failure.

<a id="bot_hosting_wrapper.vasync.about.Server.show"></a>

#### show

```python
async def show()
```

Shows all your servers

<a id="bot_hosting_wrapper.vasync.about.Server.delete"></a>

#### delete

```python
async def delete(server_id=None)
```

This function gets all your server ids and on your request deletes a certain one (only with your confirmation)
If server_id is provided, deletes that server directly; otherwise, prompts user for server selection.

