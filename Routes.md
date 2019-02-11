| level 0<br>switch  | level 1<br>stack  | level 2  | route                      |
| ------------------ | ----------------- | -------- | -------------------------- | 
| splash             |          |          |                            | 
| unsigned           | login    |          | unsigned_login             |
|                    | register | home     | unsigned_register          |
|                    |          | mnemonic | unsigned_register_mnemonic |
|                    | recovery | home     | unsigned_recovery          |
|                    |          | password | unsigned_recovery_password |
|                    |          | scan     | unsigned_recovery_scan     |

```
|-->splash
      |-->unsigned
            |-->login                        ---------->|
            |-->register                                |  
                  |-->index                             |
                        |-->mnemonic         ------>|   |
           |--> recovery                            |   |
                 |-->index     <--|          -->|   |   |
                       |-->scan-->|             |   |   |
      |-->signed                                |   |   |
              |-->Vault<------------------------|<--|<--|
```

