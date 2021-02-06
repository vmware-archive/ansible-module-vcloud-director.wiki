<h2>vCD Edge Gateway SSL-Certificates Example Usage</h2>
<ol>
<li>
<h3>SSL-Certificates States</h3>
<ul>
<li>
<h5>Add SSL-Certificates</h5>
</li>
</ul>
 <pre>
 <code>
     - name: add vCD edge gateway ssl-certificates
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: ssl_certificates
         service_params:
            - cert_file_path: '/Users/mtaneja/Downloads/certificates/bob.crt'
              key_file_path: '/Users/mtaneja/Downloads/certificates/bob.key'
              cert_type: service
            - cert_file_path: '/Users/mtaneja/Downloads/certificates/carol.crt'
              key_file_path: '/Users/mtaneja/Downloads/certificates/carol.key'
              cert_type: service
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
 <li>service - (Required) name of service e.g "ssl_certificates"</li>
 <li>service_params - (Required) required arguments to create gateway service
 <ul>
    <li>cert_file_path - Service certificate file path. Required for all types of certificates</li>
    <li>key_file_path - private key file path. Required only for "service" type certificates</li>
    <li>key_passphrase - private key passphrase. Required only for "service" type certificates. Default: None</li>
    <li>description - description for certificate</li>
    <li>cert_type - type of certificate e.g "service/ca/crl"</li>
 </ul>
 </li>
 <li>state - (Required) "present" to add vCD Edge gateway ssl certificate</li>
</ul>
<hr />
<ul>
<li>
<h5>Delete SSL-Certificates</h5>
</li>
</ul>
 <pre>
 <code>
     - name: delete vCD edge gateway ssl-certificates
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: ssl_certificates
         service_params:
            - cert_name: bob
              cert_type: service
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
 <li>service - (Required) name of service e.g "ssl_certificates"</li>
 <li>service_params - (Required) required arguments to delete gateway service
 <ul>
    <li>cert_name - name of the certificate to delete</li>
    <li>cert_type - type of certificate e.g "service/ca/crl"</li>
 </ul>
 </li>
 <li>state - (Required) "absent" to delete vCD Edge gateway ssl certificate</li>
</ul>
<hr />
<li>
<h3>SSL-Certificates Operations</h3>
<ul>
 <li>
 <h5>List SSL-Certificates</h5>
 </li>
</ul>
 <pre>
 <code>
     - name: list vCD edge gateway ssl-certificates
       vcd_gateway_services:
         vdc: ACME_PAYG
         gateway: edge-gateway
         service: ssl_certificates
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
 <li>service - (Required) name of service e.g "ssl_certificates"</li>
 <li>operation - (Required) "list" to list all available edge gateway ssl-certificates</li>
</ul>
</li>
</ol>