Find the Active Directory Schema version from the command-line <sup>[ref](https://nolabnoparty.com/en/finding-active-directory-schema-version/ "Finding the Active Directory schema version") [pwsh](https://github.com/jasper-zanjani/notes/tree/primary/70-740/pwsh.md#get-adobject "Get-ADObject")</sup>
```cmd
dsquery * cn=schema,cn=configuration,dc=domain,dc=com -scope base -attr objectVersion"
```
