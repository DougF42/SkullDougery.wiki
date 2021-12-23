# SWITCHBOARD class

The Switchboard class keeps track of what drivers are present, and how to deliver messages to them.

When a message is sent (either with snd or snd_callback), the correct driver is identified, and its callback invoked with the given message. Note this is currently done in the context of the caller - drivers are required to minimize the time in the callback AS IF it were used in an interrupt context (Implementation note: Drivers MUST NOT call the switchboard from an ISR!).

### FUTURE:
(1) Possibility of using a queue and separate switchboard task to deliver messages. This would isolate the sender and the receiver's callback actions.