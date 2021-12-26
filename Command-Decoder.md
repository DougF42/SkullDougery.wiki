# CommandDecoder class
This class takes as input a stream of data containing commands, and (when an EOL is detected) interprets the embedded command, causes the command to occur, and returns an appropriate response that can be sent back to the source of the command. It is intended to be implemented once for each input channel (e.g.: UDP, Serial, etc). 

Responses to commands are returned as a string thru the `postResponse` function (more on this in the [Reponses](#responses)  section below) 

Commands from a given source are interpreted sequentially - one must complete before the next is processed. 

# General Format
`<cmd> <param-List>... <eol>`

The format for these commands are based loosely on Unix shell commands - short command names, and the list of parameters for that command are separated by spaces. If the argument is a string that contains spaces, then the string can be surrounded by matching single or double quotes. The enclosed text will then be treated as a single parameter.

There is a maximum length to a command, determined by the size of the internal cmdBuf.

**EOL** in a stream is determined By the presence of a CR or LF character, OR if a EOL flag is set when data is entered into the decoder.

Each command will be responsible for the arguments that it requires.

# Delivering data to the command decoder.
Stream of command text is fed into the command decoder through the `tokenize` function. The specified length must be the length of the string to decode _(an embedded NULL will generate an error)_.  In addition, if the endLineFlag parameter is TRUE, then the decoder will assume an EOL after the current buffer _(if an EOL also occurs in the string being submitted, BOTH EOL conditions will be recognized and processed)_.

# RESPONSES
When a EOL condition is recognized, the command is fully processed (until then we are only adding characters to an internal buffer).  A response to the command _as a text message_ is returned thru the 'postRespose' callback function (which will be implemented by the caller). This response may be an error message from the decoder, error message from the command, or a success message. The 'errCode' argument helps the caller recognize the cause. 



