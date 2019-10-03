This page documents the `options` field in `authentication_sources` when authenticating against LDAP (`type` = `Rulla\Authentication\Providers\LdapAuthenticationProvider`).

Assuming you're using AD:

```json
{
    "adldapConfig": {
        "hosts": ["ad1.domain.com", "ad2.domain.com"],
        "port": 389,
        "version": 3,
        "base_dn": "ou=domain,dc=domain,dc=com",
        "username": "someuserwithpermissions@domain.com",
        "password": "correct-horse-battery-stable",
        "schema": "Adldap\\Schemas\\ActiveDirectory",
        "use_tls": false
    }
}
```

The following options may also be specified:
```json
{
    "emailAttribute": "The attribute that is used to store e-mail addresses in LDAP. Defaults to 'userPrincipalName'.",
    "rawFilters": [
        "Array of raw ldap filters to use",
        "See https://adldap2.github.io/Adldap2/#/searching?id=raw-filters for more details",
        "Defaults to empty array"
    ]
}
```