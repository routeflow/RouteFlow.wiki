RFProtocol is the format used to share information between RouteFlow components. It is derived from the files [rflib/ipc/RFProtocol](https://github.com/routeflow/RouteFlow/blob/master/rflib/ipc/RFProtocol) and [rflib/ipc/msgen.py](https://github.com/routeflow/RouteFlow/blob/master/rflib/ipc/msgen.py).

## Generating RFProtocol code

The RFProtocol file defines the structure for the messages, and the msgen.py script converts this format into the Python and C++ code. To generate the C++ and Python code:

``$ cd rflib/ipc; python ./msgen.py RFProtocol``

## Message Syntax

    MessageName
        Type FieldName
        Type FieldName2
        ...
    
    MessageName2
        ...


### Valid types

* bool
* string
* i8 - 8-bit integer
* i32 - 32-bit integer
* i64 - 64-bit integer
* mac - 48-bit MAC address
* ip - IPv4 or IPv6 address
* match - RouteFlow "match" structure
* action - RouteFlow "action" structure
* option - RouteFlow "option" structure
* match[] - Array of matches
* action[] - Array of actions
* option[] - Array of options