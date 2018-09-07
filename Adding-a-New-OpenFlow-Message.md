# Adding a New OpenFlow Message

In this example we implement a hypothetical OpenFlow message to reply the maximum number of queues supported by the switch. It is a toy example that focus on a direct extension to OpenFlow. New messages could also be created through the use of experimenter messages in a similar fashion to the following example. 

The code below shows the initial code to define a new message. First, a new type is added to the OpenFlow message types and two structs are defined: one for the network message format and another for internal usage in the switch.

```C
/* file:include/openflow/openflow.h 
 * Add OFPT_MAX_QUEUE_REPLY 
 * after the last defined type
 */
enum ofp_type {
     OFPT_HELLO = 0,
     ...
     OFPT_METER_MOD = 29,
     OFPT_MAX_QUEUE_REPLY = 30
}

/* file:include/openflow/openflow.h 
 * Struct representing the reply. 
 * All OpenFlow messages are 8 bytes 
 * aligned, thus padding is added
 */
struct ofp_max_queues_reply{
    struct ofp_header header;
    uint16_t max_queues;
    uint8_t pad[6];
}

/* file:oflib/ofl-messages.h
 * Internal representation of 
 * OFPT_MAX_QUEUE_REPLY.
 */ 
struct ofl_msg_max_queue_reply {
    struct ofl_msg_header header;
    uint16_t max_queues;
}

```

The following step is to implement the packing and unpacking of the message. Notice that for the switch the most interesting case is packing, as the message will be sent to a controller. On the other hand, by implementing unpacking, the function can be used by the controller side to unpack the message. For example, the dpctl code relies on the oflib to unpack received messages. 

The code below presents the code to pack and unpack of the example message. After adding each function, there is need to add the new type to be handled by the functions **ofl_msg_pack** and **ofl_msg_unpack** for pack and unpacking respectively. I will not add the code here as it should be trivial from that point. 

```C
/* file:oflib/ofl-messages-pack.c
 * Pack: convert the internal message to an 
 * OpenFlow binary message
 * to  be sent across the network
 */
static int
ofl_msg_pack_max_queues_reply(struct ofl_msg_queue_reply *msg, uint8_t **buf, size_t *buf_len) {
        struct ofp_max_queues_reply *rep;
        /* Allocates memory for the OpenFlow message
        *buf_len = sizeof(struct ofp_max_queues_reply);
        *buf     = (uint8_t *)malloc(*buf_len);
        /* Point the struct to the buffer address 
         * By doing it we can simply set the struct fields.
         */
        rep = (struct ofp_max_queues_reply *)(*buf);
        /* It is important to set the variables in network order */
        rep->max_queues =  htons(msg->max_queues);
        memset(rep->pad,0,sizeof(rep->pad));

        return 0;
}

/* file:oflib/ofl-messages-unpack.c
 * Pack: convert the received OpenFlow network message 
 * to the switch internal struct
 */
static ofl_err
ofl_msg_unpack_max_queue_reply(struct ofp_header *src, size_t *len, struct ofl_msg_header **msg) {

    struct ofp_max_queues_reply *rep;
    struct ofl_max_queues_reply *irep;

    /* Check if the message has the expected size */
    if (*len < sizeof(struct  ofp_max_queues_reply)){
        OFL_LOG_WARN(LOG_MODULE, "Received MAX_QUEUE_REQUEST message has invalid length (%zu).", *len);
        return ofl_error(OFPET_BAD_REQUEST, OFPBRC_BAD_LEN);
    }
    *len -= sizeof(struct ofp_max_queues_reply);

    /* Extract the field from the OF message */
    rep = (struct ofp_role_request *) src;
    irep = (struct ofl_msg_role_request *) malloc(sizeof(struct ofl_msg_role_request));

    irep->max_queues = ntohs(rep->max_queues);
    *msg = (struct ofl_msg_header *)drl;
    return 0;
}
```
