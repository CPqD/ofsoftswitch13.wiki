So you finally have your amazing message to query the maximum number of queues supported by a port.  
([Don't you? You should check it out first](https://github.com/CPqD/ofsoftswitch13/wiki/Defining-New-Messages))

**But where and how to handle that received *OFPT_MAX_QUEUE_REQUEST* and how to send the *OFPT_MAX_QUEUE_REPLY*?**

This guide will show you the minimal and necessary steps to have a new functionality operating in the switch.

***

## Implementing the Message Handler 

There is not an specific place to implement the function to handle the message. Most of the functions are implemented on [udadapath/dp_control.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/dp_control.c), but the functions that handles flow and table modification are implemented at pipeline.h or group modifications handled in the file group_table.h.   It usually comes to which kind of element is related to the message.   

For our example, the handlers will be implemented [udadapath/dp_control.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/dp_control.c). 

***

## Datapath Control

The first step is to find the function that dispatches control messages to the appropriate handler.  
This function is found on [udadapath/dp_control.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/dp_control.c). The function declaration is as follows:

```C
ofl_err handle_control_msg(struct datapath *dp, struct ofl_msg_header *msg, const struct sender *sender)
```

As one might expect, a long switch handles all type of supported OpenFlow messages. 

```C
switch (msg->type) {
   case OFPT_HELLO: {
            ofl_msg_free(msg, dp->exp);
            return 0;
        }
        case OFPT_ERROR: {
            return ofl_error(OFPET_BAD_REQUEST, OFPBRC_BAD_TYPE);
        }
   /* And so on */
}
```

 
