## START_HEADER: Header Extension
Implemented as a placeholder for sending multiple headers in a single request. Allows chaining multiple packet types together. Control signal 1 determines how many headers will follow this header, making any n-length reads be just the length of a packet times control signal 1. The n number of headers will be read and parsed in order after reading, therefore any data sent with an extended header should be in the same order as each header.

## START_TEXT: Text Section
Sending data in a predetermined manner, allows sending any possible byte without misinterpretation. Text is divided into segments within the section, control signal 1 determines the number of text segments and control signal 2 determines the length of each text section. Maximum of each text segment or number of segments is therefore 255. Total bytes read should then be the product of both control signals.
If both control signals are 0, then instead of an empty text section, an unknown length text section is made. In this state, the text section will read as much data as possible until it receives an END_TEXT signal. Any data that is not the END_TEXT signal can be sent, and the program will read forever until the END_TEXT signal is found.

## ENQUIRY: Ping
A simple packet, meant to be returned to the sender asap.
A standard enquiry with 0 signals is just returned with an acknowledge.
An enquiry has alternate operations based on control signal 1:

Ping will return as ping, receiver expects an acknowledge from the sender. Output is; sender sends 2 packets in rapid succession.

e.g. Client ping @ 1-0, server ping @ 0-0, client acknowledge @ 0-0

Ping will contain a data section for time, control signal 2 will note the byte width of the time. Time is expected to be network order and as unix time. Receiver will return acknowledge as usual, with signal 1 ping as usual and signal 2 as 2 to acknowledge time ping.

e.g. Client ping @ 2-8 : {0}, server acknowledge @ ping-2

## ACKNOWLEDGE: Affirmative/All Clear
A packet strictly used on return for other packets, used in tandem with the negative acknowledge in order to notify the other side of a successful or unsuccessful communication.
Should not be sent by itself, and should be refused if not anticipated.
In normal operation, control signal 1 is whatever packet type this acknowledge is responding to.

e.g. when confirming a ping, the receiver will send back an acknowledge with control signal 1 as enquiry.

## WAKEUP: Stop sleeping
A body-less packet, to only be sent after a sleep packet was sent and accepted.

## CONTROL_XXX: Special Signals
No current function.

## NEG_ACKNOWLEDGE: Invalid/Incorrect/Rejected
Used to signify the last received message was invalid in some manner.
Control signal 1 is the packet type of the message.
This is also used when an unexpected packet is received.

## IDLE: Start sleeping
Currently a cosmetic type, simply puts the server or client into a state that refuses all packets except for wakeup.

## CANCEL: Close Marker (NOT USED IN COMMS)
External marking value, for parsing and properly closing a connection once a disconnect is recognized.

## ESCAPE: Disconnect request
For orchestrating proper disconnects, allowing serverside and clientside to properly clean up any resources the connection is taking while not forcing an error condition to do so.
This packet type is just a suggestion when it comes to actual disconnects, if a disconnect is needed then it is free to happen outside of a negotiation.
In some sort of actively used connection, an ESCAPE request would be a proper disconnect, while a closing of the socket would be a forced disconnect, similar to the status of a timeout