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
* The server manages a list of files that can be edited. When connecting, the client receives a list of existing files.
* Clients can create new files by ticking the "New file" box and typing the requested filename in the appropriate field.
* Each file has an owner that is set at file creation time. The owner is identified by a username/password combination.
* Only the file owner and authorized edits can access the file. The author can add or remove editors interactively while editing. Editors are identified by a username/password combination. Online editors who lose their editing privilege are kicked out.
* Only a single version of file is correct, if somebody tries to modify some part that's being modified by somebody else, it shouldn't be allowed.
* The authorization list also has tenacity.

### Design decisions
* We chose regular client/server approach. Server keeps all the files and allows clients to connect to the files (if they know password) and modify them online only. Clients can add new files. Server manages all updates to the file and also ensures that conflicts are handled.
* To ensure that edits are not conflicting, we chose to lock the row that is being edited. Once there's some modification to the line, it is locked and only that particular collaborator can change it during the lockdown - edits by any other collaborator for that line are discarded. Once a fixed amount of time has passed since the author has last made a modification, the lock is released and others can again modify it. There is a visual indicator for locked lines. Once the lock is released, the server updates all clients with the current version (in case there's been some local modifications). This approach allows several collaborators to modify text at the same time at different document locations - which is very often the regular use case - but still maintain the integrity.

## Network architecture and protocol
### Protocol
We are using TCP. Both the client and server follow the same message structure. 
#### Message structure
    MSG_LEN | IDENTIFIER | ROW_NR | COL_NR | PAYLOAD
First, each message starts with fixed length (32) block that determines the length of the rest of the message. Then comes the message type (length 1). As we are mostly modifying some text coordinates that have both row and column attributes, we also include those fixed length fields in each message. Finally comes the rest of the message - it can be the letter to insert, updated line content, the entire initial text etc. All numbers are sent as strings with padded '0'-s in the left.<br/>
Explicitly sending the message length allows to parse it much more easily. It does create some overhead though, but currently we focused more on clearness than performance.

#### Message types
* RSP_OK - OK
* INIT_TXT - sends the entire file content from server (filename has already been specified)
* INS_CHAR - sends the coordinates and char to insert, special handling for 'enter' and 'backspace/delete'
* BLOCK_LINE - sends the row number that's not allowed to be modified by the client
* UNBLOCK_LINE - sends the row number that can now be modified again - it was previously locked
* GET_LINE - sends the line nr and its content from server, overwrites the local client copy on that line
* FILE_LIST - send the number of FILE_ENTRY's that follow it.
* FILE_ENTRY - send a file name to be listed in the client's available options
* TERM_CONNECTION - termination message to client
* FILE_OWNER - indicates that client is file owner
* FILE_EDITOR - indicates that client can modify file, but is not the owner
* FILE_NOAUTH - indicates that client cannot see/modify file
* USER_FILENAME - sends filename
* USER_NAME - sends username
* USER_PW - send password


