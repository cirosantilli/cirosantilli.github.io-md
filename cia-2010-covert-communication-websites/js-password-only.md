# JS password-only

↑ **Parent:** [Codex JavaScript reverse engineering](codex-javascript-reverse-engineering.md)

This is the only type of [JS comms](js-comms.md) which we are able to properly do a usable [comms reconstruction](comms-reconstruction.md) of, because it contains all the client UI code nicely archived. The other types, [JS polling XML](js-polling-xml.md) and [JS polling TXT](js-polling-txt.md) receive their UI from the server, so we will never know how they looked like exactly.

Sample domain in English: [classymotors.net](https://web.archive.org/web/20110106000954/http://classymotors.net/).

Sample domain with an archived login button: [iranfootballsource.com](https://web.archive.org/web/20110202091611/http://iranfootballsource.com/). This is the only domain so far which has an archived login OK button image, here a world cup. We see from this that the button is was intended to be just an image. Other archives so far just show the `img` `alt` fallback value as text, but it is just an archival limitation.

This type of JS comms uses the exact same encryption algorithm as [JAR password-only ](jar-password-only.md), embedded into the JAR itself. Furthermore, it also has the same type of URL path for server endpoints `/cgi-bin/*.cgi`, e.g. `http://www.classymotors.net/cgi-bin/car_rate.cgi`. This strongly suggests a shared origin.

<a id="image-2011-wayback-machine-archive-of-classymotors-net-showing-the-password-prompt"></a>
![](../cia-2010-covert-communication-websites/screenshots/classymotors.net-scroll-down-arrow.jpg)

**[Figure 57](#image-2011-wayback-machine-archive-of-classymotors-net-showing-the-password-prompt). 2011 Wayback Machine archive of classymotors.net showing the password prompt**. The password field is viewable directly on the [Wayback Machine](wayback-machine.md) archive. The field is not present in the HTML but injected into the HTML by the archived JS. The submit button shows as "OK" because of an unarchived image asset. For wesites what are short enough we may see the lost image on [CQ Counter](cq-counter.md), e.g. [wahidfutbol](http://cqcounter.com/whois/www/wahidfutbol.com.html) shows it.

<a id="image-comms-reconstruction-of-classymotors-net-showing-the-messaging-ui"></a>
![](../cia-2010-covert-communication-websites/screenshots/classymotors.net-reconstruction-ui.jpg)

**[Figure 58](#image-comms-reconstruction-of-classymotors-net-showing-the-messaging-ui). Comms reconstruction of classymotors.net showing the messaging UI**. This UI shows up after you submit the correct password. It is is remarkably similar to the [JAR password-only ](jar-password-only.md) UI, except there was no file upload. That would be asking way too much of 2010's JS capabilities!

## ↑ Ancestors (19)

1. [Codex JavaScript reverse engineering](codex-javascript-reverse-engineering.md)
2. [JavaScript reverse engineering](javascript-reverse-engineering.md)
3. [JS comms](js-comms.md)
4. [Comm type](comm-type.md)
5. [Communication mechanism](communication-mechanism.md)
6. [Reverse engineering](reverse-engineering.md)
7. [Methodology](methodology.md)
8. [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
9. [Central Intelligence Agency](../central-intelligence-agency.md)
10. [American intelligence agency](../american-intelligence-agency.md)
11. [United States Intelligence Community](../united-states-intelligence-community.md)
12. [Intelligence community](../intelligence-community.md)
13. [Secret service](../secret-service.md)
14. [Espionage](../espionage.md)
15. [War](../war.md)
16. [Social science](../social-science.md)
17. [Scientific method](../scientific-method.md)
18. [Science](../science-split.md)
19. [Ciro Santilli's Homepage](../split.md)

## ← Incoming links (2)

- [List of websites](list-of-websites.md)
- [Codex-powered comms reconstructions](../updates/codex-powered-comms-reconstructions.md)
