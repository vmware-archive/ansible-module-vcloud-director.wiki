<h2>vCD Edge Gateway Firewall Service Example Usage</h2>
<ol>
<li>
<h3>vCD Edge Gateway Firewall Service States</h3>
<ul>
<li>
<h5>Create vCD Edge Gateway Firewall Service</h5>
</li>
</ul>
 <pre>
 <code>
     - name: create vCD edge gateway firewall
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: firewall
         service_params:
            - name: test_firewall
              action: accept
              type: User
              enabled: True
              logging_enabled: False
              source_values:
                - ip:
                    - "192.168.110.102-192.168.110.115"
              destination_values:
                - gatewayinterface:
                    - "external-network-3"
              services:
                - tcp:
                    source_port: any
                    destination_port: any
            - name: test_firewall_2
              action: accept
              type: User
              enabled: True
              logging_enabled: False
              source_values:
                - ip:
                    - "192.168.110.102-192.168.110.115"
              destination_values:
                - gatewayinterface:
                    - "external-network-3"
              services:
                - tcp:
                    source_port: any
                    destination_port: any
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
 <li>vdc - (Required) name of vdc</li>
 <li>gateway - (Required) name of gateway</li>
 <li>service - (Required) name of service e.g "firewall/nat_rule"</li>
 <li>service_params - (Required) required arguments to create gateway service
 <ul>
    <li>name - name of the firewall rule</li>
    <li>action - possible values accept/deny</li>
    <li>type - firewall rule type. Default: User</li>
    <li>enabled - true if the rule has to be enabled</li>
    <li>logging_enabled - true if the logging has to be enabled</li>
    <li>source_values - list of source values</li>
    <li>destination_values - list of destination values</li>
    <li>services - protocol to port mapping</li>
 </ul>
 </li>
 <li>state - (Required) "present" to create vCD Edge gateway service</li>
</ul>
<hr />
<ul>
<li>
 <h5>Update vCD Edge Gateway Firewall Services</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: update vCD edge gateway firewall
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: firewall
         service_params:
            - name: test_firewall
              source_values:
                - gatewayinterface:
                    - "external-network-3"
              destination_values:
                - ip:
                    - "192.168.110.102-192.168.110.115"
              services:
                - tcp:
                    source_port: any
                    destination_port: any
            - name: test_firewall_2
              source_values:
                - gatewayinterface:
                    - "external-network-3"
              destination_values:
                - ip:
                    - "192.168.110.102-192.168.110.115"
              services:
                - tcp:
                    source_port: any
                    destination_port: any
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
 <li>vdc - (Required) name of vdc</li>
 <li>gateway - (Required) name of gateway</li>
 <li>service - (Required) name of service e.g "firewall/nat_rule"</li>
 <li>service_params - (Required) required arguments to update gateway service
 <ul>
    <li>name - name of the firewall rule to update</li>
    <li>new_name - new name for the firewall</li>
    <li>source_values - list of source values</li>
    <li>destination_values - list of destination values</li>
    <li>services - protocol to port mapping</li>
 </ul>
 </li>
 <li>state - (Required) "update" to update vCD Edge gateway service</li>
</ul>
<hr />
<ul>
<li>
 <h5>Delete vCD Edge Gateway Firewall Services</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: delete vCD edge gateway firewall
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: firewall
         service_params:
            - name: test_firewall
            - name: test_firewall_2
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
 <li>vdc - (Required) name of vdc</li>
 <li>gateway - (Required) name of gateway</li>
 <li>service - (Required) name of service e.g "firewall/nat_rule"</li>
 <li>service_params - (Required) required arguments to delete gateway service
 <ul>
    <li>name - name of the firewall rule to delete</li>
 </ul>
 </li>
 <li>state - (Required) "absent" to delete vCD Edge gateway service</li>
</ul>
<hr />
<li>
<h3>vCD Edge Gateway Firewall Service Operations</h3>
<ul>
 <li>
 <h5>List Edge Gateway Firewalls</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: list vCD edge gateway firewalls
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: firewall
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
 <li>vdc - (Required) name of vdc</li>
 <li>gateway - (Required) name of gateway</li>
 <li>service - (Required) name of service e.g "firewall/nat_rule"</li>
 <li>operation - (Required) "list" to list all available edge gateway firewalls</li>
</ul>
</li>
</ol>