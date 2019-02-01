| store | field                | type       |
| ----- | -------------------- | ---------- |
| user  | timestamp            | numeric    |
|       | hashed_password      | string     |
|       | mnemonic             | string     |
|       | default_account_name | string     |


| store | action               | params     |
| ----- | -------------------- | ---------- |
| user  | user_register        | hashed_password(string), mnemonic(string) |