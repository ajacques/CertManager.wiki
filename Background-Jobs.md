# ValidateCertificateJob

Scheduling: Every 5 minutes

This job is executing periodically to automatically ensure the state of all deployed certificates and validity of certificates. Certificates will be checked for the following conditions:

* Expiration
* Revocation (CRL, OCSP) for externally signed
* Insecure settings

Services will be checked (varies by service-type):

* Synchronized with internal store [Salt]

# DeployServiceJob

Scheduling: On-demand

This job is executed to deploy a certificate to a service. Depending on the service configuration, this may be performed by pushed the certificate out to a file on a set of hosts using Salt-stack. Host status is tracked using the Ephemeral data-store (Redis) keyed by the host+service composite key.