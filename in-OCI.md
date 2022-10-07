## DB VM
- When we change shape of DB VM, it will gracefully drain connections, and OCI console showing `UPDATING`

### Password rules
PDB on DB VM system, has the following password policy:
– A minimum of 9 and a maximum of 30 characters.
– At least two uppercase characters.
– At least two lowercase characters.
– At least two special characters. 
  - The valid special characters are underscore ( _ ), a pound or hash sign (#) and dash (-).
– At least two numeric characters (0 - 9).