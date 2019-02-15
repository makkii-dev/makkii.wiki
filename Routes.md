| level 0         | level 1                    | level 2                         | 
| --------------- | -------------------------- | ------------------------------- |  
| splash(default) |                            |                                 |
| scan            |                            |                                 | 
| unsigned        | unsigned_login(default)    |                                 |
|                 | unsigned_recovery          |                                 |
|                 | unsigned_recovery_password |                                 |
|                 | unsigned_register          |                                 |
|                 | unsigned_recovery_mnemonic |                                 |
| signed          | signed_vault(default)      | signed_vault(default)           |
|                 |                            | signed_vault_import_hdwallet    | 
|                 |                            | signed_vault_import_ledger      | 
|                 |                            | signed_vault_import_private_key | 
|                 |                            | signed_vault_account            |
|                 |                            | signed_vault_send               |
|                 |                            | signed_vault_receive            |
|                 |                            | signed_vault_transaction        |
|                 | signed_setting             | signed_setting(default)         |
|                 |                            | signed_setting_about            |
|                 |                            | signed_setting_password         |
|                 |                            | signed_setting_recovery         |
|                 |                            | signed_setting_services         |
|                 | signed_dapps               | signed_dapps(default)           | 
|                 |                            | signed_dapps_dapp               | 
|                 |                            | signed_dapps_launch             | 
|                 | signed_odex(incomplete)    |                                 | 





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

