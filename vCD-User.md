<h2>User Example Usage</h2>
 <ol>
 <li>
 <h3>User States</h3>
 <ul>
 <li>
 <h5>Create User</h5>
 </li>
 </ul>
<pre>
 <code>
 - name: create user
   vcd_user:
    username: "test_user"
    userpassword: test_password
    role_name: "Organization Administrator"
    org_name: test_org_name
    full_username: "test_admin_user"
    description: "admin test user"
    email: "testuser@test.com"
    telephone: "12345678"
    im: "i_m_val"
    is_enabled: "false"
    stored_vm_quota: 5
    deployed_vm_quota: 5
    is_alert_enabled: "true"
    is_external: "false"
    is_default_cached: "false"
    is_group_role: "false"
    alert_email_prefix: "test"
    alert_email: "test@test.com"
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
 <li>username - (Required) The username of the user</li>
 <li>userpassword - (Required) The password of the user (must be at least 6
 characters long)</li>
 <li>role_name - (Required) User role name</li>
 <li>org_name - (Required) Org name for which user is being created</li>
 <li>full_username - (Optional) The full name of the user</li>
 <li>description - (Optional) The description for the User</li>
 <li>email - (Optional) The email of the user</li>
 <li>telephone - (Optional) The telephone of the user</li>
 <li>im - (Optional) The im address of the user</li>
 <li>is_enabled - (Optional) true/false Enable user. The default value is false.</li>
 <li>stored_vm_quota - (Optional) The quota of vApps that this user can store. The default value is 0.</li>
 <li>deployed_vm_quota - (Optional) The quota of vApps that this user can deploy concurrently. The default value is 0.</li>
 <li>is_alert_enabled - (Optional) true/false The alert email address. The default value is false.</li>
 <li>is_external - (Optional) true/false Indicates if user is imported from an external source. The default value is false.</li>
 <li>is_default_cached - (Optional) true/false Indicates if user should be cached. The default value is false.</li>
 <li>is_group_role - (Optional) true/false Indicates if the user has a group role. The default value is false.</li>
 <li>alert_email_prefix - (Optional) The string to prepend to the alert message subject line</li>
 <li>alert_email - (Optional) The alert email address</li>
 <li>state == "present" (Required) to create user</li>
</ul>
<hr />
<ul>
<li>
<h5>Update User</h5>
</li>
</ul>
<pre>
 <code>
 - name: update user
   vcd_user:
    username: "test_user"
    is_enabled: "true"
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
 <li>username - (Required) username of the user</li>
 <li>is_enabled - (Required) true/false enable/disable the user</li>
 <li>state == "update" (Required) to update user</li>
</ul>
<hr />
<ul>
<li>
<h5>Delete User</h5>
</li>
</ul>
<pre>
 <code>
 - name: delete user
   vcd_user:
    username: "test_user"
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
 <li>username - (Required) username of the user</li>
 <li>state == "absent" (Required) to delete user</li>
</ul>
</li>
</ol>