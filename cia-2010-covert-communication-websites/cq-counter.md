# CQ Counter

↑ **Parent:** [Data sources](data-sources.md)

[http://cqcounter.com](http://cqcounter.com) has an exceptionally complete database containing:
- domains
- IP of the domain in the past e.g. [http://cqcounter.com/whois/site/activegaminginfo.com.html](http://cqcounter.com/whois/site/activegaminginfo.com.html) which actually contains the IP 66.175.106.148!
- 727 x 545 screenshots from the past e.g. at: [http://cqcounter.com/whois/www/activegaminginfo.com.html](http://cqcounter.com/whois/www/activegaminginfo.com.html). These were also presumably meant to show as a thumbnail on the main page: [http://cqcounter.com/whois/www/activegaminginfo.com.html](http://cqcounter.com/whois/www/activegaminginfo.com.html) but don't because it's buggy. It's not as good as the HTML from Wayback machine as we can't confirm comms like that, but still this can d help to verify if known in-range domains that the wayback machine didn't archive well (because it is buggy as hell?) have correct style and if they have anything fun in them. We are storing:
  - a backup of the screenshots at: [https://github.com/cirosantilli/media/tree/master/cia-2010-covert-communication-websites/screenshots/cqcounter](https://github.com/cirosantilli/media/tree/master/cia-2010-covert-communication-websites/screenshots/cqcounter)
  - a list of their source URLs at: [https://github.com/cirosantilli/media/blob/master/cia-2010-covert-communication-websites/cqcounter-images.txt](https://github.com/cirosantilli/media/blob/master/cia-2010-covert-communication-websites/cqcounter-images.txt) This should be merged into hits.json but we are lazy.
- content of HTML `<title>` elements

Unfortunately I can't find a reverse IP search method.

And perhaps due to having lots of [CAPTCHAs](../captcha.md), Google doesn't seem to index that website very well... it even has a tiny screenshot! And it also shows some more metadata beyond IP, e.g. HTTP response headers, which notably contain stuff like `Server: Apache-Coyote/1.1`.

They seem to have an exceptionally complete database.

Both [http://cqcounter.com/whois/www/teclafinance.com.html](http://cqcounter.com/whois/www/teclafinance.com.html) and [http://cqcounter.com/whois/site/activegaminginfo.com.html](http://cqcounter.com/whois/site/activegaminginfo.com.html) both are broken, so it appears that their screenshot mechanism at the time did nor support Chinese characters well.

They also have some random localized versions:
- [https://dawhois.com/site/activegaminginfo.com.html](https://dawhois.com/site/activegaminginfo.com.html)
- [https://www.bgwhois.com/site/activegaminginfo.com.html](https://www.bgwhois.com/site/activegaminginfo.com.html)
These can be useful if your IP gets blacklisted on the main site because you were checking too many sites.

As of 2025 they are marked at [http://cqcounter.com/](http://cqcounter.com/) as "Copyright 2000-2004".

## ↑ Ancestors (14)

1. [Data sources](data-sources.md)
2. [Methodology](methodology.md)
3. [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
4. [Central Intelligence Agency](../central-intelligence-agency.md)
5. [American intelligence agency](../american-intelligence-agency.md)
6. [United States Intelligence Community](../united-states-intelligence-community.md)
7. [Intelligence community](../intelligence-community.md)
8. [Secret service](../secret-service.md)
9. [Espionage](../espionage.md)
10. [War](../war.md)
11. [Social science](../social-science.md)
12. [Scientific method](../scientific-method.md)
13. [Science](../science-split.md)
14. [Ciro Santilli's Homepage](../split.md)

## ← Incoming links (8)

- [Backlinks](backlinks.md)
- [Hits with nearby IP hits](hits-with-nearby-ip-hits.md)
- [JS password-only](js-password-only.md)
- [List of websites](list-of-websites.md)
- [Wayback Machine](wayback-machine.md)
- [60 new CIA website screenshots discovered on CQ Counter](../updates/60-new-cia-website-screenshots-discovered-on-cq-counter.md)
- [WhoisXMLAPI whois history squeezed further and better understood](../updates/60-new-cia-website-screenshots-discovered-on-cq-counter/whoisxmlapi-whois-history-squeezed-further-and-better-understood.md)
- [Backing up CIA website archives for research and posterity](../updates/backing-up-cia-website-archives-for-research-and-posterity.md)
