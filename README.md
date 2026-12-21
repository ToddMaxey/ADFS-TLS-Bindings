# TLS certificate bindings for AD FS and Web Application Proxy

[ADFS.TLS.Bindings.ps1](./ADFS.TLS.Bindings.ps1) is a PowerShell template for inspecting and replacing selected HTTP.sys TLS certificate bindings on a local Active Directory Federation Services (AD FS) or Web Application Proxy (WAP) server.

> **Review before use.** The script deletes existing bindings before it adds their replacements. A missing certificate, incorrect thumbprint or failed command can leave an endpoint without a working TLS binding. The prompts ask whether you have checked your work. They do not validate the configuration or provide automatic rollback.

## Why the hostname and port matter

A user can sign in with a password while certificate authentication fails on the same farm. The two requests can reach different HTTP.sys bindings. Check the hostname and port of the **failing request** before deciding which binding to change.

| Deployment | What to verify | Microsoft certificate replacement cmdlet |
| --- | --- | --- |
| AD FS with default certificate authentication | Federation traffic uses port 443. User certificate authentication typically uses port 49443 or another configured port. | `Set-AdfsSslCertificate` |
| AD FS with alternate client TLS binding | Both paths use 443. User certificate authentication uses a separate name such as `certauth.sts.contoso.com`. | `Set-AdfsAlternateTlsClientBinding` |
| Web Application Proxy | Check the public-facing proxy bindings on each WAP server. A successful internal test can bypass the proxy entirely. | `Set-WebApplicationProxySslCertificate` |

For routine certificate replacement, start with [Microsoft's AD FS and WAP procedure](https://learn.microsoft.com/en-us/windows-server/identity/ad-fs/operations/manage-ssl-certificates-ad-fs-wap). It describes farm behavior levels, permissions and when changes propagate to other nodes. The script here issues local `netsh` commands. It does not distribute a certificate across the farm.

## Inspect the server first

Use an elevated Windows PowerShell session with the appropriate role tools. These commands only read the current state.

```powershell
# On either role
netsh http show sslcert
Get-ChildItem Cert:\LocalMachine\My |
    Select-Object Subject, DnsNameList, Thumbprint, NotAfter, HasPrivateKey

# On an AD FS server
Get-AdfsSslCertificate

# On a WAP server
Get-WebApplicationProxySslCertificate
```

Save the results for each node. Record each binding's hostname or IP address, port, certificate hash, application ID, certificate store, trust list and client certificate settings. Keep the previous certificate and private key available until all tests pass. Verify name coverage, validity, trust and private key access for the replacement certificate.

## What the template changes

- **AD FS** replaces the bindings for `localhost:443`, the federation service name on port 443 and the configured certificate authentication hostname and port. **WAP** replaces the latter two bindings. The script enables client certificate negotiation on the certificate authentication binding.
- **Edit the configuration block in a working copy.** Confirm `$guid`, `$certhash`, `$stsname`, `$certauthstsname` and `$certauthport` against the inventory. The Contoso names and sample hash are placeholders. Check the hostname as well as the port when switching between binding modes.
- **Device registration** has two variables, `$deviceregistration` and `$deviceregistrationname`. Neither is used by the binding commands. Check any Enterprise Registration bindings separately.
- **Load balancer probes** may omit Server Name Indication (SNI). The optional block attempts to add a wildcard IPv4 binding at `0.0.0.0:443`. It is disabled by default, runs outside the role checks and does not replace an existing IP binding. Check for conflicts with other services and confirm the probe's behavior before considering it.

The script calls `Get-AdfsSslCertificate` before checking the role. A WAP-only host may lack that cmdlet. Check each native command's result independently. The final binding listing alone cannot establish that every operation succeeded.

## Validate and recover

Drain the node from service before changing its bindings. Afterward, compare the inventory with the intended configuration. Test ordinary sign-in, user certificate authentication, any device registration flow and the health probe. Repeat the client tests through the external WAP path. Confirm the certificate actually presented to the client at each TLS termination point.

If a test fails, keep the affected node out of service. Restore its previous certificate and binding settings using the saved inventory and the appropriate role procedure. Repeat the tests before returning traffic to the node.

## References

- [Microsoft Learn — HTTP.sys binding commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/netsh-http)
- [Microsoft Learn — Get-AdfsSslCertificate](https://learn.microsoft.com/en-us/powershell/module/adfs/get-adfssslcertificate?view=windowsserver2025-ps)
- [Microsoft Learn — Get-WebApplicationProxySslCertificate](https://learn.microsoft.com/en-us/powershell/module/webapplicationproxy/get-webapplicationproxysslcertificate?view=windowsserver2025-ps)
