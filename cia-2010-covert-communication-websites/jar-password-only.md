# JAR password-only 

↑ **Parent:** [JAR UI type](jar-ui-type.md)

This UI style contains just a password box, no username, suggesting each domain was intended for a single agent at a time.

Sample domain: [europeannewsflash.com](https://web.archive.org/web/20110201191814/http://europeannewsflash.com/).

Reverse engineered code: [https://github.com/cirosantilli/media/blob/master/cia-2010-covert-communication-websites/comms-reverse/jar/password-only](https://github.com/cirosantilli/media/blob/master/cia-2010-covert-communication-websites/comms-reverse/jar/password-only)

We have noticed that we don't know the [IP range](hits-with-nearby-ip-hits.md) for most websites which use this UI style are, suggesting that they are possibly older and predate a massive later IP range rollout.

The server endpoint for this type of comms is `/cgi-bin/*.cgi`, e.g. `http://www.europeannewsflash.com/cgi-bin/home.cgi`, except for `technologypresstoday.com` which uses `/cgi/technology.cgi`.

Client code contains it's own litle [RSA public key cryptography](../rsa-cryptosystem.md) implementation. It uses it to establish a shared key, and encrypts further communication with [AES](../advanced-encryption-standard.md). The exact same algorithm is used for [JS comms](js-comms.md), suggesting a shared design.

<a id="image-2011-wayback-machine-archive-of-europeannewsflash-com-on-chromium-156-with-cheerpj-enabled-and-login-prompt-highlighted"></a>
![](../cia-2010-covert-communication-websites/screenshots/europeannewsflash.com-chromium-156-cheerpj-arrow.jpg)

**[Figure 49](#image-2011-wayback-machine-archive-of-europeannewsflash-com-on-chromium-156-with-cheerpj-enabled-and-login-prompt-highlighted). 2011 Wayback Machine archive of europeannewsflash.com on Chromium 156 with CheerpJ enabled and login prompt highlighted**. With [CheerpJ](../cheerpj.md) extension it is possible to see the password field directly on the [Wayback Machine](wayback-machine.md) without the need for the server reconstruction. The MSN Web Search going out of bounds is just some incompatibility between old web and Chromium 156. [Firefox](../firefox.md) 158 shows it better. But the CherrpJ extension is not available on Firefox.

<a id="image-comms-reconstruction-of-europeannewsflash-com-showing-the-messaging-interface"></a>
![](../cia-2010-covert-communication-websites/screenshots/europeannewsflash.com-reconstruction-comms.jpg)

**[Figure 50](#image-comms-reconstruction-of-europeannewsflash-com-showing-the-messaging-interface). Comms reconstruction of europeannewsflash.com showing the messaging interface**. Actually opening up the comms interface requires of course the server to reply, so this is only possible in reconstruction.

There was no live refresh, you'd need to refresh the page and re-login to see your handler messages.

---

<a id="image-comms-reconstruction-of-europeannewsflash-com-showing-the-file-selector-ui"></a>
![](../cia-2010-covert-communication-websites/screenshots/europeannewsflash.com-reconstruction-browse.jpg)

**[Figure 51](#image-comms-reconstruction-of-europeannewsflash-com-showing-the-file-selector-ui). Comms reconstruction of europeannewsflash.com showing the file selector UI**. Nice feature! Very handy to upload those top secret PDFs back to the [CIA](../central-intelligence-agency.md). Note that in our [comms reconstruction](comms-reconstruction.md), file upload only works if you run [CheerpJ](../cheerpj.md) as the browser extension, `--cheerpj` injection does not work well for it.

<a id="image-comms-reconstruction-of-europeannewsflash-com-showing-the-upload-complete-message"></a>
![](../cia-2010-covert-communication-websites/screenshots/europeannewsflash.com-reconstruction-upload-complete.jpg)

**[Figure 52](#image-comms-reconstruction-of-europeannewsflash-com-showing-the-upload-complete-message). Comms reconstruction of europeannewsflash.com showing the "Upload complete" message**. This message shows up after you finish either sending a message or making a file upload.

<a id="image-comms-reconstruction-of-europeannewsflash-com-showing-the-bad-login-refresh-the-page-to-try-again-message"></a>
![](../cia-2010-covert-communication-websites/screenshots/europeannewsflash.com-reconstruction-bad-password.jpg)

**[Figure 53](#image-comms-reconstruction-of-europeannewsflash-com-showing-the-bad-login-refresh-the-page-to-try-again-message). Comms reconstruction of europeannewsflash.com showing the "Bad login. Refresh the page to try again" message**. This message shows if your stupid asset puts the wrong password in the password box.

## ↑ Ancestors (20)

1. [JAR UI type](jar-ui-type.md)
2. [JAR reverse engineering by Codex](jar-reverse-engineering-by-codex.md)
3. [JAR reverse engineering](jar-reverse-engineering.md)
4. [JAR comms](jar-comms.md)
5. [Comm type](comm-type.md)
6. [Communication mechanism](communication-mechanism.md)
7. [Reverse engineering](reverse-engineering.md)
8. [Methodology](methodology.md)
9. [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
10. [Central Intelligence Agency](../central-intelligence-agency.md)
11. [American intelligence agency](../american-intelligence-agency.md)
12. [United States Intelligence Community](../united-states-intelligence-community.md)
13. [Intelligence community](../intelligence-community.md)
14. [Secret service](../secret-service.md)
15. [Espionage](../espionage.md)
16. [War](../war.md)
17. [Social science](../social-science.md)
18. [Scientific method](../scientific-method.md)
19. [Science](../science-split.md)
20. [Ciro Santilli's Homepage](../split.md)

## ← Incoming links (5)

- [JAR slideshow](jar-slideshow.md)
- [JS password-only](js-password-only.md)
- [List of websites](list-of-websites.md)
- [Work log](work-log.md)
- [Codex-powered comms reconstructions](../updates/codex-powered-comms-reconstructions.md)
