# CGI comms

↑ **Parent:** [Comm type](comm-type.md)

CGI comms are communication mechanisms which show a login page in HTML and use [HTTPS](../https.md) to communicate with the server securely. I.e., like any proper modern website would.

But because this was some early and weird version of the web, [HTTPS](../https.md) was not yet in widespread use, so the main website was in HTTP and the HTTPS was used only for the login page in a subdomain. Also the login page would have a .cgi extension. This makes them particularly [fingerprintable](fingerprints.md).

Some subdomain names were much more common than others, further helping to [fingerprint](fingerprints.md):
- `secure.`: most common
- `ssl.`: also common
But various other more creative subdomains also exist which were linked to the website theme itself, e.g.: `musical-fortune.net` has a `backstage.musical-fortune.net`.

This is what allowed us to find our first two non Reuters ranges! [Section "secure subdomain search on 2013 DNS Census"](secure-subdomain-search-on-2013-dns-census.md)

At first we had some doubt if this was the actual comms mechanism or not, partly because CGI comms are relatively rare. But because:
- they occur often in known IP ranges
- they are so stylistically similar between on another
- citizenlabs specifically mentioned a "CGI" comms method
- on many of these websites the CGI login is the only known [comms](communication-mechanism.md) mechanism
it feels overwhelmingly likely that they are.

The CGI responses on altworldnews.com, commercialspacedesign.com, fgnl.net, globalnewsbulletin.com and round-trip-travel.com use a `document.write` in a hardcoded `<script>` to insert the login form, a probable obfuscation measure.

If we could do a crawl search for `secure.*com/cgi-bin/*.cgi` that might be a good enough fingerprint, maybe even `*.*com/cgi-bin/*.cgi`. Edit: it is not perfect, but we kind of did it: [Section "secure subdomain search on 2013 DNS Census"](secure-subdomain-search-on-2013-dns-census.md).

<a id="image-2011-wayback-machine-archive-of-familyhealthonline-net-indicating-forum-login-page-link"></a>
![](../cia-2010-covert-communication-websites/screenshots/familyhealthonline.net-arrow.jpg)

**[Figure 47](#image-2011-wayback-machine-archive-of-familyhealthonline-net-indicating-forum-login-page-link). 2011 Wayback Machine archive of familyhealthonline.net indicating "FORUM" login page link**.

<a id="image-2013-wayback-machine-archive-of-secure-familyhealthonline-net-cgi-bin-health-cgi"></a>
![](../cia-2010-covert-communication-websites/screenshots/secure.familyhealthonline.net.png)

**[Figure 48](#image-2013-wayback-machine-archive-of-secure-familyhealthonline-net-cgi-bin-health-cgi). 2013 Wayback Machine archive of secure.familyhealthonline.net/cgi-bin/health.cgi**. This is one of the few preserved CGI login pages that we have.

**Table of contents**

- [CGI comms variant](cgi-comms-variant.md)
- [SSL certificate](ssl-certificate.md)

## ↑ Ancestors (16)

1. [Comm type](comm-type.md)
2. [Communication mechanism](communication-mechanism.md)
3. [Reverse engineering](reverse-engineering.md)
4. [Methodology](methodology.md)
5. [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
6. [Central Intelligence Agency](../central-intelligence-agency.md)
7. [American intelligence agency](../american-intelligence-agency.md)
8. [United States Intelligence Community](../united-states-intelligence-community.md)
9. [Intelligence community](../intelligence-community.md)
10. [Secret service](../secret-service.md)
11. [Espionage](../espionage.md)
12. [War](../war.md)
13. [Social science](../social-science.md)
14. [Scientific method](../scientific-method.md)
15. [Science](../science-split.md)
16. [Ciro Santilli's Homepage](../split.md)

## ← Incoming links (11)

- [2013 DNS Census virtual host cleanup](2013-dns-census-virtual-host-cleanup.md)
- [Breakthroughs](breakthroughs.md)
- [Common Crawl](common-crawl.md)
- [Comms reconstruction](comms-reconstruction.md)
- [Communication mechanism](communication-mechanism.md)
- [Hits with nearby IP hits](hits-with-nearby-ip-hits.md)
- [List of websites](list-of-websites.md)
- [Secure subdomain search on 2013 DNS Census](secure-subdomain-search-on-2013-dns-census.md)
- [SSL certificate](ssl-certificate.md)
- [The Reuters websites](the-reuters-websites.md)
- [Codex-powered comms reconstructions](../updates/codex-powered-comms-reconstructions.md)
