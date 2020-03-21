<h2>Role Example Usage</h2>
 <ol>
 <li>
 <h3>Role States</h3>
 <ul>
 <li>
 <h5>Create Role</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: create role
   vcd_roles:
    role_name: test_role
    role_description: test role description
    role_rights:
     - test_right_01
     - test_right_02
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
 <li>role_name - Name of the new role</li>
 <li>role_description - Description of new role</li>
 <li>role_rights - list of rights attached with role</li>
 <li>state - (Required) "present" to create role</li>
</ul>
<hr />
<ul>
<li>
 <h5>Update Role</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: update role
   vcd_roles:
    role_name: test_role
    role_description: test role description
    role_rights:
     - test_right_01
     - test_right_02
    state: update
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
 <li>role_name - Name of the role needs to be updated</li>
 <li>role_description - Updated description of role</li>
 <li>role_rights - Updated list of rights attached with role</li>
 <li>state - (Required) "update" to update role</li>
</ul>
<hr />
<ul>
<li>
 <h5>Delete Role</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: delete role
   vcd_roles:
    role_name: test_role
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
 <li>role_name - Name of role needs to be deleted</li>
 <li>state - (Required) "absent" to delete role</li>
</ul>
<hr />
<li>
<h3>Role Operations</h3>
<ul>
 <li>
 <h5>List Roles</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: list roles
   vcd_roles:
    operation: list_roles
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
 <li>operation - (Required) "list_roles" to list all available roles inside logged in organization</li>
</ul>
<hr />
<ul>
 <li>
 <h5>List Rights</h5>
 </li>
</ul>
 <pre>
 <code>
 - name: list rights
   vcd_roles:
    operation: list_rights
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
 <li>operation - (Required) "list_rights" to list all available rights of the logged in organization</li>
</ul>
</li>
</ol>