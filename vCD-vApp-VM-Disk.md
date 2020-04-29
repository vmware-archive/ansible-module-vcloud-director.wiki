<h2>Vapp VM Disk Example Usage</h2>
<ol>
<li>
<h3>Vapp VM Disk States</h3>
<ul>
<li>
<h5>Create Vapp VM Disk</h5>
</li>
<pre>
<code>
  - name: create vm disk
    vcd_vapp_vm_disk:
     vm_name: "test_vm"
     vapp: "test_vapp"
     vdc: "test_vdc"
     disks:
      - size: 1
        controller: lsilogic
      - size: 1
        controller: VirtualSCSI
     state: "present"
</code>
</pre>
<h4>
Note: Name of the new disk and instance id are not in user control. They are going to be managed by Pyvcloud internally. But our module manages to return metadata such as new disk name/size/instance id which can be further
used.
</h4>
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
<li>
disks - (Optional) list of disk. It has information about disk size and disk controller
<ul>
<li>name - (Optional) name of the disk</li>
<li>size - (Required) an integer disk size which internally converted in size of MB</li>
<li>controller - (Optional) disk controller which needs to be attached with newly added disk. Possible values are
VirtualSCSI, lsilogic, lsilogicsas, buslogic</li> 
</ul>
</li>
<li>state == "present" (Required) to create disk</li>
</ul>
</ul>
<hr />
<ul>
<li>
<h5>Update vapp vm disk</h5>
</li>
<pre>
<code>
 - name: update disk
   vcd_vapp_vm_disk:
    vm_name: "test_vm"
    vapp: "test_vapp"
    vdc: "test_vdc"
    disks:
      - name: Hard disk 1
        size: 3
    state: "update"
</code>
</pre>
<h4>
Note: There are few things to take care before trying to update existing hard disks such as,<br />
a) Fast-provisioned hard drives can not be resized. <br />
b) Hard drives part of the VM snapshot may not be able to resize.
</h4>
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
<li>
disks - (Optional) list of disk. It has information about disk size and disk controller
<ul>
<li>name - (Optional) name of the disk</li>
<li>size - (Required) an integer disk size which internally converted in size of MB</li>
<li>controller - (Optional) disk controller which needs to be attached with newly added disk. Possible values are
VirtualSCSI, lsilogic, lsilogicsas, buslogic</li>
</ul>
</li>
<li>state == "update" (Required) to update disk</li>
</ul>
</ul>
<hr />
<ul>
<li>
<h5>Delete Vapp VM Disk</h5>
</li>
<pre>
<code>
  - name: delete vm disk
    vcd_vapp_vm_disk:
     vm_name: "test_vm"
     vapp: "test_vapp"
     vdc: "test_vdc"
     disks:
       - name: 'Hard disk 3'
       - name: 'Hard disk 4'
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
<li>
disks - (Optional) list of disk. It has information about disk size and disk controller
<ul>
<li>name - (Optional) name of the disk</li>
<li>size - (Required) an integer disk size which internally converted in size of MB</li>
<li>controller - (Optional) disk controller which needs to be attached with newly added disk. Possible values are
VirtualSCSI, lsilogic, lsilogicsas, buslogic</li> 
</ul>
</li>
<li>state == "absent" (Required) to delete disk</li>
</ul>
</ul>
</li>
<hr />
<li>
<h3>Vapp VM Disk Operations</h3>
<ul>
<li>
<h5>Read vapp vm disk</h5>
</li>
</ul>
<pre>
<code>
 - name: read disks
   vcd_vapp_vm_disk:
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
<li>operation == "read" (Required) to read disks</li>
</ul>
</li>
</ol>