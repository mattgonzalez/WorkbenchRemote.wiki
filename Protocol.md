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

## InterprocessConnection
Workbench Remote uses the JUCE InterprocessConnection class to send and receive data
over a socket.  The actual data sent over the socket consists of a four byte magic number, 
followed by a four byte little-endian message length count in bytes, followed by the JSON string.

For example, to transmit this 45 byte JSON string:

```
{
 "GetCommand": {
  "System": {
  }
 }, 
 "Sequence": 1
}
```

the following bytes are sent over the socket:

```
574f524b			Magic number 'WORK'
2d000000			Byte count (32 bits, endian swapped)
7b22476574436f6d	{"GetCom
6d616e64223a207b	mand": {
2253797374656d22	"System"
3a207b7d7d2c2022	: {}}, "
53657175656e6365	Sequence
223a20317d			": 1}
```

Strings are sent without a zero terminator.