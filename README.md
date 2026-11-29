# Useful OSINT Websites You Can Use

**A curated list of 63 free OSINT websites you can use right away: no account, no sign-up, no install.** Open the link, type in a domain, URL or email address, and get results.

Most OSINT lists are huge, but many of the tools on them now sit behind a login wall, have become paid products, or have quietly shut down. This list keeps only the web tools that still work for an anonymous visitor in an ordinary browser.

## What's inside

| Category | Tools | What you can do |
|---|---|---|
| [Username](#username) | 5 | Check whether a username is taken across many platforms, search threat-actor usernames |
| [Email Address](#email-address) | 6 | Find email addresses for a domain, check data breaches and infostealer exposure, spot disposable email domains, test mail servers |
| [Domain Name](#domain-name) | 31 | WHOIS, DNS, subdomains, SSL certificates, site reputation and malware scans, tech stack, traffic stats, short-link expanding |
| [IP & MAC Address](#ip--mac-address) | 3 | IP geolocation, exposed hosts and scans of how a site loads |
| [Images / Videos / Docs](#images--videos--docs) | 1 | Reverse face search |
| [Search Engines](#search-engines) | 3 | Advanced Google searches, dorks and copied-content checks |
| [Archives](#archives) | 6 | View old versions of a website or save a page as PDF |
| [Language Translation](#language-translation) | 2 | Translate a foreign-language page in one step |
| [Malicious File Analysis](#malicious-file-analysis) | 4 | Scan a suspicious file or URL with dozens of antivirus engines |
| [Cyber Threat Intelligence](#cyber-threat-intelligence) | 2 | Look up known phishing sites |

## How this list was made

1. **Source.** Every tool comes from [OSINT Framework](https://osintframework.com/) (data from [`lockfale/OSINT-Framework`](https://github.com/lockfale/OSINT-Framework), retrieved on 2026-11-29). It lists 1,170 tools.
2. **Filter.** Only tools that take a **website, domain or URL** as input were kept. Then tools that the framework itself marks as needing registration, a local install, an invitation or payment, or as being down were removed. That left 103 tools.
3. **Live test.** On **November 29, 2026**, each of the 103 sites was opened in a real browser (Playwright). Where possible, a test lookup (for example `example.com`) was submitted to confirm that results come back without logging in. A few sites that block automated browsers were checked by hand.
4. **Cleanup.** Sites that asked for a login or payment, had shut down, redirected to scam pages, or gave unclear results were removed. **53 tools passed.**
5. **Additions.** 10 more tools were added on request later (marked "Added on request" in the table). Some of them block automated browsers, so they were not all tested the same way.

## Before you start

- **Limits:** *Freemium* tools work without an account, but they may have daily limits or show a CAPTCHA.
- **Cloudflare checks:** Testing was done from a data-center IP. A site that showed a "verify you are human" page during testing usually opens normally in your own browser.
- **Things change:** Websites change hands, add paywalls or shut down. The test date is listed above; if a tool stops working, please open an issue.
- **Stay safe:** Never click the phishing links listed in the threat-intelligence tools, and don't download sample files from the sandbox sites. Use an up-to-date browser with an ad blocker.
- **Use it responsibly:** Only investigate targets you are allowed to investigate, and follow the laws where you live and each site's terms of service.

## The list

### Username

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [Namechk](https://namechk.com/) | Username Search Engines | Username or domain name | Asks for a CAPTCHA, no login |
| 2 | [NameCheckup](https://namecheckup.com/) | Username Search Engines | Username or domain name | Results list returned |
| 3 | [Instant Username](https://instantusername.com/?q=) | Username Search Engines | Username | Added on request; blocked the automated test browser, works without login in a normal browser |
| 4 | [WhatsMyName](https://whatsmyname.app/) | Username Search Engines | Username | Added on request; blocked the automated test browser, works without login in a normal browser |
| 5 | [Threat Actor Usernames](https://threatactorusernames.com/?q=) | Specific Sites | Username | Search for "admin" returned matches on 12 sources |

### Email Address

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [Skymem](https://www.skymem.info/) | Email Search | Domain name or person name + domain | Checked by hand, works without login |
| 2 | [Disposable Emails Registry](https://disposable-emails.github.io/) | Email Verification | Domain name or bulk list download | Static list and search box |
| 3 | [Hudson Rock](https://www.hudsonrock.com/threat-intelligence-cybercrime-tools) | Breach Data | Email address, domain, username, or IP | tesla.com query returned results |
| 4 | [MxToolbox](https://mxtoolbox.com/) | Mail Blacklists | Domain name or email address | MX lookup returned results |
| 5 | [Have I Been Pwned](https://haveibeenpwned.com/) | Breach Data | Email address | Added on request; blocked the automated test browser, works without login in a normal browser |
| 6 | [BreachDirectory](https://breachdirectory.org/) | Breach Data | Email address, username or domain | Added on request; blocked the automated test browser, works without login in a normal browser; may show a CAPTCHA |

### Domain Name

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [Domain Dossier](https://centralops.net/co/DomainDossier.aspx) | Whois Records | Domain name or IP address | Checked by hand, works without login |
| 2 | [SWITCH Internet Domains Whois (.ch)](https://www.nic.ch/whois/) | Whois Records | .ch or .li domain name | Lookup page works without login |
| 3 | [Website Informer](https://website.informer.com/) | Whois Records | Domain name or URL | example.com report returned |
| 4 | [Who.is](https://who.is/) | Whois Records | Domain name or IP address | example.com whois result returned |
| 5 | [ViewDNS.info](https://viewdns.info/) | Whois Records | Domain, IP, registrant, nameserver | Checked by hand, works without login |
| 6 | [Daily DNS Changes](https://dailychanges.domaintools.com/) | Whois Records | Domain name | Reports visible without login |
| 7 | [Google Subdomains (D)](https://www.google.com/?gws_rd=ssl#q=site:%3Cdomain.com%3E) | Subdomains | Domain (`site:domain.com`) | Google search without login |
| 8 | [Online Nikto scanner](https://nikto.online/) | Discovery | URLs | Public scan started |
| 9 | [BuiltWith](https://builtwith.com/) | Discovery | Domain or URL | example.com technology profile returned |
| 10 | [crt.sh - Certificate Search](https://crt.sh/?) | Certificate Search | Domain name (with or without wildcard) | Search page opens without login |
| 11 | [CertKit - Certificate Transparency Log Search](https://www.certkit.io/tools/ct-logs/) | Certificate Search | Domain name | 36 certificates listed for example.com (up to 100 results) |
| 12 | [Mnemonic](https://passivedns.mnemonic.no/) | PassiveDNS | Domain or IP address | Checked by hand, works without login |
| 13 | [DNS Dumpster](https://dnsdumpster.com/) | PassiveDNS | Domain name | No login (membership optional), may show a CAPTCHA |
| 14 | [UrlQuery.net](https://urlquery.net/) | Reputation | URL or webpage | Scan was queued |
| 15 | [URL Void](https://www.urlvoid.com/) | Reputation | Website URL | example.com scan result returned |
| 16 | [Trend Micro Site Safety Center](https://global.sitesafety.trendmicro.com/) | Reputation | Website URL | Returned a URL safety rating |
| 17 | [Sucuri SiteCheck](https://sitecheck.sucuri.net/) | Reputation | Website URL | example.com scan result returned |
| 18 | [BlueCoat WebPulse](https://sitereview.bluecoat.com/sitereview.jsp) | Reputation | Website URL | Asks for a CAPTCHA, no login |
| 19 | [Zscaler Zulu URL Risk Analyzer](https://zulu.zscaler.com/) | Reputation | Website URL | Generated a report |
| 20 | [Webroot BrightCloud URL/IP Lookup](https://www.brightcloud.com/tools/url-ip-lookup.php) | Reputation | URL or IP address | Checked by hand, works without login |
| 21 | [scumware.org](https://www.scumware.org/) | Domain Blacklists | Domain or URL | No login, some resources need CAPTCHA credits |
| 22 | [Ewhois](https://www.ewhois.com/) | Analytics | Domain | Results table returned |
| 23 | [StatsCrop](https://www.statscrop.com/) | Analytics | Domain | example.com report returned |
| 24 | [ClearWebStats.com](https://www.clearwebstats.com/) | Analytics | Domain | Site statistics returned |
| 25 | [Google Trends](https://trends.google.com/trends/) | Social Analysis | Keywords or domains | No login |
| 26 | [DNSSEC Analyzer](https://dnssec-analyzer.verisignlabs.com/) | DNSSEC | Domain names | Analysis result returned |
| 27 | [DNSViz](https://dnsviz.net/) | DNSSEC | Domain name | Analysis page returned |
| 28 | [Zone-H.org](https://zone-h.org/archive) | Vulnerabilities › Disclosure Sites | Search terms or domains | Archive/search without login |
| 29 | [Windows Defender Security Intelligence (WDSI)](https://www.microsoft.com/en-us/wdsi) | Report Malicious Sites | URLs | Sign-in is optional when submitting ("Skip") |
| 30 | [Google Safe Browsing](https://safebrowsing.google.com/) | Report Malicious Sites | URLs | Lookup without login via the Transparency Report |
| 31 | [Unshorten.It](https://unshorten.it/) | URL Expanders | Shortened URL | Short link expanded, destination and safety rating shown |

### IP & MAC Address

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [utrace](https://en.utrace.de/) | Geolocation | IP or hostname | IP/location result returned |
| 2 | [urlscan.io](https://urlscan.io/search/#*) | Host / Port Discovery | URL or domain | Domain page opens without login (searching beyond 30 days needs an account) |
| 3 | [Criminal IP](https://search.criminalip.io/) | Host / Port Discovery | IP address, domain or URL | Added on request; search page loads, but some searches may ask you to sign in |

### Images / Videos / Docs

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [FaceCheck.ID](https://facecheck.id/) | Face Search | Photo of a face | Added on request; search works without login, but seeing the source links needs paid credits |

### Search Engines

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [Google Advanced Search](https://www.google.com/advanced_search) | General Search | Search form (domain, file type, date, language) | No login |
| 2 | [Copyscape Plagiarism Checker](https://www.copyscape.com/) | Academic / Publication Search | URL or pasted text | No login, but limited to a few free scans per site |
| 3 | [dorksearch.com](https://www.dorksearch.com/) | Search Tools | Target domain, keywords, dork parameters | Search works |

### Archives

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [Archive.is](https://archive.is/) | Web | URL | Checked by hand, works without login |
| 2 | [Cached View](https://cachedview.com/) | Web | URL | Form works (uses the Wayback Machine) |
| 3 | [Common Crawl](https://commoncrawl.org/) | Web | URL or domain | Index.commoncrawl.org works without login |
| 4 | [Internet Archive: Wayback Machine](https://web.archive.org/) | Web | URL or domain | Checked by hand, works without login |
| 5 | [PDF My URL](https://pdfmyurl.com/) | Web | URL | PDF conversion done (watermarked) |
| 6 | [Web Archive-RU](https://web-arhive.ru/) | Web | URL or keyword | Archived copies listed |

### Language Translation

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [Bing Translate](https://translator.bing.com/) | Text | Text or website URL | No login |
| 2 | [Google Translate](https://translate.google.com/) | Text | Text, document or website URL | No login |

### Malicious File Analysis

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [OPSWAT Meta Defender](https://metadefender.opswat.com/#!/) | Hosted Automated Analysis | Files (all types), URLs | 30 free file/URL scans without login |
| 2 | [MetaDefender](https://metadefender.opswat.com/) | Hosted Automated Analysis | Files, URLs, streams | 30 free file/URL scans without login |
| 3 | [VirusTotal](https://www.virustotal.com/gui/home/upload) | Hosted Automated Analysis | File, URL, domain, IP or hash | example.com URL scan opened a report without login |
| 4 | [Hybrid Analysis](https://hybrid-analysis.com/?lang=en) | Hosted Automated Analysis | File, URL or hash | Added on request; public reports open without login, but advanced search needs a vetted account |

### Cyber Threat Intelligence

| # | Tool | Subcategory | Input | Test result |
|---|---|---|---|---|
| 1 | [PhishTank](https://www.phishtank.com/) | Phishing | Suspicious URL | Search without login, submitting a phish needs registration |
| 2 | [PhishStats](https://phishstats.info/) | Phishing | Domain, IP, or keyword | Search without login |


