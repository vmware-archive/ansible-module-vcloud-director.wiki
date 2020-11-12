<h2>Vapp Example Usage</h2>
<ol>
<li>
<h3>Vapp States</h3>
<h5>Create Vapp</h5>
<pre>
<code>
 - name: create vapp
   vcd_vapp:
    vapp_name: "test_vapp"
    template_name: "test_template"
    catalog_name: "test_catalog"
    vdc: "test_vdc"
    description: "test_description"
    network: "test_network"
    fence_mode: "bridged"
    ip_allocation_mode: 'dhcp'
    deploy: true
    power_on: true
    accept_all_eulas: false
    memory: 1024000
    cpu: 1000
    disk_size: 10240000
    vmpassword: "test_password"
    cust_script: "test_script"
    vm_name: "test_vm"
    hostname: "test_host"
    ip_address: "1.1.1.1"
    storage_profile: "Standard"
    network_adapter_type: "VMXNET"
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
<li>vapp_name - (Required) name of the new vApp</li>
<li>vdc - (Required) name of the vdc</li>
<li>catalog_name - (Optional) name of the catalog</li>
<li>template_name - (Optional) name of the vApp template</li>
<li>description - (Optional) description of the new vApp. The default value is None.</li>
<li>network - (Optional) name of a vdc network. When provided, connects the vm to the network. The default value is None.</li>
<li>fence_mode - (Optional) fence mode. Possible values are pyvcloud.vcd.client.FenceMode.BRIDGED.value and pyvcloud.vcd.client.FenceMode.NAT_ROUTED.value. The default value is pyvcloud.vcd.client.FenceMode.BRIDGED.value.</li>
<li>ip_allocation_mode - (Optional) ip allocation mode. Acceptable values are 'pool', 'dhcp' and 'manual'. The default value is 'dhcp'.</li>
<li>deploy - (Optional) if true deploy the vApp after instantiation. The default value is true.</li>
<li>power_on - (Optional) if true, power on the vApp after instantiation. The default value is true.</li>
<li>accept_all_eulas - (Optional) true, confirms acceptance of all EULAs in a vApp template. The default value is false.</li>
<li>memory - (Optional) max memory that can allocated. The default value is None.</li>
<li>cpu - (Optional) max cpu that can be allocated. The default value is None.</li>
<li>disk_size - size of the disk(Optional). The default value is None.</li>
<li>vmpassword - (Optional) the administrator password of vm. The default value is None.</li>
<li>cust_script - (Optional) script to run on guest customization. The default value is None.</li>
<li>vm_name - (Optional) when provided, sets the name of the vm. The default value is None.</li>
<li>ip_address - (Optional) when provided, sets the ip_address of the vm. The default value is None.</li>
<li>hostname - (Optional) when provided, sets the hostname of the guest OS. The default value is None.</li>
<li>storage_profile - (Optional) name of the storage profile. The default value is None.</li>
<li>network_adapter_type - (Optional) One of the values in pyvcloud.vcd.client.NetworkAdapterType. The default value is None.</li>
<li>state == "present" (Required) to create vapp</li>
</ul>
<h5>Delete Vapp</h5>
<pre>
<code>
  - name: delete vapp
    vcd_vapp:
     vapp_name: "test_vapp"
     vdc: "test_vdc"
     force: true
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
<li>vapp_name - (Required) name of the vApp to be deleted</li>
<li>vdc - (Required) name of the vdc</li>
<li>force - (Optional) default false. If true, will instruct vcd to force delete the vapp</li>
<li>state == "absent" (Required) to delete vapp</li>
</ul>
</li>
<li>
<h3>Vapp Operations</h3>
<h5>Power on vapp</h5>
<pre>
<code>
 - name: power on vapp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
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
<li>vapp_name - (Required) name of the vApp to be powered on</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == "poweron" (Required) to power on vapp</li>
</ul>
<h5>Power off vapp</h5>
<pre>
<code>
 - name: power off vapp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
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
<li>vapp_name - (Required) name of the vApp to be powered off</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == "poweroff" (Required) to power off vapp</li>
</ul>
<h5>Get list of vms</h5>
<pre>
<code>
 - name: get list of vms
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
    operation: "list_vms"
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
<li>vapp_name - (Required) name of the vApp to get a list of vms from</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == "list_vms" (Required) get list of vms</li>
</ul>
<h5>Get list of vapp networks</h5>
<pre>
<code>
 - name: get list of networks
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
    operation: "list_networks"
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == "list_networks" (Required) get list of networks</li>
</ul>
<h5>Share vapp Across Org</h5>
<pre>
<code>
 - name: share vApp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
    shared_access: ReadOnly
    operation: share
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>shared_access - (Optional) share access for vApp. Possible values could be 'ReadOnly', 'Change', 'FullControl'</li> 
<li>operation == "share" (Required) to share vApp across org</li>
</ul>
<h5>Unshare vapp</h5>
<pre>
<code>
 - name: unshare vApp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
    operation: unshare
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == "unshare" (Required) to unshare vApp</li>
</ul>
<h5>Set Metadata</h5>
<pre>
<code>
 - name: set metadata for vApp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>metadata - (Required) a dict containing key-value pairs to be added/updated.
If an entry with the same key exists, it will be updated with the new
value. All entries must have the same value type and will be written to
the same domain with identical visibility.</li>
<li>domain - (Optional) domain where the new entries would be put. It should be type of client.MetadataDomain. Possible values could be, 'GENERAL'/'SYSTEM'</li>
<li>visibility - (Optional) visibility of the metadata entries. It should be type of client.MetadataVisibility. Possible values could be,
'PRIVATE'/'READONLY'/'READWRITE'</li>
<li>metadata_value_type - (Optional) type of metadata values. It should be type of client.MetadataValueType. Possible values could be,
'String'/'Number'/'Boolean'/'DateTime'</li>
<li>operation == "set_meta" (Required) to set metadata for a vApp</li>
</ul>
<h5>Get Metadata</h5>
<pre>
<code>
 - name: get metadata for vApp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>operation == "get_meta" (Required) to get metadata for a vApp</li>
</ul>
<h5>Remove Metadata</h5>
<pre>
<code>
 - name: remove metadata for vApp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>metadata - (Required) a dict containing key-value pairs to be deleted.</li>
<li>domain - (Optional) domain where the new entries would be put. It should be type of client.MetadataDomain. Possible values could be, 'GENERAL'/'SYSTEM'</li>
<li>operation == "remove_meta" (Required) to remove metadata for a vApp</li>
</ul>
<h5>Add Org Network</h5>
<pre>
<code>
 - name: add org network to vApp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
    network: test_network
    operation: add_org_network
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>network - (Required) the org network name to connect</li>
<li>operation == "add_org_network" (Required) to connect a org network to vApp</li>
</ul>
<h5>Delete Org Network</h5>
<pre>
<code>
 - name: delete org network to vApp
   vcd_vapp:
    vapp_name: "test_vapp"
    vdc: "test_vdc"
    network: test_network
    operation: delete_org_network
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
<li>vapp_name - (Required) name of the vApp to get a list of networks from</li>
<li>vdc - (Required) name of the vdc</li>
<li>network - (Required) the org network name to disconnect</li>
<li>operation == "delete_org_network" (Required) to disconnect a org network from vApp</li>
</ul>
</li>
</ol>