<h1 id="mynepalnews-com-webalizer">mynepalnews.com Webalizer</h1>

↑ **Parent:** [Possible HTML information leaks](possible-html-information-leaks.md)

While inspecting [CIA 2010 websites dumps](cia-2010-websites-dump.md) for the largest websites, we realized that mynepalnews.com domain contains Wayback machine archives of a [Webalizer](https://en.wikipedia.org/wiki/Webalizer) instance under [under /stats](https://web.archive.org/web/*/http://mynepalnews.com/stats/*).

Webalizer is an ancient web traffic analytics script written in C, and in this case it publicly shows request IPs and referrer URLs.

There are 6 archived URLs:
- Webalizer homepage: [/stats/](https://web.archive.org/web/20110204095803/http://mynepalnews.com:80/stats/)
- 5 monthly statistics pages:
  - [/stats/usage\_200805.html](https://web.archive.org/web/20110204095809/http://mynepalnews.com/stats/usage_200805.html)
  - [/stats/usage\_200806.html](https://web.archive.org/web/20110204095815/http://mynepalnews.com:80/stats/usage_200806.html)
  - [/stats/usage\_200901.html](https://web.archive.org/web/20110204095848/http://mynepalnews.com:80/stats/usage_200901.html)
  - [/stats/usage\_200903.html](https://web.archive.org/web/20110204095411/http://mynepalnews.com:80/stats/usage_200903.html)
  - [/stats/usage\_200904.html](https://web.archive.org/web/20110203000536/http://mynepalnews.com:80/stats/usage_200904.html)

<a id="image-2011-wayback-machine-archive-of-mynepalnews-com-80-stats-webalizer-root-page"></a>
![](../cia-2010-covert-communication-websites/screenshots/mynepalnews.com-webalizer.jpg)

**[Figure 44](#image-2011-wayback-machine-archive-of-mynepalnews-com-80-stats-webalizer-root-page). 2011 Wayback Machine archive of mynepalnews.com:80/stats/ Webalizer root page**. The summary image is missing, but it would have been a traffic graph, [https://www.mediacollege.com/internet/statistics/software/webalizer/](https://www.mediacollege.com/internet/statistics/software/webalizer/) contains a full screenshot

It is one of the most ridiculously mind blowing things we have come across in our entire research, with potential to leak
- IPs of all of handlers, assets and counterintelligence
- the Google dork searches Iranian counterintelligence would have used to find new websites

This fact is so mind blowing that it initially made us question if this an actual hit or just style coincidence given that the domain is not in a known domain range as of writin.

However, mynepalnews.com also happens to have a perfectly archived [JAR slideshow](jar-slideshow.md) comms, so we are certain that it is in fact a hit.

It is therefore almost certain that this instance is automatically spun up by the hosting provider and was possibly not configured properly by the CIA to turn it off.

The only open question thoug his how the Wayback Machine could have found that path to crawl, as there were no links to it from the main website. We might never know.

Some of the best finds so far follow.

[/stats/usage\_200903.html](https://web.archive.org/web/20110204095411/http://mynepalnews.com:80/stats/usage_200903.html) has on visit with hostname `proxy01.auab.centaf.af.mil` which Codex confidently maps to [Al Udeid Air Base](https://en.wikipedia.org/wiki/File:Al_Udeid_Air_Base.jpg) in [Qatar](../qatar.md). Absolutely Epic. This tells us the proxy US-based handlers may have used, or perhaps where they were stationed at. Makes sense that they were deployed to the middle east. URL breakdown:
- `mil`: US military toplevel
- `af`: US Air Force, e.g. [https://www.af.mil/](https://www.af.mil/)
- `centaf`: Central Command Air Forces, the Air Force part of Central Command. Central Command (CENTCOM) is the suborganization of the United States military for the central region of operation including the Middle East. It is "Central" relative to being in the middle of Europe and the pacific islands. Rename AFCENT in 2008[https://www.af.mil/News/Article-Display/Article/124070/centaf-now-afcent-with-redesignation/](https://www.af.mil/News/Article-Display/Article/124070/centaf-now-afcent-with-redesignation/)

  <a id="image-unified-combatant-command-map"></a>
  <img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/7/75/Unified_Combatant_Commands_map.svg/960px-Unified_Combatant_Commands_map.svg.png" alt="" height="600">

  **[Figure 45](#image-unified-combatant-command-map). Unified combatant command map**.
- `auab`: Al Udeid Air Base. (AUAB)

  The abbreviation is used in official material, e.g. in particular this fantastic brochure entitled [WELCOME TO QATAR! A RESOURCE GUIDE FOR FAMILIES AT AL UDEID AIR BASE](https://www.afcent.af.mil/Portals/82/Users/149/41/1941/Welcome%20to%20Qatar%20Resource%20Guide%20updated%20as%20of%2020181126%20%20-%20Final.pdf) which contains email contacts such as:
  ```
  ECES.HousingManager@auab.afcent.af.mil
  ```

  <a id="image-aerial-view-of-al-udeid-air-base-in-2004"></a>
  <img src="https://thumb.wikimedia.org/wikipedia/commons/thumb/5/54/Al_Udeid_Air_Base.jpg/1280px-Al_Udeid_Air_Base.jpg?utm_source=en.wikipedia.org&amp;utm_campaign=index&amp;utm_content=thumbnail" alt="" height="600">

  **[Figure 46](#image-aerial-view-of-al-udeid-air-base-in-2004). Aerial view of Al Udeid Air Base in 2004**.

[/stats/usage\_200901.html](https://web.archive.org/web/20110204095848/http://mynepalnews.com/stats/usage_200901.html) has one visit from `vance012.net.gov.bc.ca`, a British Columbia (Canada) government hostname. Codex cannot identify what is `vance012`. Could be just Canada building up a passive DNS DB.

A few Google dorks are visible under the "Total Search Strings" section:
- [/stats/usage\_200805.html](https://web.archive.org/web/20110204095809/http://mynepalnews.com:80/stats/usage_200805.html): `inurl:cgi server_software` at  which is almost certainly a Google dork search, which we know is something that the Iranians used to find the websites.
- [/stats/usage\_200903.html](https://web.archive.org/web/20110204095411/http://mynepalnews.com:80/stats/usage_200903.html): `cgi-bin/check.cgi` and `check.cgi`
We also see many hits incoming for `divavillage`, which is one of the "ads" present in the page. Another string which has hits is "emafroditas" and "fotos de emafroditas". But why.

[/stats/usage\_200806.html](https://web.archive.org/web/20110204095815/http://mynepalnews.com:80/stats/usage_200806.html) has hits from [DomainTools](domaintools.md), so possibly counterintelligence:
- [http://whois.domaintools.com/mynepalnews.com](http://whois.domaintools.com/mynepalnews.com)
- [http://www.whois.sc/mynepalnews.com](http://www.whois.sc/mynepalnews.com). This was the original nane of [DomainTools](domaintools.md). whois.sc was then later setup as a redirects to domaintools.com, which is where it stands as of November 2026

[/cgi-bin/check.cgi](https://web.archive.org/web/20110204095351/http://mynepalnews.com/cgi-bin/check.cgi) was served on the site and archived and contains some server metadata. In particular it lists:
```
SERVER_ADMIN = mmadev@mmadev.com
```
[mmadev.com](https://web.archive.org/web/20100517201444/http://mmadev.com/) redirects to [mmaweb.net](https://web.archive.org/web/20100510154122/http://www.mmaweb.net/), which was a web hosting company, so certainly where the site was hosted. Their website in particular advertise hosting Servlets.

Five logged IPs map to Iranian networks in the November 2026 IPFire dataset with one visit each:
- [/stats/usage\_200901.html](https://web.archive.org/web/20110204095848/http://mynepalnews.com:80/stats/usage_200901.html): 89.165.104.77, 78.38.255.141
- [/stats/usage\_200903.html](https://web.archive.org/web/20110204095411/http://mynepalnews.com:80/stats/usage_200903.html): 78.38.173.133, 80.71.126.69, and 80.191.130.28

One domain is Pakistani `lhr63.pie.net.pk` with one hit on [/stats/usage\_200903.html](https://web.archive.org/web/20110204095411/http://mynepalnews.com:80/stats/usage_200903.html):
- `pie`: Pakistan Internet Exchange, operated by Pakistan Telecommunication Company Limited.
- `lhr`: presumably Lahore, the capital of Pakistan

[/usage\_200904.html](https://web.archive.org/web/20110203000536/http://mynepalnews.com:80/stats/usage_200904.html) logs the following Chinese visits:
- 130.127.223.222.broad.xt.he.dynamic.163data.com.cn
- 84.73.210.222.broad.cd.sc.dynamic.163data.com.cn
- 2.0.204.121.board.fz.fj.dynamic.163data.com.cn
These are possibly linked to NetEase, though they could also be independently named 163 for the same reason that NetEase choise 163.com: 163 was a dialup code for the early Chinese Internet. The start of each of those hosts is presumably an IP in reverse order, e.g. 222.223,17.130 and GeoIP puts the three of them in China as of November 2026.

For Pakistan and China, it feels like these could just as well be commercial data gathering by going over [zone files](../zone-file.md), but we will never know. In the case of Iran, counter-intelligence or asset usage seems more probable.

Some of Webalizer pages list [/servlet/SnoopServlet, which actually has an archive](https://web.archive.org/web/20110204095758/http://mynepalnews.com/servlet/SnoopServlet). This seem to be another dianogstics page that that amazing web hosting provider would automatically setup.

Lot's of referrer spam too as well.

## ↑ Ancestors (14)

1. [Possible HTML information leaks](possible-html-information-leaks.md)
2. [Results](results.md)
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

## ← Incoming links (2)

- [List of websites](list-of-websites.md)
- [Other cute new finds](../updates/other-cute-new-finds.md)
