# Summary

This website is basically a tool that is responsible for managing the life-cycle of any type of private/public key certificate. Currently I'm targeting x.509-like protocols such as HTTPS and other SSL-based protocols. We might also want to investigate SSH too.

Right now, certificates are hard to work with and people either use tons of complicated command line tools like openssl or maybe they have some custom-rolled PKI system internally if they're big enough. What we plan to do is build a system that replaces all of that. This tool will create keys, handle signing both with external CAs and with private CAs, deploy them to appropriate servers (your front-end web servers), monitor for issues such as expiration/revocation, and possibly give automatic cipher security reports. Eventually this will provide for a hands-off-the-wheel certificate system by providing fully automatic renewal and deployments. This will enable customers to only issue very short-lived certificates that constantly rotate, as opposed to the standard of long-lived certificates that last for a year or more. Short-lived certificates will provide better security by reducing the window of a hacker having a valid private key.

We could implement CloudFlare's keyless SSL system. We can also provide features for users with a private CA (common in many enterprises) with an API for certificate signing, OCSP endpoints, and CRL endpoints.

It will also provide a fully-centralized location with multi-user authentication, authorization, and auditing.