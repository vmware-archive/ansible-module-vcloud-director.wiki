<h2>Independent Disk Example Usage</h2>
<ol>
<li>
<h3>Disk States</h3>
<ul>
<li>
<h5>Create Disk</h5>
</li>
</ul>
<pre>
<code>
 - name: create disk
   vcd_disk:
    disk_name: "test_disk"
    description: "Test Disk"
    size: "100"
    vdc: "Test_VDC"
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
<li>disk_name - (Required) name of the new disk</li>
<li>description - (Optional) description of the new disk</li>
<li>size - (Required) size of the disk in bytes</li>
<li>vdc - (Required) name of the virutal data center</li>
<li>bus_type - (Optional) bus type of the disk</li>
<li>bus_sub_type - (Optional) bus subtype of the disk</li>
<li>storage_profile - (Optional) name of an existing storage profile to be used by the new disk</li>
<li>iops - (Optional) iops requirement of the disk</li>
<li>state == "present" (Required) to create org</li>
</ul>
<hr />
<ul>
<li>
<h5>Update Disk</h5>
</li>
</ul>
<pre>
<code>
 - name: update disk
   vcd_disk:
    disk_name: "test_disk"
    new_disk_name: "test_disk_1"
    new_size: "200"
    vdc: "Test_VDC"
    state: "update"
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
<li>disk_name - (Required) name of the existing disk</li>
<li>vdc - (Required) name of the virtual data center</li>
<li>disk_id - (Optional) id of the existing disk</li>
<li>new_disk_name - (Optional) new name of the disk</li>
<li>new_size - (Optional) new size of the disk</li>
<li>new_description - (Optional) new description of the disk</li>
<li>new_storage_profile - (Optional) new storage profile that the disk will be moved to</li>
<li>new_iops - (Optional) new iops requirement of the disk</li>
<li>state == "update" (Required) to update org</li>
</ul>
<hr />
<ul>
<li>
<h5>Delete Disk</h5>
</li>
</ul>
<pre>
<code>
 - name: delete disk
   vcd_disk:
    disk_name: "test_disk"
    vdc: "Test_VDC"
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
<li>disk_name - (Required) name of the disk to delete</li>
<li>disk_id - (Optional) id of the disk to delete</li>
<li>vdc - (Required) name of the virtual datacenter</li>
<li>state == "absent" (Required) to create org</li>
</ul>
</li>
</ol>