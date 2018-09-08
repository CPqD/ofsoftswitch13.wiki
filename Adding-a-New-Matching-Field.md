In this tutorial, you will learn how to add support for a new matching field in BOFUSS.   
The idea is to add support to TCP flags, since it is not present in the OpenFlow 1.3 specification.  
(Support to TCP flags was added to [OpenFlow 1.5](http://www.opennetworking.org/wp-content/uploads/2014/10/openflow-switch-v1.5.0.noipr.pdf) and it is usual to receive questions if BOFUSS supports it.)  

# Topics
[What do I need to know?](#what-do-i-need-to-know)  
[Overview of a NetPDL description](#overview-of-a-netpdl-description)
 
## What do I need to know?

* The switch uses an external library called [Netbee](https://github.com/netgroup-polito/netbee) to perform packet parsing.  
Netbee can quite a pain when it comes to installing in newer version of Linux distros, but it is makes life easier when it comes to extending the parsing functionality of the switch. 

* There is a file named customnetpdl.xml in the root directory of the switch. It contains the description of protocols needed by Netbee to perform packet parsing.

* You do not need to be an expert in XML or be experienced with Netbee to be able to add a new protocol or a new field. You just need to base your code in a similar protocol already included in the file. This guide will also give an overview of the XML fields that matter for the switch. If you are not happy about it and want to know a lot about it, I do recommend checking [article that describes the NetPDL format](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.108.4361&rep=rep1&type=pdf). 

* OpenFlow Extended Match (OXM).  
The OpenFlow Extended Match (OXM) is a flexible Type-Value-Lenght format defined to support extensible match fields. Each field has a header composed of Class, Field Type, OXM Hasmask flag and the Lenght. For example, the IP source is defined as: 
 **class = 0x8000, Type = 11, HasMask = 0 and Lenght = 4**.  
  If the field is masked HasMask should be 1 and the Lenght of the value is 8, because there are IP and its respective mask.  
It is recommended to read the specification to make it clear you become familiar with the idea. It is the basic knowledge to create your own match field.

## Overview of a NetPDL description

A very simple and easy to understand example is UDP. The XML presented below is a full NetPDL description of the UDP fields required to parse the protocol with Netbee. Do not bother about the NetPDL field, as you will find it in the customnetpdl.xml file. We only care about the protocol description.

```XML
<?xml version="1.0" encoding="utf-8"?>
<netpdl name="nbee.org NetPDL Database" version="0.9" creator="nbee.org" date="09-04-2007">
<protocol name="udp" longname="UDP (User Datagram protocol)" showsumtemplate="udp">
        <format>
                <fields>
                        <field type="fixed" name="sport" longname="{0x8000 15}" size="2" showtemplate="FieldDec"/>
                        <field type="fixed" name="dport" longname="{0x8000 16}" size="2" showtemplate="FieldDec"/>
                        <field type="fixed" name="len" longname="Payload length" size="2" showtemplate="FieldDec"/>
                        <field type="fixed" name="crc" longname="Checksum" size="2" showtemplate="FieldHex"/>
                </fields>
        </format>

        <visualization>
                <showsumtemplate name="udp">
                        <section name="next"/>
                        <text value="UDP: port "/>
                        <protofield name="sport" showdata="showvalue"/>
                        <text value=" => "/>
                        <protofield name="dport" showdata="showvalue"/>
                </showsumtemplate>
        </visualization>
</protocol>
</netpdl>
``` 
In the code above, the first line describing the protocol should be straightforward, as it just presents the short and long name of the protocol. For the switch the most important part is the **name**, as it is used to access the parsed fields. 

The protocol format comes next with the description of fields. For example, the description of the source port is as follows:
```XML
<field type="fixed" name="sport" longname="{0x8000 15}" size="2" showtemplate="FieldDec"/>
```
* *Name* is used to access the parsed field.
* *size* must refelect the of the field in the protocol header, so fields are parsed correctly.
* *longname* value is little hack. Previously the parsing required to specify the class of the OpenFlow match and the OXM type defined by the specification. In the case of the UDP source port, the class is 0x8000 and the type is 15. **Regardless of its presence, it is not used for the parsing in the current version of the switch.**

## TCP flags in the NetPDL description

The TCP protocol is already fully described in the [customnetpdl.xml file](https://github.com/CPqD/ofsoftswitch13/blob/master/customnetpdl.xml). Let's take a look how the description of TCP flags look like.

```XML
<field type="bit" name="flags" longname="Flags" mask="0x003F" size="2" showtemplate="FieldHex">
    <field type="bit" name="urg" longname="Urgent pointer" mask="0x0020" size="2" showtemplate="FieldBin"/>
    <field type="bit" name="ackf" longname="Ack valid" mask="0x0010" size="2" showtemplate="FieldBin"/>
    <field type="bit" name="push" longname="Push requested" mask="0x0008" size="2" showtemplate="FieldBin"/>
    <field type="bit" name="rst" longname="Reset requested" mask="0x0004" size="2" showtemplate="FieldBin"/>
    <field type="bit" name="syn" longname="Syn requested" mask="0x0002" size="2" showtemplate="FieldBin"/>
    <field type="bit" name="fin" longname="Fin requested" mask="0x0001" size="2" showtemplate="FieldBin"/>
</field>
``` 
The TCP flags require a mask field, because it is part of the 16 bits that compose the TCP data offset(4bits), reserved(3 bits). Then, come the 9 bits of the TCP flags. Masks also make it possible and easy to parse the value of each individual flag as seem above.

## Adding OpenFlow Extended Match definition  

