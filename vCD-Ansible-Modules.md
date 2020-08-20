These Ansible Modules help to manage Day 0 operations on VMware vCloud Director. Following are the available modules based on Ansible which helps to automate the workflow onto VMware vCloud Director Platform,

1. [vcd_catalog](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Catalog-Module)
2. [vcd_catalog_item](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Catalog-Items-Module)
3. [vcd_disk](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Independent-Disks)
4. [vcd_external_network](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-External-Network)
5. [vcd_org](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Org)
6. [vcd_org_vdc](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Org-VDC)
7. [vcd_roles](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Roles)
8. [vcd_user](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-User)
9. [vcd_vapp](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-vApp-Module)
10. [vcd_vapp_network](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-vApp-Network)
11. [vcd_vapp_vm](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-vApp-VM-Module)
12. [vcd_vapp_vm_disk](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-vApp-VM-Disk)
13. [vcd_vapp_vm_nic](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-vApp-VM-Nic)
14. [vcd_vapp_vm_snapshot](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-VM-Snapshot)
15. [vcd_vdc_gateway](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Edge-Gateway)
16. [vcd_gateway_services](https://github.com/vmware/ansible-module-vcloud-director/wiki/vCD-Edge-Gateway-Services)
17. vcd_vdc_network

<br /><br /><br />
<h2>Environment Settings</h2>
<hr />
<ol>
<li>
<h3>Login</h3>
</li>
<pre>
<code>
 - name: vCloudDirectorAnsible
   hosts: localhost
   environment:
	env_user: VCD_USER_NAME
	env_password: VCD_USER_PASSWORD
	env_host: VCD_URL            ## VCD Instance URL
	env_org: VCD_ORG             ## VCD ORG to login
	env_api_version: PYVCLOUD_API_VERSION
	env_verify_ssl_certs: false

</code>
</pre>
<p>
VCD Ansible Modules prefer following two ways to set login variables for vCloud Director instance.
</p>
<ol>
<li>
<b>Environment Variables - </b>
The end user can set login variables in the environment as shown above. Once they are set, modules will use these variables for all the subsequent resource operations automatically.
</li>
<li>
<b>Local Variables - </b>
The end user can set login variables for specific module(s) as local variables. This approach gives more freedom to the end user to execute specific module(s) on specific vCloud Director instance(s).
</li>
</ol>
<br />
<p>
By default, the priority will be given to <b>Local Variables</b> than <b>Environment Variables.</b>
</p>

