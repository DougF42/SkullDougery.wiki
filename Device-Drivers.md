### Device Drivers:
This is a generic term for any class that can receive a message. Such a class must inherit the DeviceDef class, and implement an instance of 'callBack'.

On startup, the Device Driver registers itself with the sequencer as the handler for a specific TASK_NAME (defined in Messages.h). When it is time to deliver a message to the driver, the driver's callBack member is called.

### callBack member
The callback member has one argument - a const pointer to the message (which should not be modified).

This member function is called in the context of the Sequencer, so the callback routine should run as quickly as possible - the sequencer is tied up until it returns. 

Typically, the guts of the driver run in its own task.  The callback ques an action or otherwise notifies its driver of the needed action, and returns immediately.

Note that you must copy any needed information from the message before returning - the Sequencer deletes the message as soon as the callBack returns.

### ACTIONS
The driver callback is allowed to que actions, but _must_ use the 'Sequencer::queActionFromCB' routine to avoid locking issues. (Outside the context of the callback, all code _must_ use 'Sequencer::queAction'.

The event numbers from 0 thru 10 are reserved for system control purposes. These are defined in messages.h. The currently defined events are:
* EVENT_ACTION_NONE:  This event should be ignored.
* EVENT_ACTION_REGISTERED: This notifies the driver that it is registered.
* EVENT_ACTION_SHUTDOWN:  This notifies the driver that it should close any files or devices and shut down._ (TODO: Is this really needed?) _

The driver may use event numbers above 10 to define its own actions. These are unique to each driver, so need not be coordinated between drivers.
