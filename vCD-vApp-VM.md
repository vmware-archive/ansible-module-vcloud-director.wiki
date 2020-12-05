<h2>Vapp VM Example Usage</h2>
<ol>
<li>
<h3>Vapp VM States</h3>
<h5>Create Vapp VM</h5>
<ul>
<li>
<h5>Create Vapp VM from Catalog</h5>
</li>
<pre>
<code>
 - name: create vapp vm from catalog
   vcd_vapp_vm:
    target_vm_name: "test_vapp_vm"
    target_vapp: "web2"
    source_vdc: "test_vdc"
    target_vdc: "test_vdc"
    source_catalog_name: "test_catalog"
    source_template_name: "centos7"
    source_vm_name: "CentOS7"
    hostname: "vcdcell"
    vmpassword: "rootpass"
    vmpassword_auto: "false"
    vmpassword_reset: "false"
    ip_allocation_mode: "DHCP"
    power_on: "false"
    all_eulas_accepted: "true"
    storage_profile: "Standard"
    network: "web2Network"
    cust_script: "test_script"
    deploy: false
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
<li>target_vm_name - (Optional) target vm name</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>source_vdc - (Required) name of the source vdc</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>source_catalog_name - (Required) name of the sorce catalog</li>
<li>source_template_name - (Required) name of the source template</li>
<li>source_vm_name - (Required) source vm name</li>
<li>hostname - (Optional) target guest hostname</li>
<li>vmpassword - (Optional) the administrator password of the vm</li>
<li>vmpassword_auto - (Optional) if true, auto generate administrator password</li>
<li>vmpassword_reset - (Optional) true, if the administrator password for this vm must be reset after first use</li>
<li>ip_allocation_mode - (Optional) Name of the ip ip allocation mode. The default value is 'DHCP'.</li>
<li>power_on - (Optional) true if the vApp should be powered-on at instantiation. The default value is true.</li>
<li>all_eulas_accepted - (Optional) true confirms acceptance of all EULAs in the vApp.  The default value is None.</li>
<li>storage_profile - (Optional) name of the storage profile. The default value is None.</li>
<li>network - (Optional) name of the vApp network to connect. If omitted, the vm won't be connected to any network</li>
<li>cust_script - (Optional) script to run on guest customization</li>
<li>deploy - (Optional) true, if the vApp should be deployed at instantiation.  The default value is true.</li>
<li>state == "present" (Required) to create vapp vm</li>
</ul>
<ul>
<li>
<h5>Create Vapp VM from Vapp</h5>
</li>
<pre>
<code>
 - name: create vapp vm from vapp
   vcd_vapp_vm:
    target_vm_name: "test_vapp_vm"
    target_vapp: "web2"
    source_vdc: "test_vdc"
    target_vdc: "test_vdc"
    source_vapp: "web"
    source_vm_name: "CentOS7"
    hostname: "vcdcell"
    vmpassword: "rootpass"
    vmpassword_auto: "false"
    vmpassword_reset: "false"
    ip_allocation_mode: "DHCP"
    power_on: "false"
    all_eulas_accepted: "true"
    storage_profile: "Standard"
    network: "web2Network"
    cust_script: "test_script"
    deploy: false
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
<li>target_vm_name - (Optional) target vm name</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>source_vdc - (Required) name of the source vdc</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>source_vapp - (Required) name of the sorce vapp</li>
<li>source_vm_name - (Required) source vm name</li>
<li>hostname - (Optional) target guest hostname</li>
<li>vmpassword - (Optional) the administrator password of the vm</li>
<li>vmpassword_auto - (Optional) if true, auto generate administrator password</li>
<li>vmpassword_reset - (Optional) true, if the administrator password for this vm must be reset after first use</li>
<li>ip_allocation_mode - (Optional) Name of the ip ip allocation mode. The default value is 'DHCP'.</li>
<li>power_on - (Optional) true if the vApp should be powered-on at instantiation. The default value is true.</li>
<li>all_eulas_accepted - (Optional) true confirms acceptance of all EULAs in the vApp. The default value is None.</li>
<li>storage_profile - (Optional) name of the storage profile. The default value is None.</li>
<li>network - (Optional) name of the vApp network to connect. If omitted, the vm won't be connected to any network</li>
<li>cust_script - (Optional) script to run on guest customization</li>
<li>deploy - (Optional) true, if the vApp should be deployed at instantiation. The default value is true.</li>
<li>state == "present" (Required) to create vapp vm</li>
</ul>
</ul>
<hr />
<h5>Update Vapp VM</h5>
<ul>
<li>
<h5>Update cpu</h5>
</li>
<pre>
<code>
 - name: modify cpu vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vm"
    target_vapp: "web2"
    target_vdc: "Terraform_VDC"
    virtual_cpus: 2
    cores_per_socket: 2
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>virtual_cpus - (Required) number of virtual CPUs to configure on the vm</li>
<li>cores_per_socket - (Optional) number of cores per socket</li>
<li>state == "update" (Required) to update vapp vm cpu & cpu cores</li>
</ul>
<ul>
<li>
<h5>Update memory</h5>
</li>
<pre>
<code>
 - name: modify memory vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vm"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    memory: 4096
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>memory - (Required) number of MB of memory to configure on the vm</li>
<li>state == "update" (Required) to update vapp vm memory</li>
</ul>
</ul>
<hr />
<h5>Delete Vapp VM</h5>
<pre>
<code>
 - name: delete vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vm"
    target_vapp: "web2"
    target_vdc: "test_vdc"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>state == "absent" (Required) to delete vapp vm</li>
