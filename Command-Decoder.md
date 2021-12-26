# CommandDecoder class
This class takes as input either a stream of data, and (when an EOL is detected) interprets it as a command. It is intended to be implemented once for each input channel that might be implemented (e.g.: UDP, Serial, etc). This class causes the requested action to take place, typically by sending an appropriate message to the targeted device.

Responses to commands are returned as a string thru the `postResponse` function (more on this in the REPSONSE Handling section below) 

# General Format
<cmd> <param-List>... <eol>

The format for these commands are based loosly on unix shell commands - short command names, and the list of parameters for that command are
separated by spaces. If the argument is a string that contains spaces, then the string can be surrounded by ,atching single or double quotes. The enclosed text will then be treated as a single parameter.

There is a max length to a command, determined by the size of the internal cmdBuf.

**EOL** in a stream is determined By the presence of a CR or LF character, OR if a EOL flag is set when data is entered into the decoder.

Each command will be responsible for the arguments that it requires.

# Delivering data to the command decoder.
Stream of command text is fed into the command decoder through the `tokenize` function. The specified length must be the length of the string to decode _(an embedded NULL will generate an error)_. In addition, if the endLineFlag parameter is TRUE, then the decoder will assume an EOL after the current buffer _(if an EOL also occurs in the string being submitted, BOTH EOL conditions will be recognized and processed)_.

# RESPONSE Handling
As data is 


