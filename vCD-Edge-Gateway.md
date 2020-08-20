<h2>Edge Gateway Example Usage</h2>
<ol>
<li>
<h3>Edge Gateway States</h3>
<ul>
<li>
<h5>Create Edge Gateway</h5>
</li>
</ul>
<pre>
<code>
- name: create edge gateway
   vcd_vdc_gateway:
    org_name: Acme
    vdc_name: ACME_PAYG
    gateway_name: test-gateway
    gateway_backing_config: compact
    external_networks:
      - external-network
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
<li>org_name - (Required) name of the organization</li>
<li>vdc_name - (Required) name of the vdc</li>
<li>gateway_name - (Required) name of the edge gateway</li>
<li>external_networks - (Required) list of external network's name to
which gateway can connect</li>
<li>ogateway_backing_config - (Required) gateway backing config.
Possible values can be compact/full/full4/x-large</li>
<li>description - (Optional) description of the new gateway</li>
<li>is_default_gateway - (Optional) should the new gateway be configured as
the default gateway. default value is False</li>
<li>selected_extnw_for_default_gw - (Optional) selected external network
for default gateway.</li>
<li>default_gateway_ip - (Optional) selected dafault gateway IP</li>
<li>is_default_gw_for_dns_relay_selected - (Optional) is default gateway
for dns relay selected. default value is False</li>
<li>is_ha_enabled - (Optional) is HA enabled. default value is False</li>
<li>should_create_as_advanced - (Optional) should_create_as_advanced.
default value is False</li>
<li>is_dr_enabled - (Optional) is_dr_enabled. default value is False</li>
<li>is_ip_settings_configured - (Optional) is ip settings configured. default
value is False</li>
<li>ext_net_to_participated_subnet_with_ip_settings - (Optional) external network to subnet ip with ip assigned in case of manual
else Auto e.g., {"ext_net' : {'10.3.2.1/24' : Auto/10.3.2.2}}</li>
<li>is_sub_allocate_ip_pools_enabled - (Optional) is sub allocate ip
pools enabled. default value is False</li>
<li>ext_net_to_subnet_with_ip_range - (Optional) external network to sub
allocated ip with ip ranges e.g., {'ext_net' : {'10.3.2.1/24' : [
'10.3.2.2-10.3.2.5', '10.3.2.12-10.3.2.15']}}</li>
<li>ext_net_to_rate_limit - (Optional) external network to rate limit
e.g., {'ext_net' : {100 : 100}}</li>
<li>is_flips_mode_enabled - (Optional) is_flips_mode_enabled. default value is False</li>
<li>edgeGatewayType - (Optional) edge gateway type. possible values will
be NSXV_BACKED/NSXT_BACKED/NSXT_IMPORTED</li>
<li>state == "present" (Required) to create edge gateway</li>
</ul>
<hr />
<ul>
<li>
<h5>Update Edge Gateway</h5>
</li>
</ul>
<pre>
<code>
- name: update edge gateway
  vcd_vdc_gateway:
    org_name: Acme
    vdc_name: ACME_PAYG
    gateway_name: test-gateway
    new_gateway_name: test-gateway-01
    ha_enabled: true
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
<li>org_name - (Required) name of the organization</li>
<li>vdc_name - (Required) name of the vdc</li>
<li>gateway_name - (Required) name of the edge gateway</li>
<li>new_gateway_name - (Optional) new name of the gateway</li>
<li>ha_enabled - (Optional) is ha enabled for the gateway. default
value is None</li>
<li>description - (Optional) description of the new gateway</li>
<li>state == "update" (Required) to update edge gateway</li>
</ul>
<hr />
<ul>
<li>
<h5>Delete Edge Gateway</h5>
</li>
</ul>
<pre>
<code>
- name: delete edge gateway
  vcd_vdc_gateway:
    org_name: Acme
    vdc_name: ACME_PAYG
    gateway_name: test-gateway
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
<li>org_name - (Required) name of the organization</li>
<li>vdc_name - (Required) name of the vdc</li>
<li>gateway_name - (Required) name of the edge gateway</li>
<li>state == "absent" (Required) to delete edge gateway</li>
</ul>
<hr />
<li>
<h3>Edge Gateway Operations</h3>
<ul>
<li>
<h5>Update Subnet IP Pool</h5>
</li>
</ul>
<pre>
<code>
- name: update subnet ip pools
  vcd_vdc_gateway:
    org_name: Acme
    vdc_name: ACME_PAYG
    gateway_name: test-gateway
    ext_net_subnet_allocated_ip_pool:
      external-network: 10.176.3.20-10.176.3.25
    operation: update_ip_pool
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
<li>org_name - (Required) name of the organization</li>
<li>vdc_name - (Required) name of the vdc</li>
<li>gateway_name - (Required) name of the edge gateway</li>
<li>ext_net_subnet_allocated_ip_pool - (Required) updated subnet ip ranges for
the external network</li>
<li>operation == "update_ip_pool" (Required) to update the subnet ip pool attached with the external network of a edge gateway</li>
</ul>
<hr />
<ul>
<li>
<h5>Add External Network</h5>
</li>
</ul>
<pre>
<code>
- name: add external network
  vcd_vdc_gateway:
    org_name: Acme
    vdc_name: ACME_PAYG
    gateway_name: test-gateway
    ext_net_to_participated_subnet_with_ip_settings:
      external-network:
        172.17.11.1/24: 172.17.11.102
    operation: add_network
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
<li>org_name - (Required) name of the organization</li>
<li>vdc_name - (Required) name of the vdc</li>
<li>gateway_name - (Required) name of the edge gateway</li>
<li>ext_net_to_participated_subnet_with_ip_settings - (Required) -
external network to subnet ip with ip assigned in case of manual
else Auto e.g., {"ext_net' : {'10.3.2.1/24' : Auto/10.3.2.2}}
</li>
<li>operation == "add_network" (Required) to add a new external network to edge gateway</li>
</ul>
<hr />
<ul>
<li>
<h5>Remove External Network</h5>
</li>
</ul>
<pre>
<code>
- name: remove external network
  vcd_vdc_gateway:
    org_name: Acme
    vdc_name: ACME_PAYG
    gateway_name: test-gateway
    external_networks:
      - external-network
    operation: remove_network
  register: output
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
<li>org_name - (Required) name of the organization</li>
<li>vdc_name - (Required) name of the vdc</li>
<li>gateway_name - (Required) name of the edge gateway</li>
<li>external_networks - (Required) list of external networks to be removed</li>
<li>operation == "remove_network" (Required) to remove an external network from edge gateway</li>
</ul>
</li>
</ol>