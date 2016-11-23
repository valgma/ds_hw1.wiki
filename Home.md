# Collaborative text editor

## Team members and repo
### Repo
https://github.com/valgma/ds_hw1
### Team members
* Raul-Martin Rebane
* Lembit Valgma
* Hiie Vill

## Modelling and design
### Functionality
We agreed to implement the following functionality
* Support simple ASCII text editor using [`tkinter.text`](http://effbot.org/tkinterbook/text.htm) widget. It supports basic insertion/deletion of symbols and also key bindings - we can easily get information when some key was pressed. No fancy editor option - only keyboard input.
* Support only single character insertion/deletion. It is easier to handle and more robust. Functionality is reduced very little and if desired, multi-character insertion/deletion can be added using the same protocol.
* Any number of clients can be connected at any time. Clients see current state of the file and can modify it real time.
* Each modification to the open file is saved also in server so that collaborators would see the most recent version when connecting. Saving happens automatically.
* Server manages a list of files that can be edited. When connecting, client receives a list of existing files.
* Clients can create new files by ticking the appropriate box and typing the requested file name in the appropriate field.
* Each file has an owner that is set at file creation time. The owner is identified by a username/password combination.
* Only the file owner and authorized edits can access the file. The author can add or remove editors interactively while editing. Editors are identified by a username/password combination. Online editors who lose their editing privilege are kicked out.
* Client can create new files. Password he can distribute to desired collaborators himself by other means.
* Only a single version of file is correct, if somebody tries to modify some part that's being modified by somebody else, it shouldn't be allowed.
* The authorization list also has tenacity.

### Design decisions
* We chose regular client/server approach. Server keeps all the files and allows clients to connect to the files (if they know password) and modify them online only. Clients can add new files. Server manages all updates to the file and also ensures that conflicts are handled.
* To ensure that edits are not conflicting, we chose to lock the row that is being edited. Once there's some modification for the line, it is locked and only the original author can change it during the lockdown - edits by any other collaborator for that line are discarded. Once some time has passed since the author has last made a modification, the lock is released and others can again modify it. There is a visual indicator for locked lines. Once lock is released, server updates all clients with current version (in case there's been some local modifications). This approach allows for several collaborators to modify text at the same time at different document locations - which is very often the regular use case - but still maintain the integrity.

## Network architecture and protocol
### Protocol
We are using TCP. Both the client and server follow the same message structure. 
#### Message structure
    MSG_LEN | IDENTIFIER | ROW_NR | COL_NR | CONTENT
First, each message starts with fixed length (32) block that determines the lenght of the rest of the message. Then comes message type (length 1). As we are mostly modifying some text coordinate that has both row and column attribute, we also include those fixed length fields in each message. Finally, comes the rest of the message - it can be letter to insert, updated line content, entire initial text etc. All numbers are sent as strings with padded '0'-s in the left.<br/>
Explicitly sending the message length allows to parse it much more easily. It does create some overhead though but currently we focused more on clearness than performance.

#### Message types
* RSP_OK - OK
* INIT_TXT - sends the entire file content from server (filename has already been specified)
* INS_CHAR - sends the coordinates and char to insert, special handling for 'enter' and 'backspace/delete'
* BLOCK_LINE - sends the row number thats not allowed to be modified by client
* UNBLOCK_LINE - sends row number that can now be modified again, it was previously locked
* GET_LINE - sends line nr and it's content from server, overwrites the local client copy on that line
* FILE_LIST - ask/send list of existing files on the server
* FILE_ENTRY - send file name to be created by server
* TERM_CONNECTION - termination message to client
* FILE_OWNER - indicates that client is file owner
* FILE_EDITOR - indicates that client can modify file, but is not owner
* FILE_NOAUTH - indicates that client cannot see/modify file
* USER_FILENAME - sends filename
* USER_NAME - sends username
* USER_PW - send password


#### Client protocol statemachine
https://drive.google.com/open?id=0BxVV26ICr9gYN09sVVhpTDR4bW8

## GUI design

## Code design

## Testing strategy

## Testing results

## Reflection