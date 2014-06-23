# Protocol

The core concept is that JSON objects are used to send commands, and receive responses and event notifications.  Each packet carries a single JSON object.  Most commands are used to get or set a property value.

Commands start with a command object, followed by a sequence object.

```
{
   _command_ : 
   { 
      _command parameters_
   },
  "Sequence" : 0
}
```

For example, to query the version number and get basic information about the Workbench controller, send this message to get the current value of the System property:

```
{
  "GetCommand": {
    "System": {
    }
  },
  "Sequence": 1
}
```

Workbench will respond with:

```
{
  "GetResponse": {
    "System": {
      "Version": "Streamware Workbench 2.3.19",
      "Talkers": 8,
      "Listeners": 8
    }
  },
  "Sequence": 1,
  "Status": "OK"
}
```

Workbench fills out the System property object, and returns a response with the same sequence number as the command.  The Status object indicates the result.
