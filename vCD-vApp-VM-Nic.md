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
     vm_name: test_vm
     vapp: test_vapp
     vdc: test_vdc
     nics:
     - nic_id: 1
       network: acme_vapp_network
       ip_allocation_mode: MANUAL
       ip_address: "192.168.102.4"
       is_connected: True
       adapter_type: E1000
     - nic_id: 2
       network: acme_vapp_network
       ip_allocation_mode: MANUAL
       ip_address: "192.168.102.4"
       is_connected: True
       adapter_type: E1000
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
<li>vm_name - (Required) name of the VM</li>
<li>vapp - (Required) name of the vApp</li>
<li>vdc - (Required) name of the vdc</li>
<li>nics - (Required) List of NICs</li>
<ul>
<li>nic_id - (Required) Nic id</li>
<li>network - (Required) name of the vApp network to connect</li>
<li>ip_allocation_mode - (Required) Set Ip Allocation Mode (DHCP/MANUAL/POOL) for newly added Nic</li>
<li>ip_address - (Required) Set Ip Address of newly added Nic</li>
<li>is_primary - (Required) True, if its a primary nic of the VM</li>
<li>is_connected - (Required) True, if the nic has to be connected</li>
<li>adapter_type - (Required) nic adapter type.One of NetworkAdapterType values</li>
</ul>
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
    vm_name: test_vm
    vapp: test_vapp
    vdc: test_vdc
    nics:
    - nic_id: 1
      is_connected: True
    - nic_id: 2
      is_connected: False
    state: update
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
<li>nics - (Required) List of NICs</li>
<ul>
<li>nic_id - (Optional) Nic id. Default is 0</li>
<li>network - (Required) name of the vApp network to connect</li>
<li>ip_allocation_mode - (Optional) Set Ip Allocation Mode (DHCP/MANUAL/POOL). Default is None</li>
<li>ip_address - (Optional) Set Ip Address of Nic. Default is None</li>
<li>is_primary - (Optional) True, if its a primary nic of the VM. Default is False</li>
<li>is_connected - (Optional) True, if the nic has to be connected. Default is False</li>
<li>adapter_type - (Optional) nic adapter type.One of NetworkAdapterType values. Default is None</li>
</ul>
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
     vm_name: test_vm
     vapp: test_vapp
     vdc: test_vdc
     nics:
     - nic_id: 1
     - nic_id: 2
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
<li>vm_name - (Required) name of the VM</li>
<li>vapp - (Required) name of the vApp</li>
<li>vdc - (Required) name of the vdc</li>
<li>nics - (Required) List of NICs</li>
<ul>
<li>nic_id - (Required) Nic id</li>
</ul>
<li>state == "absent" (Required) to delete nic</li>
</ul>
</li>
<br />
<h5><b>Note: VM should be in POWERED OFF state before deleting Nic(s).</b></h5>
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
    vm_name: test_vm
    vapp: test_vapp
    vdc: test_vdc
    operation: read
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