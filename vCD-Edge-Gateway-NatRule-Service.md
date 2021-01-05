<h2>vCD Edge Gateway NatRule Service Example Usage</h2>
<ol>
<li>
<h3>vCD Edge Gateway NatRule Service States</h3>
<ul>
<li>
<h5>Create vCD Edge Gateway NatRule Service</h5>
</li>
</ul>
 <pre>
 <code>
     - name: create vCD edge gateway nat rule
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: nat_rule
         service_params:
            - action: snat
              original_address: 10.172.17.11
              translated_address: 192.168.11.1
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
    <li>action - action having values snat/dnat</li>
    <li>original_address - original IP address</li>
    <li>translated_address - translated IP address</li>
    <li>description - nat rule description</li>
    <li>protocol - protocol such as tcp/udp/icmp</li>
    <li>original_port - port no. such as FTP(21)</li>
    <li>translated_port - port no. such as HTTP(80)</li>
    <li>access_type - nat rule type. Default: User</li>
    <li>icmp_type - icmp type such as "Echo-request"</li>
    <li>logging_enabled - true if logging has to be enabled</li>
    <li>enabled - true if rule has to be enabled</li>
    <li>vnic - interface of gateway</li>
 </ul>
 </li>
 <li>state - (Required) "present" to create vCD Edge gateway service</li>
</ul>
<hr />
<ul>
<li>
 <h5>Update vCD Edge Gateway NatRule Services</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: update vCD edge gateway nat rule
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: nat_rule
         service_params:
            - nat_rule_id: 1925000
              original_address: 10.172.17.20
              translated_address: 192.168.11.50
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
    <li>nat_rule_id - nat rule id to update</li>
    <li>original_address - original IP address</li>
    <li>translated_address - translated IP address</li>
    <li>description - nat rule description</li>
    <li>protocol - protocol such as tcp/udp/icmp</li>
    <li>original_port - port no. such as FTP(21)</li>
    <li>translated_port - port no. such as HTTP(80)</li>
    <li>access_type - nat rule type. Default: User</li>
    <li>icmp_type - icmp type such as "Echo-request"</li>
    <li>logging_enabled - true if logging has to be enabled</li>
    <li>enabled - true if rule has to be enabled</li>
    <li>vnic - interface of gateway</li>
 </ul>
 </li>
 <li>state - (Required) "update" to update vCD Edge gateway service</li>
</ul>
<hr />
<ul>
<li>
 <h5>Delete vCD Edge Gateway NatRule Services</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: delete vCD edge gateway nat rule
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: nat_rule
         service_params:
            - nat_rule_id: 19250000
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
    <li>nat_rule_id - nat rule id to delete nat rule</li>
 </ul>
 </li>
 <li>state - (Required) "absent" to delete vCD Edge gateway service</li>
</ul>
<hr />
<li>
<h3>vCD Edge Gateway NatRule Service Operations</h3>
<ul>
 <li>
 <h5>List Edge Gateway Nat rules</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: list vCD edge gateway nat rules
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: nat_rule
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