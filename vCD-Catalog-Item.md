<h2>Catalog Item Example Usage</h2>
<ol>
<li>
<h3>Catalog Item States</h3>
<h5>Upload Catalog Media/Ova</h5>
<pre>
<code>
 - name: upload media
   vcd_catalog_item:
    catalog_name: "test_catalog"
    item_name: "test_item_media"
    file_name: "test_item_media.iso"
    chunk_size: 1048576
    description: "test_description"
    state: "present"
</code>
</pre>
<pre>
<code>
 - name: upload ova
   vcd_catalog_item:
    catalog_name: "test_catalog"
    item_name: "test_item_ova"
    file_name: "test_item_ova.ova"
    chunk_size: 1048576
    description: "test_description"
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
<li>catalog_name - (Required) Name of the catalog</li>
<li>item_name - (Required) Name for the catalog media/ova</li>
<li>file_name - (Required) Path of the catalog media/ova file</li>
<li>chunk_size - (Optional) Size of chunks in which the file will be uploaded to the catalog</li>
<li>description - (Optional) catalog item description</li>
<li>state == "present" (Required) to upload catalog media/ova</li>
</ul>
<hr />
<h5>Delete Catalog Media/Ova</h5>
<pre>
<code>
 - name: delete media
   vcd_catalog_item:
    catalog_name: "test_catalog"
    item_name: "test_media_item"
    state: "absent"
</code>
</pre>
<pre>
<code>
 - name: delete ova
   vcd_catalog_item:
    catalog_name: "test_catalog"
    item_name: "test_ova_item"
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
<li>catalog_name - (Required) Name of the catalog</li>
<li>item_name - (Required) Name for the catalog media/ova</li>
<li>state == "absent" (Required) to delete catalog media/ova</li>
</ul>
</ul>
</li>
<hr />
<li>
<h3>Catalog Item Operations</h3>
<h5>Capture Vapp</h5>
<pre>
<code>
  - name: capture vapp
    vcd_catalog_item:
     catalog_name: "test_catalog"
     item_name: "test_item"
     vapp_name: "test_vapp"
     vdc_name: "test_vdc"
     description: "test_description"
     customize_on_instantiate: false
     overwrite: false
     operation: "capturevapp"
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
<li>catalog_name - (Required) Name of the catalog</li>
<li>item_name - (Required) Name of the catalog media/ova inside a catalog</li>
<li>vapp_name - (Required) Name of the vApp to capture</li>
<li>vdc_name - (Required) Name of the vdc</li>
<li>description - (Optional) Description of the catalog item</li>
<li>customize_on_instantiate - (Optional) true/false, Flag indicating if the vApp to be instantiated from this vApp template can be customized. The default value is false.</li>
<li>overwrite - (Optional) true/false, Flag indicating if the item in the catalog has to be overwritten if it already exists. If it doesn't exist, this flag is not used. The default value is false</li>
<li>operation == "capturevapp" (Required) to capture vApp as a template into a catalog</li>
</ul>
<hr />
<h5>List Catalog Item vms</h5>
<pre>
<code>
  - name: list catalog item vms
    vcd_catalog_item:
     catalog_name: "test_catalog"
     item_name: "test_item"
     description: "test_description"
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
<li>catalog_name - (Required) Name of the catalog</li>
<li>item_name - (Required) Name of the catalog media/ova</li>
<li>description - (Optional) Description of the catalog item</li>
<li>operation == "list_vms" (Required) to list catalog item vms</li>
</ul>
</li>
</ol>
