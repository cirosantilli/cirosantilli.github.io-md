<h1 id="feedsdemexicoyelmundo-com-javascript-reverse-engineering">feedsdemexicoyelmundo.com JavaScript reverse engineering</h1>

↑ **Parent:** [JavaScript reverse engineering](javascript-reverse-engineering.md)

The [JavaScript](../javascript.md) of each website appears to be quite small and similarly sized. They are all minimized, but have reordered things around a bit.

For example consider: [https://web.archive.org/web/20110202190932/http://feedsdemexicoyelmundo.com/mundo.js](https://web.archive.org/web/20110202190932/http://feedsdemexicoyelmundo.com/mundo.js)

First we have to know that the [Wayback Machine](wayback-machine.md) adds some stuff before and after the original code. The actual code there starts at:
```
ap={fg:['MSXML2.XMLHTTP
```
and ends in:
```
ck++;};return fu;};
```

We can use a [JavaScript](../javascript.md) beautifier such as [https://beautifier.io/](https://beautifier.io/) to be abe to better read the code.

It is worth noting that there's a lot of `<script>` tags inline as well, which seem to matter.

Further analysis would be needed.

## ↑ Ancestors (18)

1. [JavaScript reverse engineering](javascript-reverse-engineering.md)
2. [JS comms](js-comms.md)
3. [Comm type](comm-type.md)
4. [Communication mechanism](communication-mechanism.md)
5. [Reverse engineering](reverse-engineering.md)
6. [Methodology](methodology.md)
7. [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
8. [Central Intelligence Agency](../central-intelligence-agency.md)
9. [American intelligence agency](../american-intelligence-agency.md)
10. [United States Intelligence Community](../united-states-intelligence-community.md)
11. [Intelligence community](../intelligence-community.md)
12. [Secret service](../secret-service.md)
13. [Espionage](../espionage.md)
14. [War](../war.md)
15. [Social science](../social-science.md)
16. [Scientific method](../scientific-method.md)
17. [Science](../science-split.md)
18. [Ciro Santilli's Homepage](../split.md)
