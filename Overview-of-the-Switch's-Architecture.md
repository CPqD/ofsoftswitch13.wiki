The architecture of the switch contains all the elements of the [OpenFlow 1.3](https://www.opennetworking.org/wp-content/uploads/2014/10/openflow-switch-v1.3.5.pdf) pipeline.

The figure below gives a high level overview of the main blocks of an OpenFlow switch.

![](images/switcharq.jpg)

---

Description of components
-------------------------

This sections gives a brief description of the functionality from the switch components. It will also present any other relevant activity performed by the components. The last piece of information is about the files where one can find code related to the component.

[Packet Parser](#packet-parser)  
[NetPDL](#netpdl)  
[Flow Tables](#flow-tables)  
[Group Table](#group-table)  
[Meter Table](#meter-table)  
[Oflib](#oflib)  
[Secure Channel](#secure-channel)  
[Dptcl](#dpctl)  

### Packet Parser

The Packet Parser is the first stage of a packet after coming through one of the switch's ports.

The parser relies in an external library called [Netbee](https://github.com/netgroup-polito/netbee) to dissect the network protocol fields of packet. From the parsed fields, a matching structure is built and sent to the Flow Tables.

Besides the its main activity, the Packet Parser also performs some checks such as:

-	TTL validity
-	Addition of pipeline fields. These fields are not extracted from packets but set during the pipeline. The supported types are: inport, tunnel_id and metadata.

#### Related files

[udatapath/packet_handle_std.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/packet_handle_std.h)  
[udatapath/packet_handle_std.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/packet_handle_std.c)  
[udapath/packet.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/packet.h)  
[udapath/packet.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/packet.c)  
[nbee_link/nbee_link.h](https://github.com/CPqD/ofsoftswitch13/blob/master/nbee_link/nbee_link.h)  
[nbee_link/nbee_link.cpp](https://github.com/CPqD/ofsoftswitch13/blob/master/nbee_link/nbee_link.cpp)

***

### NetPDL

NetPDL is a description language that describes how Netbee should parse the protocols. The language uses XML and it is simple to extend from different protocols based on the descriptions currently available.

#### Related Files

[customnetpdl.xml](https://github.com/CPqD/ofsoftswitch13/blob/master/customnetpdl.xml)

***

### Flow Tables

The Flow Tables is the next step after the packet parsing. It can be considered the heart of OpenFlow since packets it is always the first component of the Pipeline and packets can even return to it.

In the switch, a Flow Table is composed of a list of flows. A flow is composed by match fields and instructions described in the OpenFlow specification. After parsed, a packet is checked for a matching entry in the Flow table. If the fields match a flow, the instructions are executed.

Some facts about the implementation:

-	Flows are stored in ordered of priority. If the priorities are equal, they are ordered by the insertion time.

-	Flow table lookup is linear. It means, matching a single packet packet has complexity O(n), where n is the number of flows. It is not very efficient when there is a big amount of flows. However it is good enough for most basic tests.

-	The number of Flow Tables in the pipeline of the switch is set to 64, but increasing it is just a matter of changing its definition.

-	The pipeline code contains the handlers for flow modification messages and flow status requests.

-	Flow tables have a list of idle and hard timeout entries ordered by the time of remotion. It allows to stop as soon as the first non expired flow is spotted. The current pipeline timeout time is 100ms. It means every 0.1s the tables are checked for expired entries.

#### Related files

[udatapath/pipeline.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/pipeline.h)  
[udatapath/pipeline.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/pipeline.c)  
[udatapath/std_match.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/std_match.h)  
[udatapath/std_match.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/std_match.c)  
[udatapath/dp_actions.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/dp_actions.h)  
[udatapath/dp_actions.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/dp_actions.c)  
[udatapath/action_set.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/action_set.h)  
[udatapath/action_set.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/action_set.c)  
[udatapath/flow_entry.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/flow_entry.h)  
[udatapath/flow_entry.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/flow_entry.c)  
[udatapath/flow_table.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/flow_table.h)  
[udatapath/flow_table.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/flow_table.c)

***

Group table
-----------

#### Related Files

[udatapath/group_entry.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/group_entry.h)  
[udatapath/group_entry.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/group_entry.c)  
[udatapath/group_table.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/group_table.h)  
[udatapath/group_table.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/group_table.c)

***

Meter Table
-----------

#### Related Files

[udatapath/meter_entry.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/flow_entry.h)  
[udatapath/meter_entry.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/meter_entry.c)  
[udatapath/meter_table.h](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/meter_table.h)  
[udatapath/meter_table.c](https://github.com/CPqD/ofsoftswitch13/blob/master/udatapath/meter_table.c)

***

Oflib
-----

#### Related Files

[oflib](https://github.com/CPqD/ofsoftswitch13/tree/master/oflib)

***

Secure Channel
--------------

#### Related Files

[secchan](https://github.com/CPqD/ofsoftswitch13/tree/master/secchan)

***

Dptcl
-----

#### Related Files

[utilities/dpctl.h](https://github.com/CPqD/ofsoftswitch13/blob/master/utilities/dpctl.h)  
[utilities/dpctl.c](https://github.com/CPqD/ofsoftswitch13/blob/master/utilities/dpctl.c)
