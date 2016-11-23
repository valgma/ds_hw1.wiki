# Collaborative text editor

## Team members and repo
### Repo
https://github.com/valgma/ds_hw1
### Team members
* Raul-Martin Rebane
* Lembit Valgma
* Hiie Vill

## Modelling and design

## Network architecture and protocol
### Protocol
We are using TCP. This allows the protocol to be fairly simple. Both the client and server follow the same message structure. 
#### Message structure
    MSG_LEN | IDENTIFIER | ROW_NR | COL_NR | CONTENT
First, each message starts with fixed length (32) block that determines the lenght of the rest of the message. Then comes message type (length 1). As we are mostly modifying some text coordinate that has both row and column attribute, we also include those fixed length fields in each message. Finally, comes the rest of the message - it can be letter to insert, updated line content, entire initial text etc. All numbers are sent as strings with padded '0'-s in the left.<br/>
Explicitly sending the message length allows to parse it much more easily. It does create some overhead though but currently we focused more on clearness than performance.

#### Message types
* GET_FILE - send file name asking for it's content
* NO_FILE - send file name, letting know that it doesn't exist
* INIT_TXT - sends the entire file content from server (filename has already been specified)
* INS_CHAR - sends the coordinates and char to insert, special handling for 'enter' and 'backspace/delete'
* BLOCK_LINE - sends the row number thats not allowed to be modified by client
* UNBLOCK_LINE - sends row number that can now be modified again, it was previously locked
* GET_LINE - sends line nr and it's content from server, overwrites the local client copy on that line
* FILE_LIST - ask/send list of existing files on the server
* FILE_ENTRY - send file name to be created by server
* TERM_CONNECTION - termination message to client
* RSP_OK - OK

#### Client protocol statemachine
![Client protocol states](https://drive.google.com/open?id=0BxVV26ICr9gYN09sVVhpTDR4bW8)

## GUI design

## Testing strategy

## Testing results

## Reflection