# CIA 2010 covert communication websites

↑ **Parent:** [Central Intelligence Agency](central-intelligence-agency.md)  
🏷️ **Tags:** [Ciro Santilli's data projects](ciro-santilli-s-data-projects.md), [Ciro Santilli's naughty projects](ciro-santilli-s-naughty-projects.md), [Digital preservation](digital-preservation.md), [Open-source intelligence](open-source-intelligence.md)

This article is about [covert agent communication channel (COVCOM)](cutout-espionage.md) websites used by the [CIA](central-intelligence-agency.md) in many countries from the mid 2000s until the early 2010s, when they were uncovered by [counter intelligence](counterintelligence.md) of some of the targeted countries, notably [Iran](iran.md) and [China](china-split.md), circa 2010-2013.

This article uses publicly available information[Except for [Anonymous data source 1](cia-2010-covert-communication-websites/anonymous-data-source-1.md), which was obtained for free by good will of the source, but is not publicly available. However, we did manage to find most domains and IP ranges before that source came up.](cia-2010-covert-communication-websites/anonymous-data-source-1.md) to publicly disclose for the first time a few hundred of what we feel are extremely likely candidate sites of the network. The starting point for this research was the [September 2022 Reuters article "America’s Throwaway Spies"](cia-2010-covert-communication-websites/reuters-article.md) which for the first time gave [nine example websites](cia-2010-covert-communication-websites/the-reuters-websites.md), and their [analyst from Citizenlabs claims to have found 885 websites](https://citizenlab.ca/2022/09/statement-on-the-fatal-flaws-found-in-a-defunct-cia-covert-communications-system/) in total, but did not publicly disclose them. Starting from only the nine disclosed websites, we were then able to find a few hundred websites that share so many similarities with them, i.e. a common [fingerprint](cia-2010-covert-communication-websites/fingerprints.md), that we believe makes them beyond reasonable doubt part of the same network.

If you enjoy this article, consider dropping some [Monero](monero.md) at: **4A1KK4uyLQX7EBgN7uFgUeGt6PPksi91e87xobNq7bT2j4V6LqZHKnkGJTUuCC7TjDNnKpxDd8b9DeNBpSxim8wpSczQvzf** so I can waste it on my [foolish attempts to improve higher education](ourbigbook-com-split.md). Other sponsorship methods: [Section "Sponsor Ciro Santilli's work on OurBigBook.com"](sponsor-split.md).

<img src="CIA_Star_Wars_website_promo.jpg" alt="" height="700">

<a id="image-comms-reconstruction-of-mynepalnews-com-showing-the-messaging-interface-intro"></a>
![](cia-2010-covert-communication-websites/screenshots/mynepalnews.com-reconstruction-ui.jpg)

**[Figure 1](#image-comms-reconstruction-of-mynepalnews-com-showing-the-messaging-interface-intro). Comms reconstruction of mynepalnews.com showing the messaging interface**. We believe this to be a realistic reconstruction of how the [JAR slideshow](cia-2010-covert-communication-websites/jar-slideshow.md) comms interface looked like, based on minimally patched frontend files archived on [Wayback Machine](cia-2010-covert-communication-websites/wayback-machine.md) and a [Codex](codex.md) reconstructed backend server compatible with their frontend requirements.

<a id="image-ciro-s-amazing-research-was-featured-on-the-daily-mail-and-other-publications"></a>
![](CIA_Daily_Mail_article_scrolled_down_to_Ciro_Santilli.jpg)

**[Figure 2](#image-ciro-s-amazing-research-was-featured-on-the-daily-mail-and-other-publications). Ciro's amazing research was featured on the Daily Mail and other publications**. [Source](https://www.dailymail.co.uk/news/article-14752155/CIA-fake-websites-Star-Wars-communicate-spies.html).

<a id="video-how-i-found-a-star-wars-website-made-by-the-cia-by-ciro-santilli"></a>
**[Video 1](#video-how-i-found-a-star-wars-website-made-by-the-cia-by-ciro-santilli). How I found a Star Wars website made by the CIA by Ciro Santilli.** [Source](https://www.youtube.com/watch?v=TFfuzZC5Qpc). Slightly edited VOD of the talk [Aratu Week 2024 Talk by Ciro Santilli: My Best Random Projects](aratu-week-2024-talk-by-ciro-santilli-split.md).

The discovery of these websites by [Iranian](iran.md) and [Chinese](china-split.md) counterintelligence led to the imprisonment and execution of several assets in those countries, and subsequent shutdown of the channel by the CIA when they noticed that things had gone wrong. This is likely a Wikipedia page that talks about the disastrous outcome of the websites being found out: [2010–2012 killing of CIA sources in China](https://en.wikipedia.org/wiki/2010%E2%80%932012_killing_of_CIA_sources_in_China), although it contained no mention of websites before [Ciro Santilli](ciro-santilli-split.md) edited it in.

Of particular interest is that based on their language and content, certain of the websites seem to have [targeted other democracies such as Germany, France, Spain and Brazil](cia-2010-covert-communication-websites/usa-spying-on-its-own-allies.md).

If anyone can find others websites, or has better techniques feel free to contact [Ciro Santilli](ciro-santilli-split.md) at: [Section "How to contact Ciro Santilli"](contact.md). Contributions will be clearly attributed if desired. Some of the techniques used so far have been very heuristic, and that added to the limited amount of data makes it almost certain that some websites have been missed. Broadly speaking, there are two types of contributions that would be possible:
- finding new IP ranges: harder and more exiting, and potentially requires more intelligence
- better [IP to domain name databases](cia-2010-covert-communication-websites/data-sources.md) to [fill in known gaps in existing IP ranges](cia-2010-covert-communication-websites/find-missing-hits-in-ip-ranges.md)

The fact that [citizenlabs reported exactly 885 websites being found](https://citizenlab.ca/2022/09/statement-on-the-fatal-flaws-found-in-a-defunct-cia-covert-communications-system/) makes it feel like they might have found find a better fingerprint which we have not managed to find yet. We have not yet had to pay for our data. If someone wants to donate to the research, some ideas include:
- dump $400 on [WhoisXMLAPI](whoisxmlapi.md) to dump whois history of all known hits and search for other matches. [Small discoveries were made like this in the past](cia-2010-covert-communication-websites/ip-and-dns-metadata.md) and we'd expect a few more to be left. We don't expect huge breakthroughs from this, but at only $400 it is not so bad
- dump a lot more ($15k+? needs confirmation as opaque pricing) on [DomainTools](cia-2010-covert-communication-websites/domaintools.md). We are not certain that they have any superior data since there is no free trial of any kind, but it would be interesting to test the quality of the data they acquired from [Farsight DNSDB](farsight-dnsdb.md) if you are really loaded

Disclaimers:
- the network fell in 2013, followed by fully public disclosures in 2018 and 2022, so we believe that the benefit of giving the public this broader historic understanding outweighs the risks that agents could be found so many years later by sloppy secret services
- [Ciro Santilli](ciro-santilli-split.md)'s political bias is [strongly pro-democracy and anti-dictatorship](ciro-santilli-s-campaign-for-freedom-of-speech-in-china.md), but with a good pinch of skepticism about the morality US foreign policy in the last century

May this article serve as a tribute to those who spent their days making, using, and uncovering these websites under the shadows.

**Table of contents**

- [Background](cia-2010-covert-communication-websites/background.md)
  - [Timeline of public disclosures](cia-2010-covert-communication-websites/timeline-of-public-disclosures.md)
  - [Overview of Ciro Santilli's investigation](cia-2010-covert-communication-websites/overview-of-ciro-santilli-s-investigation.md)
  - [What could the CIA have done better](cia-2010-covert-communication-websites/what-could-the-cia-have-done-better.md)
- [Results](cia-2010-covert-communication-websites/results.md)
  - [Selected screenshots](cia-2010-covert-communication-websites/selected-screenshots.md)
  - [USA spying on its own allies](cia-2010-covert-communication-websites/usa-spying-on-its-own-allies.md)
  - [List of websites](cia-2010-covert-communication-websites/list-of-websites.md)
  - [Possible HTML information leaks](cia-2010-covert-communication-websites/possible-html-information-leaks.md)
    - [Website with contact details](cia-2010-covert-communication-websites/website-with-contact-details.md)
      - [sabiostrategies.com](cia-2010-covert-communication-websites/sabiostrategies-com.md)
        - [Hamlet Yousef](cia-2010-covert-communication-websites/hamlet-yousef.md)
      - [globalemergenceadvisors.com and globalemergenceadvisorsbkserver.com](cia-2010-covert-communication-websites/globalemergenceadvisors-com-and-globalemergenceadvisorsbkserver-com.md)
        - [globalemergenceadvisorsbkserver.com](cia-2010-covert-communication-websites/globalemergenceadvisorsbkserver-com.md)
        - [globalemergenceadvisors.com](cia-2010-covert-communication-websites/globalemergenceadvisors-com.md)
          - [globalemergenceadvisors.com company info](cia-2010-covert-communication-websites/globalemergenceadvisors-com-company-info.md)
            - [Ani Ahn](cia-2010-covert-communication-websites/ani-ahn.md)
      - [geo-strat.net and geo-strat.com](cia-2010-covert-communication-websites/geo-strat-net-and-geo-strat-com.md)
        - [geo-strat.net](cia-2010-covert-communication-websites/geo-strat-net.md)
        - [geo-strat.com](cia-2010-covert-communication-websites/geo-strat-com.md)
          - [geo-strat.com company info](cia-2010-covert-communication-websites/geo-strat-com-company-info.md)
            - [Christopher Michael Hurt](cia-2010-covert-communication-websites/christopher-michael-hurt.md)
    - [Unconfirmed website with contact details](cia-2010-covert-communication-websites/unconfirmed-website-with-contact-details.md)
      - [baocontact.com](cia-2010-covert-communication-websites/baocontact-com.md)
      - [newel-adserver.com and neweladserver1.com](cia-2010-covert-communication-websites/newel-adserver-com-and-neweladserver1-com.md)
    - [mynepalnews.com Webalizer](cia-2010-covert-communication-websites/mynepalnews-com-webalizer.md)
    - [Possible media leaks](cia-2010-covert-communication-websites/possible-media-leaks.md)
- [Methodology](cia-2010-covert-communication-websites/methodology.md)
  - [The Reuters websites](cia-2010-covert-communication-websites/the-reuters-websites.md)
  - [Fingerprints](cia-2010-covert-communication-websites/fingerprints.md)
    - [Split header images](cia-2010-covert-communication-websites/split-header-images.md)
    - [External news feed](cia-2010-covert-communication-websites/external-news-feed.md)
      - [News feed HTML written by an external script](cia-2010-covert-communication-websites/news-feed-html-written-by-an-external-script.md)
        - [Feed2JS](cia-2010-covert-communication-websites/feed2js.md)
        - [RSS-to-JavaScript.com](cia-2010-covert-communication-websites/rss-to-javascript-com.md)
        - [Feedroll](cia-2010-covert-communication-websites/feedroll.md)
        - [RSS2JS](cia-2010-covert-communication-websites/rss2js.md)
      - [News feed entries formatted by the page](cia-2010-covert-communication-websites/news-feed-entries-formatted-by-the-page.md)
        - [FeedDirect](cia-2010-covert-communication-websites/feeddirect.md)
        - [Google Feed API](cia-2010-covert-communication-websites/google-feed-api.md)
      - [News feed iframe](cia-2010-covert-communication-websites/news-feed-iframe.md)
        - [Google NewsShow](cia-2010-covert-communication-websites/google-newsshow.md)
    - [HTML analysis](cia-2010-covert-communication-websites/html-analysis.md)
      - [Binary files](cia-2010-covert-communication-websites/binary-files.md)
      - [HTML title element](cia-2010-covert-communication-websites/html-title-element.md)
      - [Adobe Dreamwaver JS functions](cia-2010-covert-communication-websites/adobe-dreamwaver-js-functions.md)
  - [IP range search](cia-2010-covert-communication-websites/ip-range-search.md)
    - [Hits without nearby IP hits](cia-2010-covert-communication-websites/hits-without-nearby-ip-hits.md)
      - [Possible hits](cia-2010-covert-communication-websites/possible-hits.md)
    - [Hits with nearby IP hits](cia-2010-covert-communication-websites/hits-with-nearby-ip-hits.md)
  - [TODO](cia-2010-covert-communication-websites/todo.md)
    - [Find missing hits in IP ranges](cia-2010-covert-communication-websites/find-missing-hits-in-ip-ranges.md)
    - [How did Alexa find the domains?](cia-2010-covert-communication-websites/how-did-alexa-find-the-domains.md)
    - [Non .com .net TLDs](cia-2010-covert-communication-websites/non-com-net-tlds.md)
      - [Are there .org hits?](cia-2010-covert-communication-websites/are-there-org-hits.md)
  - [Data sources](cia-2010-covert-communication-websites/data-sources.md)
    - [Reuters article](cia-2010-covert-communication-websites/reuters-article.md)
    - [Wayback Machine](cia-2010-covert-communication-websites/wayback-machine.md)
      - [Wayback Machine CDX scanning](cia-2010-covert-communication-websites/wayback-machine-cdx-scanning.md)
        - [Wayback Machine CDX scanning with Tor parallelization](cia-2010-covert-communication-websites/wayback-machine-cdx-scanning-with-tor-parallelization.md)
        - [JS CDX scanning](cia-2010-covert-communication-websites/js-cdx-scanning.md)
      - [Wayback Machine crawl date search](cia-2010-covert-communication-websites/wayback-machine-crawl-date-search.md)
    - [viewdns.info](cia-2010-covert-communication-websites/viewdns-info.md)
    - [DomainTools](cia-2010-covert-communication-websites/domaintools.md)
    - [DNS Census 2013](cia-2010-covert-communication-websites/dns-census-2013.md)
      - [2013 DNS Census virtual host cleanup](cia-2010-covert-communication-websites/2013-dns-census-virtual-host-cleanup.md)
        - [2013 DNS Census virtual host cleanup heuristic keyword searches](cia-2010-covert-communication-websites/2013-dns-census-virtual-host-cleanup-heuristic-keyword-searches.md)
      - [2013 DNS census MX records](cia-2010-covert-communication-websites/2013-dns-census-mx-records.md)
      - [2013 DNS census secureserver.net MX records intersection 2013 DNS Census virtual host cleanup](cia-2010-covert-communication-websites/2013-dns-census-secureserver-net-mx-records-intersection-2013-dns-census-virtual-host-cleanup.md)
      - [2013 DNS census NS records](cia-2010-covert-communication-websites/2013-dns-census-ns-records.md)
      - [2013 DNS census SOA records](cia-2010-covert-communication-websites/2013-dns-census-soa-records.md)
    - [dnshistory.org](cia-2010-covert-communication-websites/dnshistory-org.md)
    - [securitytrails.com](cia-2010-covert-communication-websites/securitytrails-com.md)
    - [Common Crawl](cia-2010-covert-communication-websites/common-crawl.md)
    - [Internet Census 2012](cia-2010-covert-communication-websites/internet-census-2012.md)
      - [2012 Internet Census hostprobes](cia-2010-covert-communication-websites/2012-internet-census-hostprobes.md)
      - [2012 Internet Census icmp\_ping](cia-2010-covert-communication-websites/2012-internet-census-icmp-ping.md)
    - [tb0hdan/domains](cia-2010-covert-communication-websites/tb0hdan-domains.md)
    - [Expired domain trackers](cia-2010-covert-communication-websites/expired-domain-trackers.md)
      - [club.domain.cn](cia-2010-covert-communication-websites/club-domain-cn.md)
    - ["Mass Deface III" pastebin](cia-2010-covert-communication-websites/mass-deface-iii-pastebin.md)
    - [ipinf.ru](cia-2010-covert-communication-websites/ipinf-ru.md)
    - [CQ Counter](cia-2010-covert-communication-websites/cq-counter.md)
    - [CIA 2010 websites dump](cia-2010-covert-communication-websites/cia-2010-websites-dump.md)
    - [Anonymous data source 1](cia-2010-covert-communication-websites/anonymous-data-source-1.md)
  - [Reverse engineering](cia-2010-covert-communication-websites/reverse-engineering.md)
    - [Communication mechanism](cia-2010-covert-communication-websites/communication-mechanism.md)
      - [Comms reconstruction](cia-2010-covert-communication-websites/comms-reconstruction.md)
      - [Comm type](cia-2010-covert-communication-websites/comm-type.md)
        - [CGI comms](cia-2010-covert-communication-websites/cgi-comms.md)
          - [CGI comms variant](cia-2010-covert-communication-websites/cgi-comms-variant.md)
          - [SSL certificate](cia-2010-covert-communication-websites/ssl-certificate.md)
        - [JAR comms](cia-2010-covert-communication-websites/jar-comms.md)
          - [JAR reverse engineering](cia-2010-covert-communication-websites/jar-reverse-engineering.md)
            - [JAR reverse engineering by Codex](cia-2010-covert-communication-websites/jar-reverse-engineering-by-codex.md)
              - [JAR UI type](cia-2010-covert-communication-websites/jar-ui-type.md)
                - [JAR password-only ](cia-2010-covert-communication-websites/jar-password-only.md)
                - [JAR slideshow](cia-2010-covert-communication-websites/jar-slideshow.md)
                - [JAR scrolling](cia-2010-covert-communication-websites/jar-scrolling.md)
                - [JAR weather](cia-2010-covert-communication-websites/jar-weather.md)
                - [JAR bandwidth meter](cia-2010-covert-communication-websites/jar-bandwidth-meter.md)
                - [JAR bandwidth meter no bw.properties](cia-2010-covert-communication-websites/jar-bandwidth-meter-no-bw-properties.md)
                - [JAR content transport](cia-2010-covert-communication-websites/jar-content-transport.md)
                - [JAR JS content transport](cia-2010-covert-communication-websites/jar-js-content-transport.md)
            - [JAR reverse engineering by quat1024](cia-2010-covert-communication-websites/jar-reverse-engineering-by-quat1024.md)
            - [JAR reverse engineering by Ciro](cia-2010-covert-communication-websites/jar-reverse-engineering-by-ciro.md)
        - [JS comms](cia-2010-covert-communication-websites/js-comms.md)
          - [JavaScript reverse engineering](cia-2010-covert-communication-websites/javascript-reverse-engineering.md)
            - [Codex JavaScript reverse engineering](cia-2010-covert-communication-websites/codex-javascript-reverse-engineering.md)
              - [JS password-only](cia-2010-covert-communication-websites/js-password-only.md)
              - [JS polling XML](cia-2010-covert-communication-websites/js-polling-xml.md)
              - [JS polling TXT](cia-2010-covert-communication-websites/js-polling-txt.md)
            - [Human JavaScript reverse engineering](cia-2010-covert-communication-websites/human-javascript-reverse-engineering.md)
            - [JavaScript with SHAs](cia-2010-covert-communication-websites/javascript-with-shas.md)
              - [iraniangoals.com JavaScript reverse engineering](cia-2010-covert-communication-websites/iraniangoals-com-javascript-reverse-engineering.md)
            - [feedsdemexicoyelmundo.com JavaScript reverse engineering](cia-2010-covert-communication-websites/feedsdemexicoyelmundo-com-javascript-reverse-engineering.md)
        - [SWF comms](cia-2010-covert-communication-websites/swf-comms.md)
  - [Google searches for known domains and IPs](cia-2010-covert-communication-websites/google-searches-for-known-domains-and-ips.md)
  - [Breakthroughs](cia-2010-covert-communication-websites/breakthroughs.md)
    - [Non Reuters ranges](cia-2010-covert-communication-websites/non-reuters-ranges.md)
      - [secure subdomain search on 2013 DNS Census](cia-2010-covert-communication-websites/secure-subdomain-search-on-2013-dns-census.md)
    - [Oleg Shakirov's findings](cia-2010-covert-communication-websites/oleg-shakirov-s-findings.md)
      - [Searching for Carson](cia-2010-covert-communication-websites/searching-for-carson.md)
  - [Work log](cia-2010-covert-communication-websites/work-log.md)
    - [Wakatime redirects](cia-2010-covert-communication-websites/wakatime-redirects.md)
    - [IP and DNS metadata](cia-2010-covert-communication-websites/ip-and-dns-metadata.md)
      - [iraniangoals.com](cia-2010-covert-communication-websites/iraniangoals-com.md)
      - [iraniangoalkicks.com](cia-2010-covert-communication-websites/iraniangoalkicks-com.md)
      - [activegaminginfo.com](cia-2010-covert-communication-websites/activegaminginfo-com.md)
      - [feedsdemexicoyelmundo.com](cia-2010-covert-communication-websites/feedsdemexicoyelmundo-com.md)
      - [noticiasmusica.net](cia-2010-covert-communication-websites/noticiasmusica-net.md)
      - [atomworldnews.com](cia-2010-covert-communication-websites/atomworldnews-com.md)
      - [iranfootballsource.com](cia-2010-covert-communication-websites/iranfootballsource-com.md)
- [Backlinks](cia-2010-covert-communication-websites/backlinks.md)
  - [The CIA Secretly Ran a Star Wars Fan Site by Joseph Cox](cia-2010-covert-communication-websites/the-cia-secretly-ran-a-star-wars-fan-site-by-joseph-cox.md)

## 🏷️ Tagged (3)

- [Starwarsweb.net](starwarsweb-net.md)
- [44 new CIA websites](updates/44-new-cia-websites.md)
- [60 new CIA website screenshots discovered on CQ Counter](updates/60-new-cia-website-screenshots-discovered-on-cq-counter.md)

## ↑ Ancestors (11)

1. [Central Intelligence Agency](central-intelligence-agency.md)
2. [American intelligence agency](american-intelligence-agency.md)
3. [United States Intelligence Community](united-states-intelligence-community.md)
4. [Intelligence community](intelligence-community.md)
5. [Secret service](secret-service.md)
6. [Espionage](espionage.md)
7. [War](war.md)
8. [Social science](social-science.md)
9. [Scientific method](scientific-method.md)
10. [Science](science-split.md)
11. [Ciro Santilli's Homepage](split.md)

## ← Incoming links (18)

- [Ciro Santilli's Homepage](split.md)
- [The best articles by Ciro Santilli](articles-split.md)
- [Boitatech](boitatech.md)
- [CIA usage of Domains by Proxy](cia-usage-of-domains-by-proxy.md)
- [Directorate of Digital Innovation (CIA)](directorate-of-digital-innovation-cia.md)
- [Jerry Chun Shing Lee](jerry-chun-shing-lee.md)
- [Reactions to cirosantilli.com](reactions-to-cirosantilli-com.md)
- [Reactions to cirosantilli.com's design](reactions-to-cirosantilli-com-s-design.md)
- [Sources and methods](sources-and-methods.md)
- [Anonymity of the donation](sponsor/1000-monero-donation/anonymity-of-the-donation.md)
- [44 new CIA websites](updates/44-new-cia-websites.md)
- [60 new CIA website screenshots discovered on CQ Counter](updates/60-new-cia-website-screenshots-discovered-on-cq-counter.md)
- [Backing up CIA website archives for research and posterity](updates/backing-up-cia-website-archives-for-research-and-posterity.md)
- [CIA 2010 websites video](updates/cia-2010-websites-video.md)
- [Getting a list of all currencies from Wikidata with SPARQL](updates/getting-a-list-of-all-currencies-from-wikidata-with-sparql.md)
- [Link to CIA website autism-news.org found on Wikipedia from back in 2011](updates/link-to-cia-website-autism-news-org-found-on-wikipedia-from-back-in-2011.md)
- [Post OurBigBook job search round 2025](updates/post-ourbigbook-job-search-round-2025.md)
- [viewdns.info](viewdns-info.md)
