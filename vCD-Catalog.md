<h2>Catalog Example Usage</h2>
<ol>
<li>
<h3>Catalog States</h3>
<h5>Create Catalog</h5>
<pre>
<code>
 - name: create catalog
   vcd_catalog:
    catalog_name: "test_catalog"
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
<li>description - (Required) Description text for the catalog</li>
<li>state == "present" (Required) to create catalog</li>
</ul>
<hr />
<h5>Update Catalog</h5>
<pre>
<code>
 - name: update catalog name and description
   vcd_catalog:
    catalog_name: "test_catalog"
    new_catalog_name: "new_test_catalog"
    description: "test_description"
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
 <li>catalog_name - (Required) Old name of the catalog</li>
 <li>new_catalog_name - (Required) New name of the catalog</li>
 <li>description - (Required) New description text for the catalog</li>
 <li>state == "update" (Required) to update catalog</li>
 </ul>
<hr />
 <h5>Delete Catalog</h5>
 <pre>
 <code>
 - name: delete catalog
   vcd_catalog:
    catalog_name: "test_catalog"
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
 <li>state == "absent" (Required) to delete catalog</li>
 </ul>
 </ul>
</li>
<hr />
 <li>
 <h3>Catalog Operations</h3>
 <h5>Share/Unshare Catalog</h5>
 <pre>
 <code>
 - name: share/unshare catalog
   vcd_catalog:
    catalog_name: "test_catalog"
    shared: "true"
    operation: "shared"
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
 <li>shared - (Optional) true/false to share/unshare the catalog. The default value is true for the argument</li>
 <li>operation == "shared" (Required) to share/unshare catalog</li>
</ul>
<hr />
<h5>List Catalog Items</h5>
 <pre>
 <code>
 - name: list catalog items
   vcd_catalog:
    catalog_name: "test_catalog"
    operation: "list_items"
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
 <li>operation == "list_items" (Required) to list catalog items</li>
</ul>
</li>
</ol>