# DNS-Email-Security-Audit

> Domain/client details below are generalized (`clientdomain.com`). Swap in real details only with the client's permission.

## What I did

A client's website had an automated DNS/security scan run against it, which flagged issues across DNSSEC, Email (MX/SPF/DKIM/DMARC), Nameserver Configuration, and CAA/Certificates. I investigated each flag by hand to confirm what was actually wrong versus what was a false positive, then gave the client a prioritized fix list.

## Tools used

- PowerShell (`Resolve-DnsName`)
- WHOIS lookup
- Shodan, Censys, SecurityTrails (checking for origin IP exposure behind the CDN)

## Commands run

Checked nameservers directly against public resolvers, to rule out stale/cached results:

```powershell
Resolve-DnsName -Name clientdomain.com -Type NS -Server 8.8.8.8 -DnsOnly
```

Result showed Hostinger nameservers (`*.dns-parking.com`), even though `nslookup` output elsewhere had looked like Cloudflare.

Checked for an apex CNAME and SOA record directly against the authoritative server:

```powershell
Resolve-DnsName -Name clientdomain.com -Type CNAME -Server pixel.dns-parking.com -DnsOnly
Resolve-DnsName -Name clientdomain.com -Type SOA -Server 8.8.8.8 -DnsOnly
```

No CNAME existed at the root — the scanner's "CNAME at apex" flag was a false positive.

Checked A records to see what was actually serving the site:

```powershell
Resolve-DnsName -Name clientdomain.com -Type A -Server 8.8.8.8 -DnsOnly
```

Returned Cloudflare IP ranges (`162.159.x.x`, `172.66.x.x`). This explained the earlier confusion: the domain's DNS is hosted at Hostinger, but the website traffic is proxied through Cloudflare. Two different providers doing two different jobs.

Checked DNSSEC status:

```powershell
Resolve-DnsName -Name clientdomain.com -Type DS -Server 8.8.8.8 -DnsOnly
Resolve-DnsName -Name clientdomain.com -Type DNSKEY -Server 8.8.8.8 -DnsOnly
```

Both empty — DNSSEC was not enabled.

Checked mail records:

```powershell
Resolve-DnsName -Name clientdomain.com -Type MX -Server 8.8.8.8 -DnsOnly
Resolve-DnsName -Name clientdomain.com -Type TXT -Server 8.8.8.8 -DnsOnly
```

MX pointed to Hostinger's mail servers. SPF record existed and was valid (`v=spf1 include:_spf.mail.hostinger.com ~all`).

Checked DMARC:

```powershell
Resolve-DnsName -Name _dmarc.clientdomain.com -Type TXT -Server 8.8.8.8 -DnsOnly
```

Record existed but was `v=DMARC1; p=none` — no reporting address, policy set to take no action on failures.

Checked DKIM under common selector names:

```powershell
Resolve-DnsName -Name hostingermail1._domainkey.clientdomain.com -Type TXT -Server 8.8.8.8 -DnsOnly
Resolve-DnsName -Name default._domainkey.clientdomain.com -Type TXT -Server 8.8.8.8 -DnsOnly
```

Both returned NXDOMAIN — DKIM was not configured.

## Findings

1. DNSSEC not enabled — no DNSKEY/DS records.
2. "CNAME at apex" scan flag — false positive, confirmed no CNAME at root.
3. No CAA records — any CA could currently issue a certificate for the domain.
4. DMARC set to `p=none` with no reporting address — spoofed mail wouldn't be blocked or reported.
5. DKIM not configured — outgoing mail is unsigned.
6. Nameservers both on Hostinger's network — no redundancy across providers.
7. Origin IP not found via Shodan/Censys/SecurityTrails — Cloudflare proxy is not trivially bypassable.

## Recommendations given to client

- Enable DKIM through the hosting provider's email settings.
- Update DMARC to add a reporting address (`rua=`), keep policy at `p=none` initially, move to `quarantine` then `reject` only after reports confirm legitimate mail passes.
- Enable DNSSEC at whichever provider actually controls the DNS zone (confirmed by checking delegation, not assumed).
- Add CAA records only after confirming the real issuing CA from the live certificate.
- Flagged the Hostinger/Cloudflare split as something to clarify for any future full migration — not urgent.

## Outcome

Client approved the fixes. DKIM, DMARC reporting, DNSSEC, and CAA changes were scheduled with no downtime or mail disruption.
