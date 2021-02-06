<h2>vCD Edge Gateway State Routes Example Usage</h2>
<ol>
<li>
<h3>State Routes States</h3>
<ul>
<li>
<h5>Create State Routes</h5>
</li>
</ul>
 <pre>
 <code>
     - name: create vCD edge gateway static routes
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: static_route
         service_params:
            - network: 127.0.0.1/32
              next_hop: 10.176.3.41
              mtu: 1500
              description: test static route
              route_type: User
              vnic: 0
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
 <li>service - (Required) name of service e.g "static_route"</li>
 <li>service_params - (Required) required arguments to create gateway service
 <ul>
    <li>network - vApp/Org vDC Network in CIDR format e.g. 192.169.1.0/24</li>
    <li>next_hop - IP address of next hop</li>
    <li>route_type - static route type. Default: User</li>
    <li>mtu - Maximum Transmission Units (MTU) e.g 1500 MTU</li>
    <li>description - static route description</li>
    <li>vnic - interface of gateway</li>
 </ul>
 </li>
 <li>state - (Required) "present" to create vCD Edge gateway static routes</li>
</ul>
<hr />
<ul>
<li>
 <h5>Update State Routes</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: update vCD edge gateway static routes
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: static_route
         service_params:
            - network: 127.0.0.1/28
              new_network: 127.0.0.1/32
              mtu: 3000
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
 <li>service - (Required) name of service e.g "static_route"</li>
 <li>service_params - (Required) required arguments to update gateway service
 <ul>
    <li>network - vApp/Org vDC Network in CIDR format e.g. 192.169.1.0/24</li>
    <li>new_network - Updated vApp/Org vDC Network in CIDR format e.g. 192.169.1.0/24</li>
    <li>next_hop - IP address of next hop</li>
    <li>mtu - Maximum Transmission Units (MTU) e.g 1500 MTU</li>
    <li>description - static route description</li>
    <li>vnic - interface of gateway</li>
 </ul>
 </li>
 <li>state - (Required) "update" to update vCD Edge gateway static routes</li>
</ul>
<hr />
<ul>
<li>
 <h5>Delete State Routes</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: delete vCD edge gateway static routes
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: static_route
         service_params:
            - network: 127.0.0.1/32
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
 <li>service - (Required) name of service e.g "static_route"</li>
 <li>service_params - (Required) required arguments to delete gateway service
 <ul>
    <li>network - name of the static route's network to delete</li>
 </ul>
 </li>
 <li>state - (Required) "absent" to delete vCD Edge gateway static routes</li>
</ul>
<hr />
<li>
<h3>Static Routes Operations</h3>
<ul>
 <li>
 <h5>List Static Routes</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: list vCD edge gateway static routes
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: static_route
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
 <li>service - (Required) name of service e.g "static_route"</li>
 <li>operation - (Required) "list" to list all available edge gateway static routes</li>
</ul>
</li>
</ol>