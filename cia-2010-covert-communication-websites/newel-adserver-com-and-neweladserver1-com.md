<h1 id="newel-adserver-com-and-neweladserver1-com">newel-adserver.com and neweladserver1.com</h1>

↑ **Parent:** [Unconfirmed website with contact details](unconfirmed-website-with-contact-details.md)

[Anonymous data source 1](anonymous-data-source-1.md) places both of them at 212.209.79.52 on February 3, 2011.

The [September 12, 2007 capture of ad.html on newel-adserver.com](https://web.archive.org/web/20070912120401id_/http://www.newel-adserver.com/ad.html) is small, contains a link to newel.com and link to a JAR:
```
<APPLET archive="newel.jar" code="a.a" width=1 height=1 MAYSCRIPT>
```
but this domain does not have an archive of the JAR. It links to an image but the image was not archived.

The [March 20, 2008 capture of neweladserver1.com/ad.html](https://web.archive.org/web/20080320192219/http://www.neweladserver1.com/ad.html) advertised the same inventory and loaded `newel.jar` with `code="b.a"`, but there are archives of the JAR from [August 2010](https://web.archive.org/web/20100811000902/http://www.neweladserver1.com/newel.jar) and [January 2011](https://web.archive.org/web/20110119022634/http://www.neweladserver1.com/newel.jar) captures. The recovered applet contains the `b.a` class referenced in 2008. The earlier `a.a` class is absent.

The image of ad.html, [ad1.jpg](https://web.archive.org/web/20100811000848im_/http://www.neweladserver1.com/images/ad1.jpg) is preserved and reverse image searches to [French Art Deco Octopus Gilt Metal and Glass Chandelier](https://www.newelprops.com/products/french-art-deco-octopus-gilt-metal-and-glass-chandelier-1) rentable on newelprops.com for a bargain, only $6,300. Later versions added more Arabic text e.g. [this September 2008 capture](https://web.archive.org/web/20080901082757/http://www.neweladserver1.com/ad.html) adds another image on top with more text:

> In the world  
> Final  
> Antique  
> Resources  
> Art Deco



> في العالم, النهائي, العتيقة, الموارد, الفن ديكو

There are loads of hits for "French Art Deco" on the dumps even from 2007, but I couldn't find that exact one there. The main question perhaps is if they ever had an Arabic page.

![](https://web.archive.org/web/20100811000848im_/http://www.neweladserver1.com/images/ad1.jpg)

The recovered JAR shares two diagnostic strings with `advisors.jar` from [globalemergenceadvisorsbkserver.com](globalemergenceadvisorsbkserver-com.md): `No HostHook defined to read from.` and `No HostHook defined to write to.` A separate I/O class matches across 163 JVM instructions after accounting for renamed classes and constant-pool differences. The same class appears in `business.jar` from [baocontact.com](baocontact-com.md) and `speed.jar` from xintravel.net. This makes it a strong hit, though in a different JAR class.

On February 8, 2011, the homepages of [newel-adserver.com](https://web.archive.org/web/20110208032943id_/http://newel-adserver.com/) and [neweladserver1.com](https://web.archive.org/web/20110208032943id_/http://neweladserver1.com/) both used an immediate HTML refresh to send visitors to `www.newel.com`.
```
<meta http-equiv="refresh" content="0; URL=http://www.newel.com">
```

We could not however found a reverse link of `newel.com` using `newel.jar` after some amount of wayback dumping, which is why this remains uncomfirmed as a hit with contact details. But it feels so likely that it will be there somewhere if we just keep searching. The pain!

## ↑ Ancestors (15)

1. [Unconfirmed website with contact details](unconfirmed-website-with-contact-details.md)
2. [Possible HTML information leaks](possible-html-information-leaks.md)
3. [Results](results.md)
4. [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
5. [Central Intelligence Agency](../central-intelligence-agency.md)
6. [American intelligence agency](../american-intelligence-agency.md)
7. [United States Intelligence Community](../united-states-intelligence-community.md)
8. [Intelligence community](../intelligence-community.md)
9. [Secret service](../secret-service.md)
10. [Espionage](../espionage.md)
11. [War](../war.md)
12. [Social science](../social-science.md)
13. [Scientific method](../scientific-method.md)
14. [Science](../science-split.md)
15. [Ciro Santilli's Homepage](../split.md)

## ← Incoming links (3)

- [List of websites](list-of-websites.md)
- [Website with contact details](website-with-contact-details.md)
- [Websites with contact details](../updates/websites-with-contact-details.md)