#### Client protocol state machine
This is written from the view of the client. 
![Protocol state machine](http://kodu.ut.ee/~raulmreb/statechart_client.png)

## GUI design
In terms of UI we went for as simple of a UI as we could. We were considering adding different lock backgrounds for different users (which could be done fairly easily), but sadly we ran out of time. We kept in mind that during the initial homework announcement it was said that just plain-ascii-as-simple-as-possible kind of solution would be fine.
![UI mockup](http://kodu.ut.ee/~raulmreb/UI.png)
## Code design
We did not follow any frameworks, most of the code came out of trying things out and then finding that the result wasn't *too* horrible. In the end things did get perhaps slightly out of hand - we feel like the FileManager and Server classes could be united.   

![Class model](http://kodu.ut.ee/~raulmreb/DSHW1.png)

Our main components are Clienthandler, Wordsmith and FileManager. The server itself does very little - it just spins up the different threads.   
The Filemanager is a singleton which manages the loading and storing of text files in addition to handling the permissions of each file. The Filemanager spins up a Wordsmith for each file.   
The Wordsmith contains the file's contents in memory and is mainly responsible for managing the changes that the clients make. The Wordsmith keeps a list of all Clienthandlers which are connected to that particular file. Whenever a change is made, the Wordsmith is the place where it is first handled and then propagated.   
A LineLockHolder is a thread, which sleeps for a fixed amount of time until it releases the lock of a given line. Once it releases it, it also notifies all those who are subscribed to that file of its release. It can be poked to extend the time it sleeps (in case someone continually changes a line).  
A ClientHandler is a thread that manages the interaction between the client and the server - it handles the initialization of the session and it receives updates from the client.  

The general flow from the server side is as follows:
* The server is created, and FileManager is created.
* The server initializes the socket, starts to listen.
* The client connects, a ClientHandler is made to interact with it. The server goes back to listening.
* The ClientHandler retrieves the list of files from the FileManager and sends it to the client.
* The ClientHandler waits for a response and parses it, retrieving the user-specified filename, username and password.
* The ClientHandler asks the FileManager for the Wordsmith which corresponds to that filename.
* If the file or Wordsmith already exist, the FileManager checks if the client has permissions for it, and if it does, it returns the Wordsmith. If a file by that name does not exist, it is created, and the wordsmith is given to the client along with ownership permissions.
* The ClientHandler sends the permissions bit to the client.
* If the client was not authorized, the ClientHandler closes the connection. 
* If the client was authorized, it will request the contents of the file. The ClientHandler will retrieve the file contents from the Wordsmith and send it to the client. Then the ClientHandler thread falls into a listening/serving loop.

In the case of INS_CHAR from client:
* The ClientHandler notifies the Wordsmith that the client wants to insert such a character. The Wordsmith checks if the client has privileges for such a line (it might be locked). If the line is unlocked, it will grab the lock and create a new LineLockHolder for that lock with the ClientHandler set as the author - all requests to change that line from that ClientHandler will be approved and will extend the duration of the lock, others will be discarded. A BLOCK_LINE message is sent to all other clients connected to that ClientHandler along with the INS_CHAR that the client sent. Once the LineLockHolder expires and the line is unlocked, the LineLockHolder thread will send unblock messages to all other clients connected to that ClientHandler.

In the case of REM_USER from client:
* The ClientHandler checks if the client has permissions to do this action.
* The ClientHandler notifies the Wordsmith that such a user should be removed as an editor of this file.
* The Wordsmith kicks that user out by ending their connection.
* The Wordsmith forwards that message to the FileManager, which updates the permissions dictionary and writes the changes to disk immediately.

In the case of ADD_USER from client:
* Same as above, but less kicking.

![Client class model](http://kodu.ut.ee/~raulmreb/DSHW1_Client.png)
The client side classes are a lot simpler - it consists of two threads - the main thread and a listener thread. The main thread does all that's needed, the listener thread is started once the mainloop is started and is just responsible for displaying the updates that come from the server.


## Testing strategy
Since the development time and testing time both are limited, the main goal of the testing is to validate that desired functionality works on most of the time. This means that we don't plan to test all edge cases. Also, the main focus will be on system testing by simulating real users. We don't plan any unit tests. Also, testing assumes that basic things work atleast generally - no testcase for "server starts".

The functionality to test by descending priority is as follows:

1. Basic functionality of multiple users modifying the file works. All keypresses are registered, saved in server and updated on other clients screens. As our locking strategy is based on locking lines, it's important that new  lines and line merging is done properly.
1. Locking and unlocking of rows works as intended. If one client starts writing, the row is locked and others cannot access it. Unlocking also updates the non-author connected clients. Row adding/removing works.
1. File content can be retrieved after disconnection. 
1. Authorisation and user rights work properly. Only clients who have been added by file owner should access the file.
1. Server can handle sudden client disconnections. Also that it can handle Ctrl+C. No file content should be lost and be recovered if server is started again.
1. Server can handle a large number of concurrent client and modifications simultaneously.

### Testcases
Unless specified, it is assumed that server has been started and can be reached, that client tries to connect to correct ip:port of server.

1. Client starts application and connects to server.  
    Expected result: Server filelist is displayed and client can select filename. Client cannot modify text box.
2. Client enters username and password, new file name and selects new file. Enters 'submit'.  
    Expected result: If no such file existed in the server, the file is created. Owner is set to user, and owner/password are saved. Client sees empty textbox which he can modify. Client has "add/remove editors" button.
3. Client has file open, click add editors button. Client enters username and password, then submit.  
    Expected result: Server saves associates entered username and password with filename and saves the info.
4. Second client connects and selects existing file that first client has open and username/password has been created for second client.  
    Expected result: Second client receives current file content and can start modifying it.
5. Two clients connected to file. One enters new symbols on the textbox.  
    Expected result: Added symbols are shown on other client screen in correct place. The line that symbols are being added is shown with different background, indicating that it's locked. Lock is removed after few seconds (this applies to all cases)
6. Two clients connected to file. One enters new line to textbox.  
    Expected result: Other client sees the newline on correct place, both new and old line are shown locked.
7. Two clients connected to file. One deletes (backspace and del) a char.  
    Expected result: Other client has also the respective char deleted. Row is shown locked.
8. Two client connected to file. One deletes/backspace such that two lines are merged.  
    Expected result: Lines are properly merged on other client screen. The row is shown locked.
9. Two clients connected to file. Modifications are done over multiple lines and combinations.  
    Expected result: All modifications are shown properly on other client screen.
10. Two client connected to file. There's been modification by first client and row is shown locked on second client screen. Second client modifies the locked row.  
    Expected result: Second client can modify it and see the modification while row is locked. Once lock is removed, the line is overwritten on second client screen by what first client has.
11. The locking overwrite works when adding newline on the locked row.
12. The locking overwrite works when trying to merge locked row.
13. Client has created a file and added some content to it. Then disconnects. Then stars the client app again. Selects the file he created and enters correct username/password.  
    Expected result: client sees the content being the same as when he disconnected.
14. Client select existing file and enters not valid username/password.  
    Expected result: Client cannot get access to file and recieves notification about that.
15. Client has been added as editor by owner to a file. Owner clicks on the remove button and removes the user. The removed user tries to access the file.  
    Expected result: Client cannot get access to file and recieves notification about that.
16. Client closes the application forceably (Ctrl+C).  
    Expected result: Server should show note about client disconnection and continue serving others. There should be no data loss.
17. Server closed foreably.  
    Expected result: All client connections closed and clients get note about server disonnection. There should be no data loss.
18. Connection lost between server and client. Connection established over internet.  
    Expected result: Both sides should show notification about lost connection. No dataloss in server.
19. Connect three clients to same file simultaneously. All are modifying separate part of the file concurrently (well, as concurrently as one person can simulate).  
    Expected result: all modifications are shown properly.
20. Connect 6 clients to the same file. One is modifying.  
    Expected result: All should get the update.
21. Connect two clients over internet. Do conflicting modifications.  
    Expected result: Conflicts are resolved correctly.

## Testing results
Unless otherwise indicated, testcase results were as expected and unremarkable.

12 - The response was not consistent. Sometimes the row was shown correctly on the author side and was getting warped on the other client. Sometimes it was the other way around. Server saved the correct version - lock existed properly. Error turned out to be missing lock timer and was fixed.  
18 - Since TCP timeout is very long, nothing really happens when connection is lost. Neither side gets notification. Changes during the disconnection time are lost. After connection resumes, the client can continue modifying the file.  
19 - As much as I managed to simulate concurrent insertion, the result was ok.  
20 - Updating was working nicely.
21 - Couldn't perform the test 


## Reflection
### What was hard?
Getting started. A week or two before the deadline, we were doing the lab assignments thinking we should complete those beforehand. We then figured it would be more practical to just get started with the homework and learn as we go and that was definitely the right call. Starting earlier would have been the dream, but that can be said for almost anything. Realizing earlier that we should just focus on the homework first instead of the lab assignments would have given us some extra progress. However it should be noted that we are not students for whom the contents of the assignments are completely foreign - surely there are students who would benefit greatly from doing the labs beforehand. For us, the benefit would mostly have been in the design patterns we could have utilized if we did the labs. 
### What was confusing?
Python. One of our team members has a strong dislike for python, and in general all of us miss dealing with a statically typed, compiled language. It is frustrating to run into errors caused by typoes halfway into runtime, or have to launch the application every time to check if there is any type mismatch you accidentally made. Or having to test different code paths to make sure every line of code is ran at least once.. These problems can all be avoided by using a statically typed and compiled language and having that knowledge in the back of your mind while you run into them is frustrating.

In terms of more concurrency-related things, some of us kept forgetting that threads and objects are not the same thing - while you may extend the thread class, when you call one of its methods with another thread, it will not be the thread which the object is linked to. 

In many cases we had doubts on what is the best way to proceed - do we create a single queue where everyone puts their inputs and the server processes them one at a time? Do we lock lines? Eventually we decided to just try things out and see how they work and then decide, and (perhaps luckily) we landed on something that works right away.

Additionally writing the documentation was very confusing since it gives such a large amount of points and we're unsure what exactly is expected of us or how detailed of a report is needed - for instance since we started late and didn't follow the flow of the task given in the assignment, should we go and create models for a program we've already made as if we're in the designing phase? Are some of the models required for our benefit or yours - are they to help us code or to help you understand the code. If it's to help us code, then perhaps it is fine if we omit them since the program is done anyway. If they're for you to help understand what we've done, then if we manage to explain our solution in other ways, is it still vital that we've drawn up that specific model? These are all questions which are fairly confusing for me. Hopefully we have been able to explain how our solution works to you and if we missed some models, that we wouldn't lose points over that.

### What was easy?  

The programming! Programming is fun, even if you do it in python, so actually writing the program was easy and relatively smooth.

### What would you do differently if you had the chance to do it again?

Start earlier, but that's a given. Do the labs if possible - mostly because the code did end up having some unnecessary complexity on the server side of things, so we want to see if we could make things cleaner by following some design pattern. I would also ask beforehand about the importance/detail of the models in documentation.