<h2>Vapp VM NIC Example Usage</h2>
<ol>
<li>
<h3>Vapp VM NIC States</h3>
<ul>
<li>
<h5>Create Vapp VM NIC</h5>
</li>
</ul>
<pre>
<code>
  - name: create vm nic
    vcd_vapp_vm_nic:
     vm_name: "test_vm"
     vapp: "test_vapp"
     vdc: "test_vdc"
     network: "web2Network"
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
<li>vm_name - (Required) name of the VM</li>
<li>vapp - (Required) name of the vApp</li>
<li>vdc - (Required) name of the vdc</li>
<li>network - (Required) name of the vApp network to connect</li>
<li>ip_allocation_mode - (Optional) Set Ip Allocation Mode (DHCP/MANUAL/POOL) for newly added Nic</li>
<li>ip_address - (Optional) Set Ip Address of newly added Nic</li>
<li>state == "present" (Required) to create nic</li>
</ul>
<hr />
<ul>
<li>
<h5>Update vapp vm nic</h5>
</li>
</ul>
<pre>
<code>
 - name: update nic
   vcd_vapp_vm_nic:
    vm_name: "test_vm"
    vapp: "test_vapp"
    vdc: "test_vdc"
    nic_id: 1
    network: "web2Network"
    ip_allocation_mode: "MANUAL"
    ip_address: "172.16.1.122"
    state: "update"
</code>
</pre>
<ul>
<li>user - (Optional) - vCloud Director user name</li>
<li>password - (Optional) - vCloud Director password</li>
<li>org - (Optional) - vCloud Director org name to log into</li>
<li>host - (Optional) - vCloud Director host name</li>
<li>api_version - (Optional) - Pyvcloud API version</li>
<li>verify_ssl_certs - (Optional) - true to enforce to verify ssl certificate for each requests else false</li>
<li>vm_name - (Required) name of the VM</li>
<li>vapp - (Required) name of the vApp</li>
<li>vdc - (Required) name of the vdc</li>
<li>nic_id - (Required) connection index of the nic</li>
<li>network - (Optional) name of the vApp network to connect</li>
<li>ip_allocation_mode - (Optional) Set Ip Allocation Mode (DHCP/MANUAL/POOL) for newly added Nic</li>
<li>ip_address - (Optional) Set Ip Address of newly added Nic</li>
<li>state == "update" (Required) to update nic</li>
</ul>
<hr />
<ul>
<li>
<h5>Delete Vapp VM NIC</h5>
</li>
</ul>
<pre>
<code>
  - name: delete nic
    vcd_vapp_vm_nic:
     vm_name: "test_vm"
     vapp: "test_vapp"
     vdc: "test_vdc"
     nic_id:
       - 1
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
<li>vm_name - (Required) name of the VM</li>
<li>vapp - (Required) name of the vApp</li>
<li>vdc - (Required) name of the vdc</li>
<li>nic_id - (Required) list of nic ids to be deleted</li>
<li>state == "absent" (Required) to delete nic</li>
</ul>
</li>
<hr />
<li>
<h3>Vapp VM NIC Operations</h3>
<ul>
<li>
<h5>Read vapp vm nics</h5>
</li>
</ul>
<pre>
<code>
 - name: read nics
   vcd_vapp_vm_nic:
    vm_name: "test_vm"
    vapp: "test_vapp"
    vdc: "test_vdc"
    operation: "read"
</code>
</pre>
<ul>
<li>user - (Optional) - vCloud Director user name</li>
<li>password - (Optional) - vCloud Director password</li>
<li>org - (Optional) - vCloud Director org name to log into</li>
<li>host - (Optional) - vCloud Director host name</li>
<li>api_version - (Optional) - Pyvcloud API version</li>
<li>verify_ssl_certs - (Optional) - true to enforce to verify ssl certificate for each requests else false</li>
<li>vm_name - (Required) name of the VM</li>
<li>vapp - (Required) name of the vApp</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == "read" (Required) to read available Nics</li>
</ul>
</li>
</ol>