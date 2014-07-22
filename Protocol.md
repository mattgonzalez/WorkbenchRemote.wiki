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

## Workbench Controller Commands and Responses

The following is a list of commands that Workbench Remote can send to the Workbench Controller, and the responses for each command.

### GetCommand

GetCommand is a command that requests a property or set of properties from the Workbench Controller. Here is an example GetCommand:

```
{
  "GetCommand": {
    "Foo": {
    }
  },
  "Sequence": 0
}
```

The first line, '"GetCommand": {', is the command object. It is interpreted by the Controller as the command being sent across. 

The second line, '"Foo": {', is the message contained within the command. It describes the property or set of properties being requested.

The fifth line, '"Sequence": 0', is the sequence number of the command. The Controller will use this as the sequence number for its response to this command.

The second line is the one part of the GetCommand structure that will vary. 

Here is an example response to a GetCommand:

```
{
  "GetResponse": {
    "System": {
      "Version": "Streamware Workbench 2.3.23.16",
      "Talkers": 2,
      "Listeners": 2
    }
  },
  "Sequence": 3,
  "Status": "OK"
}
```

All responses to GetCommands have three values in common.

First, the GetCommand object is replaced with a GetResponse object.

Second, the sequence number is the same as the sequence number sent along with the original GetCommand message.

Third, the Status string contains a status message. Anything other than a status message of "OK" is an error message that details what went wrong; typically it is due to an invalid GetCommand message being sent.

Below are all the currently implemented properties that can be requested, what sort of responses will be received, and examples of how to structure each of them.

### System

Sending a GetCommand asking for the System property will lead to a response containing several important bits of information about the Workbench Controller, such as the version number and the number of talker and listener streams.

Here's a properly structured System GetCommand:

```
{
  "GetCommand": {
    "System": {
    }
  },
  "Sequence": 0
}
```

When sending a System GetCommand, the System object is empty, as the Workbench Controller responds with its full system information; it doesn't support requesting specific aspects of its system information.

A response to a System GetCommand is structured like this:

```
{
  "GetResponse": {
    "System": {
      "Version": "Streamware Workbench 2.3.23.16",
      "Talkers": 2,
      "Listeners": 2
    }
  },
  "Sequence": 3,
  "Status": "OK"
}
```

The structure is similar to the System GetCommand, but there are several new and modified fields.

The System object now contains several name/value pairs, detailed below.

|Name |Value|
|-----|-----|
|Version|Version number for the Workbench Controller|
|Talkers|Number of Talker Streams|
|Listeners|Number of Listener Streams|

### Talkers

Sending a Getcommand asking for the Talkers property will lead to a response containing detailed information about the talker streams. 

Here's a properly structured Talkers GetCommand:

```
{
  "GetCommand": {
    "Talkers": [
      {
        "Index": 0
      },
      {
        "Index": 1
      }
    ]
  },
  "Sequence": 1
}
```

When sending a Talkers GetCommand, the Talkers object should contain an array of JSON name/value pairs, with the name labeled "Index", and the value being the talker stream index number. In the example above, this command would request the first and second talker stream's information.

A response to a Talkers GetCommand is structured like this:

```
{
  "GetResponse": {
    "Talkers": [
      {
        "Index": 0,
        "Name": "Talker Stream 1",
        "StreamID": "0",
        "DestinationAddress": "91-e0-f0-00-fe-00",
        "Subtype": 2,
        "ChannelCount": 8,
        "Active": false,
        "FaultInjection": {
          "CorruptPackets": {
            "Enabled": false,
            "Percent": "0"
          },
          "DuplicatePackets": {
            "Enabled": false,
            "Percent": "0"
          },
          "TimestampJitter": {
            "Enabled": false,
            "Percent": "0"
          },
          "TimestampJump": {
            "Enabled": false,
            "Percent": "0",
            "Amount": "0"
          }
        }
      }
    ]
  },
  "Sequence": 1,
  "Status": "OK"
}
```
 
The structure is similar to the Talkers GetCommand, but now the Talkers object is filled with an array of detailed information about the requested talker streams.

The Talkers object now contains both name/value pairs, and several objects within it as well.

First, here are the name/value pairs:

|Name|Value|
|----|-----|
|Index|Index of the Talker Stream|
|Name|Name of the Talker Stream|
|DestinationAddress|The Talker Stream's current destination address|
|Subtype|The Talker Stream's current subtype|
|ChannelCount|The Talker Stream's current channel count|

Next, we have the FaultInjection Object, which contains several objects detailing the current fault injection settings:

|Name|Value|
|----|-----|
|CorruptPackets|What percentage of packets are corrupted|
|DuplicatePackets|What percentage of packets are duplicated|
|TimestampJitter|How often timestamp jitter is inserted|
|TimestampJump|How often a timestamp jump occurs, and how frequently|

The name/value pairs within those objects are as follows:

|Name|Value|
|----|-----|
|Enabled|Whether fault injection for this type of fault is enabled|
|Percent|How frequently this type of fault injection occurs|
|Amount|How large a timestamp jump will occur|

The third name/value pair, Amount, only applies to the TimestampJump object.

### Listeners