First things first, follow the instructions to get your auth id:
- Login to your account and go to [this page](https://bot-hosting.net/panel/)
- Open your browser's console (usually by pressing F12 or pressing Control + Shift + I)
- Navigate to the 'Console' tab
- Paste in the following code:
```
var token = localStorage.getItem('token');
console.log('Your Auth ID:', token);
```

Generally define the next line in your code:
```
from bot_hosting_wrapper import *
auth_key = "your_authorization_key"
```
### Servers Information
Show all Servers and some Information about them:
```
show_servers(auth_key)
```
### Specific Server Information
View general information about a Server:
```

get_server_info(auth_key)
```
Change your server's Coding Language:
```
change_language(auth_key)
//Optionally like this (already including the new coding language)
//change_language(auth_id, language="example") //options: java, python, nodejs, lua, deno, nodemon
```
### Account Information
Getting genuine Account Information:
```
account.about_account(auth_key)
```
Checking if AUTH ID is valid:
```
account.id_check(auth_key)
```
Getting your current coins amount:
```
account.coins_amount(auth_key)
```