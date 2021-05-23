Client and server communicate in specific way. It is not hard to deduce from source code, but it is better to explicitly write down the rules of network communication between the two. Here we are going to provide such description.

### Communication type
The communication is done over TCP (port 13).

The communication is synchronous on both sides (client, server).

### Message structure
A fixed size header is often used in these types of communication, which provides the length of the payload and possibly some other meta data. This is not what is done here.

To keep it simple, every message, when thought of as a sequence of characters, consists of three parts:
- data
- separators `;`
- end of stream indication `\n`

The data is divided using separators into logical blocks; the end of stream indication tells the accepting side it has received the whole message. The logical blocks are typically mapped to some variables upon parsing the message.

We won't delve into what data in particular is sent for each action. That information is available in the [Server API](https://gitlab.mff.cuni.cz/teaching/nprg041/2020-21/zavoral/ruman/-/wikis/Server-API#bankserver) page.

##### Client to server communication
Client always initiates connection. Every message starts with two characters indicating what action does the client want the server to execute, represented by a two digit ID.

From there on, the client provides whatever data is needed for given action (divided into logical blocks using separators). When the message contains all the data an end of stream indication is added.

##### Server to client communication
Server never initiates connection. Every message starts with three characters indicating whether the request has been handled successfully (i.e. the clients intent was accomplished):
- action executed successfully - `SUC`
- action wasn't executed - `ERR`

If the action wasn't executed successfully an error message is provided as the message data. If the action was successfully executed the message data is filled with data corresponding to given action. Again, separators are used to divide the data into logical blocks and an indication of end of stream is provided at the end of the message.
