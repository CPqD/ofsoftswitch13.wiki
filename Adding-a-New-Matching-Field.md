In this tutorial, you will learn how to add support for a new matching field in BOFUSS.   
The idea is to add support to TCP flags, not present in the OpenFlow specification. (Support to TCP flags was added to [OpenFlow 1.5](http://www.opennetworking.org/wp-content/uploads/2014/10/openflow-switch-v1.5.0.noipr.pdf) and it is not usual to receive questions if BOFUSS supports it.)  

# Outline
[1. What do I need to know?](#1-what-do-i-need-to-know)  
[2. Overview of a NetPDL description](#2-overview-of-a-netpdl-description)
 
#1. What do I need to know?

* The switch uses an external library called [Netbee](https://github.com/netgroup-polito/netbee) to perform packet parsing.  
Netbee can quite a pain when it comes to installing in newer version of Linux distros, but it is makes life easier when it comes to extending the parsing functionality of the switch. 

* There is a file named customnetpdl.xml in the root directory of the switch. It contains the description of protocols needed by Netbee to perform packet parsing.

* You do not need to be an expert in XML or be experienced with Netbee to be able to add a new protocol or a new field. You just need to base your code in a similar protocol already included in the file. This guide will also give an overview of the XML fields that matter for the switch. If you are not happy about it and want to know a lot about it, I do recommend checking [article that describes the NetPDL format](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.108.4361&rep=rep1&type=pdf). 

# 2. Overview of a NetPDL description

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