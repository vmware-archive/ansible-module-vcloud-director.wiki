<h2>Vapp Network Example Usage</h2>
<ol>
<li>
<h3>Vapp Network States</h3>
<ul>
<li>
<h5>Create Vapp Network</h5>
</li>
</ul>
<pre>
<code>
 - name: create vapp network
   vcd_vapp_network:
    vapp: web2
    vdc: test_vdc
    network: sample
    network_cidr: 192.168.102.2/24
    primary_dns_ip: 192.168.102.1
    dns_suffix: dn
    ip_ranges:
      - 192.168.102.5-192.168.102.10
    is_guest_vlan_allowed: False
    state: present
</code>
</pre>
<h5>Argument Reference</h5>
<ul>
<li>user - (Optional) - vCloud Director user name</li>
<li>password - (Optional) - vCloud Director password</li>
<li>org - (Optional) - vCloud Director org name to log into</li>
<li>host - (Optional) - vCloud Director host name</li>
<li>api_version - (Optional) - Pyvcloud API version</li>
<li>verify_ssl_certs - (Optional) - true to enforce to verify ssl certificate for each requests else false</li>
<li>vapp - (Required) name of the vapp</li>
<li>vdc - (Required) name of the vdc</li>
<li>network - (Required) name of the network</li>
<li>network_cidr - (Required) CIDR in the format of 192.168.1.1/24</li>
<li>description - (Optional) description of vApp network</li>
<li>primary_dns_ip - (Optional) IP address of primary DNS Server</li>
<li>secondary_dns_ip - (Optional) IP address of secondary DNS Server</li>
<li>dns_suffix - (Optional) DNS suffix</li>
<li>ip_ranges - (Optional) list of IP ranges used for static pool allocation in the network.
For example, [192.168.1.2-192.168.1.49, 192.168.1.100-192.168.1.149]</li>
<li>is_guest_vlan_allowed - (Optional) True if guest vlan allowed else False</li>
<li>state == present (Required) to create vapp network</li>
</ul>
<hr />
<ul>
<li>
<h5>Update Vapp Network</h5>
</li>
<pre>
<code>
 - name: update vapp network
   vcd_vapp_network:
    vapp: web2
    vdc: test_vdc
    network: sample
    new_network: sample_2
    state: update
</code>
</pre>
<h5>Argument Reference</h5>
<ul>
<li>user - (Optional) - vCloud Director user name</li>
<li>password - (Optional) - vCloud Director password</li>
<li>org - (Optional) - vCloud Director org name to log into</li>
<li>host - (Optional) - vCloud Director host name</li>
<li>api_version - (Optional) - Pyvcloud API version</li>
<li>verify_ssl_certs - (Optional) - true to enforce to verify ssl certificate for each requests else false</li>
<li>vapp - (Required) name of the vapp</li>
<li>vdc - (Required) name of the vdc</li>
<li>network - (Required) name of the network</li>
<li>new_network - (Required) new name of the network</li>
<li>description - (Optional) new description of the network</li>
<li>state == update (Required) to delete vapp network</li>
</ul>
</li>
<hr />
<ul>
<li>
<h5>Delete Vapp Network</h5>
</li>
<pre>
<code>
 - name: delete vapp network
   vcd_vapp_network:
    network: web2Network
    vapp: web2
    vdc: test_vdc
    network: sample
    state: absent
</code>
</pre>
<h5>Argument Reference</h5>
<ul>
<li>user - (Optional) - vCloud Director user name</li>
<li>password - (Optional) - vCloud Director password</li>
<li>org - (Optional) - vCloud Director org name to log into</li>
<li>host - (Optional) - vCloud Director host name</li>
<li>api_version - (Optional) - Pyvcloud API version</li>
<li>verify_ssl_certs - (Optional) - true to enforce to verify ssl certificate for each requests else false</li>
<li>network - (Required) name of the network</li>
<li>vapp - (Required) name of the vapp</li>
<li>vdc - (Required) name of the vdc</li>
<li>state == "absent" (Required) to delete vapp network</li>
</ul>
</li>
</li>
<li>
<h3>Vapp Network Operations</h3>
<ul>
<li>
<h5>Read Vapp Network</h5>
</li>
</ul>
<pre>
<code>
 - name: read vApp Networks
   vcd_vapp_network:
    vapp: web2
    vdc: test_vdc
    operation: read
</code>
</pre>
<h5>Argument Reference</h5>
<ul>
<li>user - (Optional) - vCloud Director user name</li>
<li>password - (Optional) - vCloud Director password</li>
<li>org - (Optional) - vCloud Director org name to log into</li>
<li>host - (Optional) - vCloud Director host name</li>
<li>api_version - (Optional) - Pyvcloud API version</li>
<li>verify_ssl_certs - (Optional) - true to enforce to verify ssl certificate for each requests else false</li>
<li>vapp - (Required) name of the vapp</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == read (Required) to read vapp network</li>
</ul>
</li>
</ol>