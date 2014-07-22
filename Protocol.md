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

A response to a System Getcommand is structured like this:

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

the System object now contains several values, detailed below.

The Version value is the version number for the Workbench Controller.

The Talkers value is the number of Talker Streams the Workbench Controller has.

The Listeners value is the number of Listener Streams the Workbench Controller has.

