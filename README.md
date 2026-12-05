# Introduction

## 🌱 What is NextDNS Config Reborn?

NextDNS Config Reborn is an actively maintained, curated continuation of [Yokoffing's original NextDNS configuration guide](https://github.com/yokoffing/NextDNS-Config).

It builds upon the original guide while updating its recommendations and removing outdated, redundant, and unnecessary content.

## ✨ What makes it different?

- Removes deprecated and discontinued NextDNS options.
- Incorporates newly available features and configuration options.
- Updates recommendations to reflect the current NextDNS dashboard.
- Removes unnecessary mentions, promotional content, and referral links.
- Keeps the guide focused on practical configuration advice rather than promotion.
- Remains actively maintained and open to improvements based on useful community feedback.

In short, it's a streamlined and updated version of Yokoffing's guide, retaining its useful recommendations while making the configuration process clearer.

## 🎯 Who is it for?

The original Yokoffing guide remains a valuable resource, but some outdated options and unnecessary content can make it confusing for beginners configuring NextDNS from scratch.

NextDNS Config Reborn aims to make that process easier by providing an updated, more focused reference for newcomers. Existing NextDNS users can also use it to review their configurations and explore available options.

The guide is open for everyone to use, adapt, and provide feedback on.

## ⚖️ License

NextDNS Config Reborn is distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

This project is a modified continuation of [Yokoffing's original NextDNS configuration guide](https://github.com/yokoffing/NextDNS-Config). Original attribution is retained, and modifications are made to update and improve the guide.

See the [LICENSE](LICENSE) file for the complete license terms.

---

1. **Avoid overblocking.** Favor the [law of diminishing returns](https://en.wikipedia.org/wiki/Diminishing_returns): use reputable, well-maintained [blocklists](https://github.com/yokoffing/NextDNS-Config#blocklists-1), avoid stacking overlapping filters, and allow most [top-level domains (TLDs)](https://github.com/yokoffing/NextDNS-Config#block-top-level-domains-tlds-1-2-3-4-5-) unless you have a specific reason to block them.

2. **Prioritize everyday usability.** Keep the configuration practical for non-technical users, with as few exceptions or manual interventions as possible. Any necessary trade-offs are explained throughout this guide.

---

## Create your account

Sign up for NextDNS [here](https://my.nextdns.io/signup).

---

# Security :shield:

NextDNS Security features block domains associated with malware, phishing, and other online threats, helping protect devices from malicious destinations.

## Threat Intelligence Feeds

NextDNS combines threat-intelligence sources to block domains associated with malware, phishing, and command-and-control infrastructure. The dashboard describes these feeds as being updated in real time.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Use Threat Intelligence Feeds

**Why enabled:** Provides broad protection against known malicious domains using continuously updated threat-intelligence sources.

## AI-Driven Threat Detection

NextDNS uses a proprietary AI engine to analyze DNS activity and identify suspicious domains. Its detection signals include typosquatting, combosquatting, IDN homographs, DGA domains, brand impersonation, credential harvesting, malware delivery, and decoy websites.

Protections for typosquatting, combosquatting, IDN homographs, and related deceptive-domain techniques are now incorporated into this feature rather than exposed as separate toggles.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Enable AI-Driven Threat Detection

**Why enabled:** Complements threat-intelligence feeds by identifying suspicious domains and emerging threats that may not yet appear in established blocklists.

## Google Safe Browsing

NextDNS can use Google Safe Browsing to block malicious and phishing domains. The dashboard describes it as checking URLs against Google's Safe Browsing technology.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Enable Google Safe Browsing

**Why disabled:** Google Safe Browsing is primarily designed for URL-level checks in browsers and applications. DNS filtering generally operates at the domain level, limiting access to the full URL. Its protection also overlaps with NextDNS's built-in threat-intelligence feeds and AI-driven detection.

## Newly Registered Domains

Blocks domains registered less than 30 days ago. Newly registered domains are sometimes used in malicious campaigns, but legitimate new websites can also be affected.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Newly Registered Domains

**Why disabled:** May block legitimate websites that have only recently been registered.

## Newly Active Domains

Blocks domains that have only recently started being accessed or have historically had little activity. This can help catch newly activated malicious infrastructure before it develops an established reputation.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Newly Active Domains

**Why disabled:** May affect legitimate domains with little historical activity.

## Algorithmically Generated Domains

Blocks domains with patterns commonly associated with domain-generation algorithms (DGAs), such as random-looking character strings, word combinations, or numbered sequences. Malware may use these domains to rotate its infrastructure and evade detection.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Algorithmically Generated Domains

**Why disabled:** May occasionally flag legitimate domains with similar patterns.

## Free Hosting Domains

Blocks domains hosted on free web-hosting services. These platforms can be abused to distribute phishing pages and malware, although they also host legitimate websites.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Free Hosting Domains

**Why disabled:** May interfere with legitimate websites hosted on free platforms.

## Dynamic DNS Hostnames

Blocks hostnames provided by dynamic DNS services. These services allow a hostname to follow a changing IP address and can be abused by attackers, but they also have legitimate uses.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Dynamic DNS Hostnames

**Why disabled:** May disrupt legitimate services that rely on dynamic DNS.

## Tunneling Endpoints

Blocks endpoints associated with tunneling services, including tools that can route traffic through infrastructure such as ngrok or Cloudflare Tunnel. These services can be abused to conceal malicious infrastructure, but may also be part of legitimate development, hosting, or remote-access workflows.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Tunneling Endpoints

**Why disabled:** May interfere with legitimate development, hosting, and remote-access workflows.

## Untrusted Certificates

Blocks domains that serve TLS certificates issued by untrusted or unknown certificate authorities, including self-signed certificates. This can help disrupt malware command-and-control infrastructure, but some legitimate private services use certificates that are not publicly trusted.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Untrusted Certificates

**Why disabled:** May affect private services using self-signed or privately issued certificates.

## Residential Hosting (Early Access)

Blocks domains hosted on residential IP addresses rather than commercial data centers. Legitimate services can use residential hosting, while attackers may abuse compromised home devices and residential proxies.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Residential Hosting

**Why disabled:** May block legitimate services hosted on residential connections.

## DNS Payload Delivery

Limits DNS response payloads to help disrupt attempts to deliver hidden commands or malicious payloads through DNS responses.

**Compatibility note:** NextDNS has confirmed that enabling this protection can strip the `ech` parameter from HTTPS records. This can prevent browsers from using Encrypted Client Hello (ECH). Consider this trade-off before enabling it, especially if ECH is important to your setup. See the [NextDNS discussion](https://help.nextdns.io/t/y4yjcxg/beta-feature-dns-payload-delivery-breaks-encrypted-client-hello-ech-by-strippingtruncating-https-records).

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Disrupt DNS Payload Delivery

**Why disabled:** Can interfere with Encrypted Client Hello (ECH), reducing browser privacy by preventing its use.

## Data Drop Services (Early Access)

Blocks access to services commonly used to share text, files, or JSON/configuration data, as well as to collect incoming data. These services have legitimate uses, so enabling this setting may interfere with ordinary websites and applications.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Data Drop Services

**Why disabled:** May interfere with legitimate file-sharing and data-submission services.

## Local Network Addresses

Blocks DNS responses that point to local network addresses. This helps protect against DNS rebinding attacks, in which a domain is made to resolve to an address on a user's private network.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Block Local Network Addresses

**Why enabled:** Helps prevent DNS rebinding attacks that could expose services and devices on your local network.

## Cryptocurrency Mining

Blocks domains associated with cryptocurrency-mining activity, helping prevent websites or scripts from using a device's resources to mine cryptocurrency without the user's consent.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Block Cryptocurrency Mining

**Why enabled:** Prevents known cryptocurrency-mining domains from being accessed, reducing unwanted use of device resources.

## Decentralized Web Gateways

Blocks public gateways that provide access to decentralized web networks, such as IPFS. These gateways can be abused to host phishing pages and malware that are difficult to remove, but they also provide legitimate access to decentralized content.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Decentralized Web Gateways

**Why disabled:** May prevent access to legitimate decentralized content.

## High-Risk TLDs

Automatically blocks domains under top-level domains that NextDNS identifies as having an unusually high proportion of phishing or other abusive activity. NextDNS reviews the list periodically and may make exceptions for legitimate sites.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block High-Risk TLDs

**Why disabled:** May occasionally block legitimate domains under affected top-level domains.

## Parked Domains

Blocks parked domains: domains registered but not actively used for a website, often displaying advertising or placeholder pages. Parked domains can also be used for redirects and malicious activity.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Block Parked Domains

**Why enabled:** Helps prevent access to unused domains commonly associated with advertising, unwanted redirects, and potentially malicious activity.

# Privacy :lock:

Privacy settings reduce advertising and tracking at the DNS level. The right balance depends on how much filtering you want and how much troubleshooting you are willing to do.

## Blocklists

Blocklists contain domains associated with advertising, tracking, and other unwanted activity. Using several overlapping lists can increase false positives without providing much additional protection.

## Recommended Blocklists

Choose a filtering profile based on your preferred balance between blocking coverage and compatibility.

| Mode                  | Recommended blocklist                                                                       | Purpose                                                                                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔴 **Aggressive**     | [HaGeZi Multi Ultimate](https://github.com/hagezi/dns-blocklists)                           | Maximum filtering of ads, trackers, telemetry, malware, and other unwanted domains. May cause compatibility issues with some websites and applications. |
| 🟡 **Balanced**       | [HaGeZi Multi Pro](https://github.com/hagezi/dns-blocklists)                                | Comprehensive protection with a moderate approach to blocking, balancing privacy and everyday usability.                                                |
| 🟢 **Set and Forget** | [HaGeZi Multi Normal](https://github.com/hagezi/dns-blocklists) or [OISD](https://oisd.nl/) | General-purpose filtering for everyday use, with fewer compatibility issues and minimal maintenance.                                                    |

**Note:** Choose only one HaGeZi Multi tier. Combining multiple tiers is unnecessary.

### 🛡️ Additional Tracking Protection

For users who want more aggressive tracking protection, the following list can be added separately:

| Blocklist                                                                   | Purpose                                                                                                                               |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| [ShadowWhisperer – Tracking](https://github.com/ShadowWhisperer/BlockLists) | Aggressively filters tracking-related domains, including analytics, diagnostics, location tracking, metrics, and IP-related services. |

**Note:** Additional tracking filters may overlap with your primary blocklist and can cause false positives or interfere with some services. Test compatibility before using them permanently. |

For alternatives and current list variants, consult [HaGeZi's documentation](https://github.com/hagezi/dns-blocklists/wiki/FAQ#whatshouldiuse).

## Native Tracking

NextDNS provides native tracking lists for blocking telemetry and tracking domains associated with operating systems, devices, and connected services.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Apple** — iOS, macOS, tvOS

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Windows** — All versions

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Samsung** — Phones, tablets, and smart TVs

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Xiaomi** — Phones, tablets, smart TVs, and routers

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Alexa** — Alexa-enabled devices

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Huawei** — Phones and tablets

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Roku** — All Roku devices

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **LG** — Smart TVs

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) **Sonos** — Speakers

**Note:** Much of this traffic may already be covered by the recommended blocklists. Enabling these lists may therefore result in overlapping protection.

## Block Rotating Ad Domains

Detects advertising domains that frequently change to evade conventional blocklists. This can help block newly rotated advertising domains before they are added to regularly maintained lists.

**Note:** This feature may produce false positives and inadvertently block legitimate services.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Rotating Ad Domains

## Block Disguised Third-Party Trackers

Detects third-party tracking services that disguise their domains as first-party domains to circumvent browser tracking protections.

**Note:** This feature may overlap with protections provided by recommended blocklists. Consider enabling it if you use something other than the recommended blocklists.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Disguised Third-Party Trackers

## Allow Tracking Links

Allows tracking links found in emails, search results and shopping websites to work when clicked. NextDNS states that it hides the user's IP address from the tracking services when this feature is used.

Disabling this option offers stricter link-tracking protection, but some email or website links may not work as expected.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Allow Tracking Links

# Parental Control :family_man_woman_boy:

NextDNS Parental Control provides filtering options for websites, applications, games, and other types of online content.

## Websites, Apps & Games

This section allows you to block individual websites, applications, games, and online services by selecting their predefined entries.

Available services include:

- TikTok
- Instagram
- X
- Tinder
- Facebook
- Snapchat
- Reddit
- YouTube
- Telegram
- Roblox
- Tumblr
- Twitch
- Discord
- VK
- 9GAG
- Fortnite
- Messenger
- League of Legends
- Dailymotion
- Pinterest
- Minecraft
- BeReal
- Xbox
- Vimeo
- Netflix
- Steam
- Imgur
- Mastodon
- Prime Video
- Hulu
- Blizzard
- PlayStation Network
- HBO Max
- Disney+
- Skype
- Signal
- Google Chat
- eBay
- WhatsApp
- Spotify
- Amazon
- ChatGPT
- Zoom

**Note:** NextDNS may add, remove, or modify the available service entries over time.

## Categories

NextDNS offers predefined categories for blocking different types of content and services:

- **Porn:** Blocks adult and pornographic content, including escort websites and pornography platforms.
- **Gambling:** Blocks gambling websites and services.
- **Dating:** Blocks dating websites and applications.
- **Piracy:** Blocks P2P websites and protocols, copyright-infringing streaming services, and other sources commonly used to distribute copyrighted content.
- **Online Gaming:** Blocks online gaming websites, applications, and networks, including Xbox and PlayStation Network.
- **Social Media:** Blocks social media websites and applications, such as Facebook, Instagram, TikTok, and Reddit.
- **Mixed-Content Platforms:** Blocks platforms that may host pornographic content, including X, Reddit, and Discord.
- **Remote Access Tools:** Blocks remote access applications such as AnyDesk and TeamViewer, which can also be misused in technical support scams.
- **Video Streaming:** Blocks video streaming services, including YouTube and Netflix, as well as other streaming platforms and video-based social networks.
- **Messaging:** Blocks messaging applications such as WhatsApp, Signal, and Discord.
- **AI Assistants:** Blocks AI assistant services such as ChatGPT, Claude, Gemini, and Muse.

**Note:** Category filters are not guaranteed to block all relevant content. They are designed to cover common use cases, but some content may still get through. Choose categories according to your needs, keeping in mind that blocking a category may also restrict services you use.

## Recreation Time

Allows selected websites, applications, games, or categories to be accessed during scheduled periods. This feature is optional and can be configured according to individual preferences.

## SafeSearch

Forces supported search engines to filter explicit results. It may also prevent access to search engines that do not support this feature.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Enforce SafeSearch

## YouTube Restricted Mode

Filters potentially mature YouTube videos and can hide comments. This is an optional content restriction.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Enforce YouTube Restricted Mode

## Block Bypass Methods

Attempts to prevent devices on the network from bypassing NextDNS filtering through VPNs, proxies, Tor-related software and other encrypted DNS providers.

This can interfere with legitimate VPN, privacy and networking tools. Leave it disabled unless enforcing network-wide filtering is an explicit requirement.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Block Bypass Methods

---

# Settings :gear:

## Logs

Logging enables NextDNS to record DNS queries and other network activity, making th

**Privacy Note:** For a privacy-focused setup, consider disabling logs or collecting only the information you genuinely need, with the shortest practical retention period.

- Enable Logs: **Enabled** in the reference profile
- Log client IP addresses: **Disabled**
- Log domains: **Enabled**
- Retention: **6 hours or 1 day**
- Storage location: **Switzerland**

See the [NextDNS Privacy Policy](https://nextdns.io/privacy) for details about logging and data retention.

## Block Page

Displays a block page when NextDNS blocks a domain. This can make it clearer why a page did not load, but may introduce compatibility issues and can require the NextDNS Root CA for some HTTPS block-page behavior.

![Disabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/disabled.png) Enable Block Page

## Anonymized EDNS Client Subnet

NextDNS's implementation of EDNS Client Subnet is designed to provide location information useful to content delivery networks while avoiding disclosure of the user's full IP address to authoritative DNS servers.

Disabling this setting disables ECS information rather than sending an un-anonymized client subnet.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Enable Anonymized EDNS Client Subnet

See the [NextDNS explanation of Anonymized ECS](https://help.nextdns.io/t/m1hmv04/what-is-edns-client-subnet-ecs).

## Cache Boost

Enforces a minimum DNS cache time-to-live (TTL) to reduce repeated DNS queries. This may improve performance, although changes to DNS records can take longer to be reflected while cached.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Enable Cache Boost

## CNAME Flattening

Prevents CNAME-chasing resolvers from making unnecessary queries and adding intermediate domains to logs. It can also affect how CNAME-based services and filtering behave, so investigate compatibility issues if a service stops working.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Enable CNAME Flattening

## Bypass Age Verification

Automatically bypasses age-verification checks used by supported websites. This is not a general privacy or security feature.

**Note:** Only enable it if you are legally eligible to access the relevant content and understand the legal requirements that apply in your jurisdiction.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Bypass Age Verification

## Web3

Allows DNS resolution for decentralized web domains and gateways, such as ENS and IPFS. Enable this if you use these services; otherwise, it may not be necessary.

![Enabled](https://raw.githubusercontent.com/yokoffing/NextDNS-Config/main/icons/enabled.png) Enable Web3

# FAQ :question:

## How do I signup for NextDNS?

Click [here](https://nextdns.io/signup) to get started.

## Why am I still seeing ads?

NextDNS blocks advertising domains at the DNS level, but it cannot remove every advertisement. Some ads are served from the same domains as legitimate content, making them difficult to block without affecting the service itself.

For more comprehensive filtering, combine NextDNS with a browser content blocker such as uBlock Origin.

## Does NextDNS protect my device when I'm away from home?

It depends on how NextDNS is configured.

A router-level configuration generally protects devices only when they use that router's DNS settings. To use NextDNS on other networks, configure it directly on your device using the NextDNS app or a supported DNS configuration.

## How can I check whether NextDNS is working?

Visit [test.nextdns.io](https://test.nextdns.io/) from the device you want to check. The test reports whether NextDNS is being used, the connection protocol, and the active configuration profile.

You can also check the **Logs** tab in your NextDNS dashboard to see whether DNS queries are being recorded.

## I need a browser with ad blocking. Which one should I choose?

Choosing a browser depends on your privacy requirements, preferred browser engine, platform and everyday usage. Here are some options worth considering:

- Browser privacy is not determined by ad blocking alone. Fingerprinting protection, tracking prevention, security updates and telemetry also matter.
- A hardened browser may offer stronger privacy protections but can introduce compatibility issues.
- Browser forks are not automatically more secure or private than their upstream projects. Check their maintenance activity and security update cadence.
- You can use different browsers or browser profiles for different activities.

The following browsers are selected for their privacy features, content-blocking capabilities and ongoing development.

| OS                      | Recommended browsers                                                                                                                                               | Content blocking                                                                                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Windows / macOS / Linux | [Hardened Firefox](https://www.mozilla.org/firefox/) (with [Betterfox](https://github.com/yokoffing/Betterfox) or [arkenfox](https://github.com/arkenfox/user.js)) | [uBlock Origin](https://ublockorigin.com/)                                                                                                                                                      |
| Windows / macOS / Linux | [LibreWolf](https://librewolf.net/)                                                                                                                                | Built-in uBlock Origin                                                                                                                                                                          |
| Windows / macOS / Linux | [Mullvad Browser](https://mullvad.net/en/browser/)                                                                                                                 | Built-in uBlock Origin                                                                                                                                                                          |
| Windows / macOS / Linux | [Brave](https://brave.com/)                                                                                                                                        | Built-in Shields                                                                                                                                                                                |
| Windows / macOS / Linux | [Waterfox](https://www.waterfox.com/)                                                                                                                              | Enhanced Tracking Protection; extensions supported                                                                                                                                              |
| Windows / macOS / Linux | [Ungoogled Chromium](https://github.com/ungoogled-software/ungoogled-chromium)                                                                                     | Install extensions such as [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home); Chrome Web Store support via [Chromium Web Store](https://github.com/NeverDecaf/chromium-web-store) |
| Android                 | [IronFox](https://github.com/ironfox-oss/IronFox)                                                                                                                  | Built-in uBlock Origin                                                                                                                                                                          |
| Android                 | [Cromite](https://github.com/uazo/cromite)                                                                                                                         | Built-in blocker                                                                                                                                                                                |
| Android                 | [Fennec (F-Droid)](https://f-droid.org/packages/org.mozilla.fennec_fdroid/)                                                                                        | [uBlock Origin](https://addons.mozilla.org/en-US/android/addon/ublock-origin/)                                                                                                                  |
| Android                 | [Firefox](https://www.mozilla.org/firefox/browsers/mobile/android/)                                                                                                | [uBlock Origin](https://addons.mozilla.org/en-US/android/addon/ublock-origin/)                                                                                                                  |
| Android                 | [Brave](https://brave.com/)                                                                                                                                        | Built-in Shields                                                                                                                                                                                |
| iOS                     | [Safari](https://www.apple.com/safari/)                                                                                                                            | [wBlock](https://apps.apple.com/us/app/wblock/id6746388723) or [AdGuard](https://adguard.com/en/adguard-ios/overview.html)                                                                      |
| iOS                     | [Brave](https://brave.com/)                                                                                                                                        | Built-in Shields                                                                                                                                                                                |

**Additional considerations:**

- Betterfox is a collection of Firefox configuration improvements, while arkenfox is a more extensive and restrictive privacy-oriented user.js configuration.
- Mullvad Browser focuses on anti-fingerprinting and standardized browser configurations. It is particularly useful when fingerprinting resistance is a priority.
- IronFox is a hardened Firefox-based Android browser with privacy and security modifications, including uBlock Origin.
- Cromite is a Chromium fork with built-in content blocking and privacy enhancements. Its anti-fingerprinting protections are not comprehensive.
- Vanadium is designed specifically for GrapheneOS and is not a general-purpose Android browser.

At the end of the day, combining [NextDNS](https://nextdns.io/) with a browser-level content blocker provides complementary protection. DNS filtering blocks requests to unwanted domains, while browser content blockers can also filter elements and resources within webpages.

## Should I pay for NextDNS?

NextDNS offers free and paid plans. Paid plans provide additional usage capacity. See the [NextDNS](https://nextdns.io/) website for current pricing and plan details.

## Does enabling more NextDNS features affect DNS speed?

Generally, no. Enabling additional security, privacy, or parental control settings does not significantly increase DNS query latency. Actual response times depend more on factors such as your network connection, resolver location, and DNS caching.

## Do I need to configure DNS-over-HTTPS (DoH) in my browser if NextDNS is already configured at the system level?

Usually, no. Browsers normally use the system's DNS configuration unless their own Secure DNS or DoH setting overrides it.

If you enable browser-level DoH, configure it to use your NextDNS profile. Otherwise, the browser may use a different DNS provider and bypass your NextDNS filtering.

Browser-level configuration is useful when you want a separate NextDNS profile for that browser or need to ensure that it uses NextDNS independently of the system configuration.

## I have a router profile and a device profile. Which one does my device use?

It depends on how DNS is configured on the device:

- **Device-level NextDNS configuration:** If the NextDNS app or a device-level DNS configuration is active, the device uses the profile specified there.
- **Router-level configuration:** If the device has no separate DNS configuration and uses the router's DNS settings, it uses the profile configured on the router.
- **Browser-level DoH:** A browser configured with its own DNS provider may use that provider instead of either configuration.

The NextDNS Root CA does not select or assign a profile. It is used for features such as displaying block pages for HTTPS websites.

You can check which profile and protocol your device is using at [test.nextdns.io](https://test.nextdns.io/).

## What is the difference between security, privacy, and anonymity?

These concepts are related, but they describe different things:

- **Security** protects systems, devices, and data against unauthorized access, attacks, and other threats.
- **Privacy** concerns how information about you is collected, used, stored, and shared.
- **Anonymity** makes it difficult to associate an activity or piece of information with your identity.

See this [article](https://thenewoil.org/en/guides/prologue/secprivanon/) or [video](https://www.youtube.com/watch?v=Wpkh-hfULgE) for a more detailed explanation.

## Does NextDNS hide my browsing activity from my Internet Service Provider (ISP)?

NextDNS can encrypt DNS queries between your device and the resolver. This prevents your ISP and other parties on that connection from directly reading the DNS queries.

However, encrypted DNS does not hide all browsing activity. Your ISP can still see the IP addresses your device connects to, along with connection timing and traffic metadata. Depending on the destination and the protections in use, this information may allow your ISP to infer which websites or services you access.

Your DNS resolver, in this case NextDNS, can still process the domain names in your DNS queries. Encrypted DNS protects the connection to the resolver; it does not make DNS queries anonymous or conceal all network activity.

## Do I need a VPN?

A VPN is useful in certain situations, but it is not essential for everyone. Whether you need one depends on your [threat model](https://thenewoil.org/en/guides/prologue/threat-model/).

Common reasons to use a VPN include:

1. **Masking your IP address:** Websites and peer-to-peer networks see the VPN server's IP address instead of your public IP address. This can reduce the exposure of your IP address to those services, but it does not make you anonymous.
2. **Protecting traffic on untrusted networks:** A VPN encrypts traffic between your device and the VPN server, reducing what the local network operator can observe. It does not replace HTTPS or protect against every threat on public Wi-Fi.
3. **Bypassing network restrictions:** A VPN can help access services blocked by a network, ISP, or government, and may allow access to content restricted by location.

A VPN does not prevent tracking through cookies, browser fingerprinting, or account activity. It also shifts some trust from your ISP or network operator to your VPN provider.

Ultimately, choose a VPN only if it addresses a specific need in your threat model. For further guidance, consult [Privacy Guides' VPN recommendations](https://www.privacyguides.org/en/vpn/).

---
