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
 - name: create vapp network connected to vdc network
   vcd_vapp_network:
    vapp: "web2"
    vdc: "test_vdc"
    network: sample
    network_cidr: 192.168.102.2/24
    primary_dns_ip: 192.168.102.1
    dns_suffix: dn
    ip_ranges:
      - 192.168.102.5-192.168.102.10
    is_guest_vlan_allowed: False
    state: "present"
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
<li>network_cidr - (Optional) name of the parent vdc network to connect.</li>
<li>network_cidr - (Optional) name of the parent vdc network to connect.</li>
<li>network_cidr - (Optional) name of the parent vdc network to connect.</li>
<li>network_cidr - (Optional) name of the parent vdc network to connect.</li>
<li>network_cidr - (Optional) name of the parent vdc network to connect.</li>
<li>ip_scope - (Optional) IP scope (gateway-address/bits) in case to create internal network.</li>
<li>state == "present" (Required) to create vapp network</li>
</ul>
<hr />
<ul>
<li>
<h5>Delete Vapp Network</h5>
</li>
<pre>
<code>
 - name: delete vapp network
   vcd_vapp_network:
    network: "web2Network"
    vapp: "web2"
    vdc: "test_vdc"
    network: sample
    state: "absent"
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
</ol>