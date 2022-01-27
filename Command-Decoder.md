# CommandDecoder class

This is a base class for decoding and executing commands. The derived class typically implements a communication channel (e.g.: udp service) which provides a stream of characters representing commands. The derived class is responsible for reading the stream, and for sending a response to the command back to the source of the command, as appropriate for that channel. 

The derived class feeds a stream of characters (commands) to the `addToBuffer` function. When an [EOL](#EOL) is detected, the command is interpreted, and if valid it is executed. Whether valid or not, the virtual function `postRepsonse` _(implemented by the derived class)_ is called to return an appropriate response/ The response is then delivered by the derived class.

# General Format
`<cmd> <param-List>... <eol>`

The format for these commands are based loosely on Unix shell commands - short command names, and the list of parameters for that command are separated by spaces. If the argument is a string that contains spaces, then the string can be surrounded by matching single or double quotes. The enclosed text will then be treated as a single parameter.

There is a maximum length to a command, determined by the size of the internal cmdBuf.

**EOL** in a stream is determined By the presence of a CR or LF character.

Each command will be responsible for the arguments that it requires.

# Delivering data to the command decoder.
Stream of command text is fed into the command decoder through the `tokenize` function. The specified length must be the length of the string to decode _(an embedded NULL will generate an error)_.  

# RESPONSES
When a EOL condition is recognized, the command is processed (until then we are only adding characters to an internal buffer).  A response to the command _as a text message_ is returned thru the 'postRespose' callback function (which will be implemented by the caller). This response may be an error message from the decoder, error message from the command, or a success message. 
The 'respcode' argument to the `postResponse` function identifies the nature of the response.

# COMMANDS:
### General commands:
* ? or help - prints a help message, listing all the commands.
* show  - show all parameters in NVS.
   
### To control the player:
* `STOP`  - the system will stop playing the current file, and effectively rewind it so that a subsequent `RUN` will play the file from the beginning.
* `PAUSE` - the playback will be frozen, a subsequent  start will continue from that point in the file.
* `RUN`   - start  the playback.

### Network Settings
   General format is  `SET <keyword> <value-to-set>`

   value types are string (no spaces allowed!), integer, address (ipV4 address, in x.y.z.w format) or bool (we recognize any of  YES, NO, TRUE, FALSE, 1 or 0).

   ALL text is decoded case-independent, although case is preserved for strings.

   The actual 'key' is defined in the RmNvs.h file - it is the keyword shown by the 'show' command.
The following keys can be set:
* `ssid`    Text.    The ssid to use when we power up. Default `skulldougery`
* `pass`    Text.    The password for the access point `password`
* `stamode` Bool.    If `false`, we become a WiFi HUB (a.k.a: access point). If `true`, we connect to an access point. Default `false`
* `addr`    address. This is **our** ip address if `stamode==false`, or `dhcp` is false. Default `192.168.4.1`.
* `mask`    address. The is the network mask for our network. default `255.255.255.0`
* `cmdport` int      The network port we listen on for commmands. Default `100`.
* `dhcp`    bool.    Use DHCP to get an address when `stamode` == true. If false, we use '`addr`'. Default `true`

### EOL
EOL is currently indicated in either (or both?) of two ways. First, the decoder recognizes <CR> and/or <LF> as an End Of Line. Second, there is an explicit method call available to add a single EOL to the end of the current buffer.
