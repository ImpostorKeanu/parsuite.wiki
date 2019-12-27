# Parsers

Parsers are simple functions that are reused in parser modules,
providing a quick way of translating inputs into Python objects
defined in `parsuite.abstractions`.

If you have a Nessus XML file you'd like translated to 
`parsuite.abstractions.xml.generic.network_host` objects stored
in a `dict` organized bi IP/MAC address, you could use
`parsuite.parsers.nessus.parse_nessus`.

```python3
from parsuite.abstractions.xml.nessus import *
from xml.etree.ElementTree import ElementTree
from re import match,search

def parse_nessus(tree,no_services):

    if tree.__class__ != ElementTree:
        raise TypeError(
            'tree should be an xml.etree.ElementTree object'                                                                                                                                  
        )                                                                                                                                                                                     

    report = {}

    status = 'up'
    status_reason = 'nessus-up'                                                                                                                                                               

    # Get a list of hosts with at least one open port                                                                                                                                         
    # appears as though the "Service detction" plugin family                                                                                                                                  
    # can be used to find this.
    if no_services:
        alive_hosts = tree.findall(
                './/ReportItem[@pluginFamily="Service detection"]/..'                                                                                                                         
        )       
    else:       
        alive_hosts = []

    for rhost in tree.findall('.//ReportItem/..'):

        # Assure that the current host has at least one open port                                                                                                                             
        if alive_hosts and rhost not in alive_hosts: continue

        name = rhost.get('name')
        if name == None: name = None                                                                                                                                                          
                                                                                                                                                                                              
        host_ip = rhost.find('.//tag[@name="host-ip"]')
        if host_ip != None: host_ip = host_ip.text                                                                                                                                            
        else: host_ip = name

        # bush league
        if not name and not host_ip: continue

        if match(r'([0-9]{1,3}\.){3}',host_ip):                                                                                                                                               
            ipv4_address = host_ip
            ipv6_address = None                                                                                                                                                               
        else:   
            ipv4_address = None
            ipv6_address = host_ip                                                                                                                                                            
                
        mac = rhost.find('.//tag[@name="mac-address"]')                                                                                                                                       
        if mac != None: mac = mac.text                                                                                                                                                        
                
        hostnames = []                                                                                                                                                                        
        for k in ['host-fqdn','host-rdns']:

            val = rhost.find(f'.//tag[@name="{k}"]')
            if val != None and val.text not in hostnames:                                                                                                                                     
                hostnames.append(val.text)                                                                                                                                                    

        host = Host(ipv4_address=ipv4_address,
            ipv6_address=ipv6_address,                                                                                                                                                        
            status=status,                                                                                                                                                                    
            status_reason=status_reason,
            mac_address=mac,                                                                                                                                                                  
            hostnames=hostnames)                                                                                                                                                              

        for ri in rhost.findall('.//ReportItem'):                                                                                                                                             
            service = ri.get('svc_name')
            protocol = ri.get('protocol')
            plugin_name = ri.get('pluginName')                                                                                                                                                
            plugin_family = ri.get('pluginFamily')                                                                                                                                            
            port = int(ri.get('port'))                                                                                                                                                        
            state = 'open'
            reason = 'nessus-open'

            if port == 0: continue                                                                                                                                                            
                                                                                                                                                                                              
            service = NH.Service(name=service)                                                                                                                                                

            host.append_port(                                                                                                                                                                 
                Port(
                    number=port,protocol=protocol,                                                                                                                                            
                    state=state,reason=reason,service=service
                ) 
            )                                                                                                                                                                                 

        if host.ipv4_address:                                                                                                                                                                 
            report[host.ipv4_address] = host                                                                                                                                                  
        elif host.ipv6_address:                                                                                                                                                               
            report[host.ipv6_address] = host
        elif host.mac_address:
            report[host.mac_address] = host                                                                                                                                                   

    return report
```

