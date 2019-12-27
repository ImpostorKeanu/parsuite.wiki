# Brief Description of the Abstraction Layers

Parsuite has several "abstraction" modules that translate
input files that make dealing with output more natural by
generating Python objects from XML elements. These can be
imported directly into parsuite modules. Though the
documentation is currently lacking, the code itself is 
self-explanatory and the `xml_dumper` module should provide
an example on usage.

Four abstraction modules are currently available:

- `parsuite.abstractions.xml.burp` - Translates Burp items (XML) to
Python objects
- `parsuite.abstractions.xml.masscan` - Translates Masscan XML f
iles to python objects
- `parsuite.abstractions.xml.nessus` - Translates Nessus XML
files to Python objects
- `parsuite.abstractions.xml.nmap` - Translates NMap XML files to
Python objects

Since the [NMap XML structure](https://nmap.org/book/app-nmap-dtd.html)
is so well defined, Nessus and Masscan outputs use objects defined in
`parsuite.abstractions.xml.nmap` as a base, resulting in a near-homogeneous
representation.

We can see in the following sample code taken from
`parsuite.abstractions.xml.generic.network_host` that `Service` objects closely
resemble the `service` element defined by `nmap.dtd`.

```python3
class Service:
    '''A basic representation of an Nmap service.

    nmap.dtd specification:

    <!ELEMENT service   (cpe*) >
    <!ATTLIST service
                        name            CDATA           #REQUIRED
                        conf            %service_confs; #REQUIRED
                        method          (table|probed)  #REQUIRED
                        version         CDATA           #IMPLIED
                        product         CDATA           #IMPLIED
                        extrainfo       CDATA           #IMPLIED
                        tunnel          (ssl)           #IMPLIED
                        proto           (rpc)           #IMPLIED
                        rpcnum          %attr_numeric;  #IMPLIED
                        lowver          %attr_numeric;  #IMPLIED
                        highver         %attr_numeric;  #IMPLIED
                        hostname        CDATA           #IMPLIED
                        ostype          CDATA           #IMPLIED
                        devicetype      CDATA           #IMPLIED
                        servicefp       CDATA           #IMPLIED
    >
    '''

    ATTRIBUTES = ['name','conf','method','version','product',
        'tunnel','proto','rpcnum','hostname','ostype','devicetype']

    def __init__(self,name,conf=None,method=None,version=None,
        product=None,tunnel=None,proto=None,rpcnum=None,hostname=None,
        ostype=None,devicetype=None):

        self.name = name
        self.conf = conf
        self.method = method
        self.version = version
        self.product = product
        self.tunnel = tunnel
        self.proto = proto
        self.rpcnum = rpcnum
        self.hostname = hostname
        self.ostype = ostype
        self.devicetype = devicetype
```