# Remote Client

The RemoteClient class is a base class that the two example clients, WorkbenchClient and AudioPatchbayClient, are derived from. It contains general purpose functions that are shared between the two example clients.

Below is an explanation of each function, and where applicable, a sample block of JSON code to show how a command sent by the function would look, and how a response to the command would look.

Where applicable, variables will be explained as well.

# Variables

The uint32 variable 'magicNumber' is the magic number written to the start of the packet that has to match at both ends of the connection. The derived classes have their own magic numbers that they use for this purpose.

The bool variable 'hostCurrentlyChangingProperty' is used to determine whether the host is currently changing a property. Using a bool variable this way works due to the InterprocessConnection class being set to send callbacks on the message thread.

# Functions