</ul>
</li>
</li>
</ul>
</li>
<hr />
<li>
<h3>Vapp VM Operations</h3>
<h5>Power on vapp vm</h5>
<pre>
<code>
 - name: power on vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vapp"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    operation: "poweron"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>operation == "poweron" (Required) to power on vapp vm</li>
</ul>
<hr />
<h5>Power off vapp vm</h5>
<pre>
<code>
 - name: power off vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vapp"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    operation: "poweroff"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>operation == "poweroff" (Required) to power off vapp vm</li>
</ul>
<hr />
<h5>Reload vapp vm</h5>
<pre>
<code>
 - name: reload vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vapp_vm"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    operation: "reloadvm"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>operation == "reloadvm" (Required) to reload vapp vm</li>
</ul>
<hr />
<h5>Undeploy Vapp VM</h5>
<pre>
<code>
 - name: undeploy vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vm"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    operation: "undeploy"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>operation == "undeploy" (Required) to undeploy vapp vm</li>
</ul>
<hr />
<h5>Deploy Vapp VM</h5>
<pre>
<code>
 - name: deploy vapp vm
   vcd_vapp_vm:
    target_vm_name: "test_vm"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    operation: "deploy"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>force_customization - (Optional) True/False if need to use force customization while deploying the vm. The default value
is False</li>
<li>operation == "deploy" (Required) to deploy vapp vm</li>
</ul>
<hr />
<h5>List Vapp VM Disks</h5>
<pre>
<code>
 - name: list vapp vm disks
   vcd_vapp_vm:
    target_vm_name: "test_vm"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    operation: "list_disks"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>operation == "list_disks" (Required) to list vapp vm disks</li>
</ul>
<hr />
<h5>List Vapp VM NICs</h5>
<pre>
<code>
 - name: list vapp vm nics
   vcd_vapp_vm:
    target_vm_name: "test_vm"
    target_vapp: "web2"
    target_vdc: "test_vdc"
    operation: "list_nics"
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>operation == "list_nics" (Required) to list vapp vm nics</li>
</ul>
<h5>Set Metadata</h5>
<pre>
<code>
 - name: set metadata for vm
   vcd_vapp:
    target_vm_name: centos
    target_vapp: acme_vapp
    target_vdc: ACME_PAYG
    metadata:
      sample7: sample-value4
      sample8: sample-value4
      sample9: sample-value4
    operation: set_meta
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>metadata - (Required) a dict containing key-value pairs to be added/updated. If an entry with the same key exists, it will be updated with the new value. All entries must have the same value type and will be written to the same domain with identical visibility.</li>
<li>domain - (Optional) domain where the new entries would be put. It should be the type of client.MetadataDomain. Possible values could be, 'GENERAL'/'SYSTEM'</li>
<li>visibility - (Optional) visibility of the metadata entries. It should be the type of client.MetadataVisibility. Possible values could be,
'PRIVATE'/'READONLY'/'READWRITE'</li>
<li>metadata_value_type - (Optional) type of metadata values. It should be type of client.MetadataValueType. Possible values could be,
'String'/'Number'/'Boolean'/'DateTime'</li>
<li>operation == "set_meta" (Required) to set metadata for a VM</li>
</ul>
<h5>Get Metadata</h5>
<pre>
<code>
 - name: get metadata for vm
   vcd_vapp:
    target_vm_name: centos
    target_vdc: ACME_PAYG
    target_vapp: acme_vapp
    operation: get_meta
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>operation == "get_meta" (Required) to get metadata for a VM</li>
</ul>
<h5>Remove Metadata</h5>
<pre>
<code>
 - name: remove metadata for vm
   vcd_vapp:
    target_vm_name: centos
    target_vapp: acme_vapp
    target_vdc: ACME_PAYG
    metadata:
      sample7: sample-value4
      sample8: sample-value4
      sample9: sample-value4
    operation: remove_meta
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
<li>target_vm_name - (Required) name of the target vm</li>
<li>target_vapp - (Required) name of the target vapp</li>
<li>target_vdc - (Required) name of the target vdc</li>
<li>metadata - (Required) a dict containing key-value pairs to be deleted.</li>
<li>domain - (Optional) domain where the new entries would be put. It should be type of client.MetadataDomain. Possible values could be, 'GENERAL'/'SYSTEM'</li>
<li>operation == "remove_meta" (Required) to remove metadata for a VM</li>
</ul>
</li>
</ol>