# Data sources

↑ **Parent:** [Methodology](methodology.md)

This is a dark art, and many of the sources are shady as fuck! We often have no idea of their methodology. Also no source is fully complete. We just piece up as best we can.

In order to explore IPs in known IP ranges, what we need are good [DNS databases](../dns-database.md).

- [https://www.zone-h.org/archive/ip=208.76.80.93/page=11?hz=1](https://www.zone-h.org/archive/ip=208.76.80.93/page=11?hz=1) mentions `newsupdatesite.com` and mentions "defacement", the ["Mass Deface III" pastebin](mass-deface-iii-pastebin.md) comes to mind. No other nearby hits on quick inspection.

Pointed out by ChatGPT
- [https://new.circl.lu/services/passive-dns/](https://new.circl.lu/services/passive-dns/): 2011 onwards, vetting. By Luxembourg government. Sent them an email November 2026 to request access explaining this project. They gave access on the same day! But unfortunately does not seem to have much data of interest to us:
  ```
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/circl.lu'
  {"rrtype": "A", "rrname": "185.194.93.63", "rdata": "circl.lu", "count": 671, "time_first": 1790946729, "time_last": 1794583744, "origin": "https://www.circl.lu/pdns/"}
  {"rrtype": "A", "rrname": "185.194.93.14", "rdata": "circl.lu", "count": 8617, "time_first": 1696798385, "time_last": 1790942704, "origin": "https://www.circl.lu/pdns/"}
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/185.194.93.63'
  {"rrtype": "A", "rrname": "185.194.93.63", "rdata": "circl.lu", "count": 671, "time_first": 1790946729, "time_last": 1794583744, "origin": "https://www.circl.lu/pdns/"}
  {"rrtype": "A", "rrname": "185.194.93.63", "rdata": "cfss1.circl.lu", "count": 16691, "time_first": 1764769208, "time_last": 1794583268, "origin": "https://www.circl.lu/pdns/"}
  {"rrtype": "A", "rrname": "185.194.93.63", "rdata": "pgp-servers.net", "count": 3, "time_first": 1786068163, "time_last": 1786800848, "origin": "https://www.circl.lu/pdns/"}
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/activegaminginfo.com'
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/feedsdemexicoyelmundo.com'
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/noticiasmusica.net'
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/arabicnewsource.com'
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/pakcricketgrd.com'~/bak/git/notes-private
  $ curl -u $TOKEN -H 'dribble-filter-rrtype: A' -H 'dribble-disable-active-query: 1' 'https://www.circl.lu/pdns/query/noticiassofisticadas.com'
  ```

  They do reverse IP.
- [https://www.ptrarchive.com.about.ag/index.html](https://www.ptrarchive.com.about.ag/index.html): 2008 onwards, server broken, unclear if they would have data. Pinged R. Scott Perry by email November 2026.
- [https://dnslytics.com/hosting-history](https://dnslytics.com/hosting-history). March 2012 onwards, zone files starting November 2014. The Hosting History Tool requires a premium subscription. €29 EUR month pass gives 100 search queries/page views a day.

**Table of contents**

- [Reuters article](reuters-article.md)
- [Wayback Machine](wayback-machine.md)
  - [Wayback Machine CDX scanning](wayback-machine-cdx-scanning.md)
    - [Wayback Machine CDX scanning with Tor parallelization](wayback-machine-cdx-scanning-with-tor-parallelization.md)
    - [JS CDX scanning](js-cdx-scanning.md)
  - [Wayback Machine crawl date search](wayback-machine-crawl-date-search.md)
- [viewdns.info](viewdns-info.md)
- [DomainTools](domaintools.md)
- [DNS Census 2013](dns-census-2013.md)
  - [2013 DNS Census virtual host cleanup](2013-dns-census-virtual-host-cleanup.md)
    - [2013 DNS Census virtual host cleanup heuristic keyword searches](2013-dns-census-virtual-host-cleanup-heuristic-keyword-searches.md)
  - [2013 DNS census MX records](2013-dns-census-mx-records.md)
  - [2013 DNS census secureserver.net MX records intersection 2013 DNS Census virtual host cleanup](2013-dns-census-secureserver-net-mx-records-intersection-2013-dns-census-virtual-host-cleanup.md)
  - [2013 DNS census NS records](2013-dns-census-ns-records.md)
  - [2013 DNS census SOA records](2013-dns-census-soa-records.md)
- [dnshistory.org](dnshistory-org.md)
- [securitytrails.com](securitytrails-com.md)
- [Common Crawl](common-crawl.md)
- [Internet Census 2012](internet-census-2012.md)
  - [2012 Internet Census hostprobes](2012-internet-census-hostprobes.md)
  - [2012 Internet Census icmp\_ping](2012-internet-census-icmp-ping.md)
- [tb0hdan/domains](tb0hdan-domains.md)
- [Expired domain trackers](expired-domain-trackers.md)
  - [club.domain.cn](club-domain-cn.md)
- ["Mass Deface III" pastebin](mass-deface-iii-pastebin.md)
- [ipinf.ru](ipinf-ru.md)
- [CQ Counter](cq-counter.md)
- [CIA 2010 websites dump](cia-2010-websites-dump.md)
- [Anonymous data source 1](anonymous-data-source-1.md)

## ↑ Ancestors (13)

1. [Methodology](methodology.md)
2. [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
3. [Central Intelligence Agency](../central-intelligence-agency.md)
4. [American intelligence agency](../american-intelligence-agency.md)
5. [United States Intelligence Community](../united-states-intelligence-community.md)
6. [Intelligence community](../intelligence-community.md)
7. [Secret service](../secret-service.md)
8. [Espionage](../espionage.md)
9. [War](../war.md)
10. [Social science](../social-science.md)
11. [Scientific method](../scientific-method.md)
12. [Science](../science-split.md)
13. [Ciro Santilli's Homepage](../split.md)

## ← Incoming links (1)

- [CIA 2010 covert communication websites](../cia-2010-covert-communication-websites-split.md)
