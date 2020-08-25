<h2>vApp VM Snapshot Example Usage</h2>
 <ol>
 <li>
 <h3>vApp VM Snapshot States</h3>
 <ul>
 <li>
 <h5>Create vApp VM Snapshot</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: create vApp VM Snapshot
   vcd_vapp_vm_snapshot:
    vdc_name: test_vdc
    vapp_name: test_vapp
    vms:
      - name: sample
        mem_snapshot: true
        snapshot_name: snap_sample
        vm_quiesce: true
      - name: sample2
        mem_snapshot: true
        snapshot_name: snap_sample2
        vm_quiesce: true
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
 <li>vdc_name - (Required) - vCloud Director ORG VDC Name</li>
 <li>vapp_name - (Required) - vApp Name which VM is part of</li>
 <li>vms - (Required) - List of Virtual Machine names to create snapshot for. Below are the snapshot attributes passed with vms,
 <ul> 
 <li>snapshot_name - (Optional) - Name of Virtual Machine's snapshot</li>
 <li>mem_snapshot - (Optional) - boolean flag true if snapshot should include Virtual Machine's memory else false</li>
 <li>vm_quiesce - (Optional) - boolean flag true if the file system of the Virtual Machine should be quiesced before the snapshot is created. Requires VMware tools to be installed on the vm else false</li>
 </ul>
 </li>
 <li>state - (Required) "present" to vCD vApp VM snapshot</li>
</ul>
<hr />
<ul>
<li>
 <h5>Delete vApp VM Snapshot</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: delete vApp VM Snapshot
   vcd_vapp_vm_snapshot:
    vms:
      - name: sample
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
<li>vms - (Required) - List of Virtual Machine's name</li>
<li>state - (Required) "absent" to delete vApp VM snapshot</li>
</ul>
<hr />
<li>
<h3>vApp VM Snapshot Operations</h3>
<ul>
 <li>
 <h5>Revert vApp VM snapshot</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: revert vApp VM snapshot
   vcd_vapp_vm_snapshot:
    vms:
      - name: sample
    operation: revert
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
 <li>vms - (Required) - List of Virtual Machine's name to revert to the current snapshot</li>
<li>operation - (Required) "revert" to revert vApp VM snapshot</li>
</ul>
<ul>
 <li>
 <h5>List vApp VM snapshot</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: list vApp VM snapshot
   vcd_vapp_vm_snapshot:
    vms:
      - name: sample
    operation: list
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
 <li>vms - (Required) - List of Virtual Machine's name to list snapshots</li>
<li>operation - (Required) "list" to list vApp VM snapshots</li>
</ul>
</li>
</ol>