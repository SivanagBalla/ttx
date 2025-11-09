# Problem Statement
We connect to routers via telnet something like telnet <IP> <port>. The problem
with this approach is that at a time only one connection can be made.
If we try to connect to same IP and port, we get connection refused error.

The idea is to have a utility/tool that will allow multiple conenction to be made
to same ip port. 

# Solution proposal
I'm thinking to implement server client approach to solve this where server will
do telnet and it will multiplex input/output to all clients.
Server will always be running. user will invoke the client using <IP> <Port>.
Client will connect to server. Server check if telnet connection is already opened
to that IP and port. If none exists it will spawn a telnet session.  it will
redirect all output from telnet session to all clients conencted. Inputs from all clients will be 
sent to telnet session. If multiple client send input at the same time, don't worry, just
send all input to telnet session as it is received.

## here are more requirements
 - Both server and client uses python3
 - Server uses python environemnt at /nobackup/siballa/py311
 - Server uses linux telnet command to connect
 - Clients shouldn't use buffered input. all input as and when typed should be sent to server which inturn sends to telnet session
 - Same with output from telnet session. all output will be immediatley sent to all clients
 - Server will listen for connections from all interfaces
 - connection between server and client is a tcp
 - client uses Python version 3.5.0 which is available at system level. no virtual environment required
 - Client script name will be 'ttx'
 - The client that connects first with a unique IP and port will be primary. If primary client disconnects, then all other client 
   for that ip and port will be disconnected
 - Secondary client disconnect will not make server to close the telnet session
 - When client connects as secondary, it should print 'x more clients active'.
 - Secondary clients will connect in read-only mode by default which means, all input from the client is not sent to server. 
   if client is invoked with "-rw", then both input and output will be enabled.

 - The linux telnet command enters command mode when 'ctrl + ]' is entered.
 - Server should intercept this key. it should not send this to telnet session right away. It should enter command mode for the client that invoked this sequence.
 - Server implements its own commands which should be processed by server. if the 
   command entered is not server specific command, it should be passed to telnet session. input buffering can be enabled in this mode if required. Let me know if this is required.
 - Server will implement below comamnds
   - prim: this will make the current client as primary
   - second: this will make the current client as secondary and the next client as primary
   - clist: this will list all clients, Primary will be marked with '*'. i use tmux, so tmux window pane information of client should be printed. tmux information is not available all the time, handle this scenario. Display remote IP in this case if possible. Display 'idle' information, 'idle' information refers to time since the client sent any input
   - enable: will enable input from the secondary client
   - disable: will disable input from the secondary client (Read-only mode)

