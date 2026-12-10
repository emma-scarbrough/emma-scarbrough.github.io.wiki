An Azure Key Vault has its own API, so it could potentially be used as an authentication provider. We can also automate the updating of client secrets and passwords stored by it, using a Logic App.

----

The URI for a Key Vault is:
```
https://[Key Vault name].vault.azure.net/
```

## API Usage

**Get secret:**
GET {vaultBaseUrl}/secrets/{secret-name}/{secret-version}?api-version=2025-07-01

The response should be something like:

```json
{
  "value": "mysecretvalue",
  "id": "https://myvault.vault.azure.net/secrets/mysecretname/[secret ID]",
  "attributes": {
    "enabled": true,
    "created": 1493938410,
    "updated": 1493938410,
    "recoveryLevel": "Recoverable+Purgeable"
  }
}
```

**Update secret:**
PUT {vaultBaseUrl}/secrets/{secret-name}?api-version=2025-07-01

```json
{ "value": "mysecretvalue" }
```

----

## Resources
- [[Microsoft Azure Key Vault - Developers' Guide](https://learn.microsoft.com/en-us/azure/key-vault/general/developers-guide)](https://learn.microsoft.com/en-us/azure/key-vault/general/developers-guide)
- [[Azure Key Vault REST API reference](https://learn.microsoft.com/en-us/rest/api/keyvault/)](https://learn.microsoft.com/en-us/rest/api/keyvault/)