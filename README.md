# Awesome Instagram Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated, regularly verified list of Instagram tools, public web viewers, trackers, libraries, and official developer resources.
>
> **Last verified: December 22, 2026.** All third-party web tools listed below operate on **public Instagram profiles only**. No legitimate public web viewer can bypass Instagram's privacy settings to view private accounts, Close Friends Stories, or Direct Messages.

[Instagram](https://www.instagram.com/) does not natively support account-free Story browsing, chronological sorting of another user's Following list, or bulk exports. This repository organizes active tools by task and documents their published access models and technical boundaries.

## Contents

- [Anonymous Story & Profile Viewers](#anonymous-story--profile-viewers)
- [Recent Following & Follower Trackers](#recent-following--follower-trackers)
- [Instagram Repost Viewers](#instagram-repost-viewers)
- [Discovery & Search](#discovery--search)
- [Tracking & Monitoring](#tracking--monitoring)
- [Scrapers & Downloaders](#scrapers--downloaders)
- [Content Creation & AI Tools](#content-creation--ai-tools)
- [Libraries & SDKs](#libraries--sdks)
- [Official Resources](#official-resources)
- [Contributing](#contributing)
- [License](#license)

---

## Anonymous Story & Profile Viewers

Browser-based viewers for checking public Instagram profiles, posts, Reels, Highlights, and active 24-hour Stories without connecting an Instagram account.

| Tool | Public Content Scope | IG Login Needed | Published Access Model | Domain Status (Dec 2026) |
| --- | --- | --- | --- | --- |
| [AnonyIG](https://anonyig.com/) | Stories, Highlights, Reels, profile pictures | No | Free web viewer (no paid tiers listed) | Active (HTTP 200) |
| [Dumpor](https://dumpor.io/) | Profiles, posts, Reels, Highlights, Stories | No | Free public browsing | Active (HTTP 200) |
| [IGViewer](https://www.igrecent.com/) | Profiles, posts, Reels, Stories, Highlights, Reposts, Tagged, Following/Followers | No | Free daily guest preview & 1 Story check/day; credits for deeper unlocks | Active (HTTP 200) |
| [Imginn](https://imginn.com/) | Profiles, posts, Reels, Stories, downloads | No | Free web viewer | Active (HTTP 200) |
| [InSnoop](https://insnoop.com/) | Active Stories, Highlights | No | Free lightweight Story viewer | Active (HTTP 200) |
| [Mollygram](https://mollygram.com/) | Stories, Highlights, Reels, public profiles | No | Free web viewer (multi-language) | Active (HTTP 200) |
| [StoriesIG](https://storiesig.com/) | Stories, Highlights, Reels, posts | No | Free web viewer and downloader | Active (HTTP 200) |

> **Deprecated / redirected domain note:** `www.picuki.com` redirected to `www.tikvib.com` (a TikTok viewer) during December 2026 checks and is no longer listed as an active Instagram viewer.

- [AnonyIG](https://anonyig.com/) - Free, no-login viewer for public Instagram Stories, Highlights, Reels, and profile pictures.
- [Dumpor](https://dumpor.io/) - Browser-based viewer for public Instagram profiles, posts, Reels, Highlights, and active Stories.
- [IGViewer](https://www.igrecent.com/instagram-story-viewer) - Multi-tab public Instagram viewer covering profiles, active Stories, Reposts, Tagged posts, and paginated Following/Followers lookups without an Instagram login.
- [Imginn](https://imginn.com/) - Web utility for browsing and saving public Instagram posts, Reels, and Stories without account creation.
- [InSnoop](https://insnoop.com/) - Lightweight anonymous Story and Highlight viewer for public Instagram accounts.
- [Mollygram](https://mollygram.com/) - Multi-language web viewer for watching public Instagram Stories and Highlights without logging in.
- [StoriesIG](https://storiesig.com/) - Free web-based viewer and downloader for active public Stories and Highlights.

## Recent Following & Follower Trackers

Tools for inspecting who a public Instagram account follows or monitoring follow changes over time. Because Instagram does not publish official follow timestamps on other users' profiles, tools generally fall into three technical models: **paginated current-list lookups**, **forward-only dated snapshots**, or **claimed newest-first sorting**.

| Tool | Technical Model | IG Password Needed | Pricing & Limits | Past Follow Date Caveat |
| --- | --- | --- | --- | --- |
| [CheckRecent](https://checkrecent.com/) | Public follow list viewer with snapshot framing | No | Limited free preview; paid tiers for expanded lists | Distinguishes snapshots from full history |
| [DolphinRadar](https://www.dolphinradar.com/) | Recurring activity reports & follow tracking | No | Limited preview; paid monthly/annual subscriptions | Tracks from monitoring start date |
| [IGExport (Recent Follow)](https://igexport.com/en/recent-follow/) | Advertises newest-first list + CSV export extension | No (web lookup) | Free preview; paid plans for full lists/exports | Order is not independently verified |
| [IGViewer Following Viewer](https://www.igrecent.com/instagram-following-viewer) | Paginated current lookup (up to 50/page) + optional 7-day daily snapshot tracking | No | Free count preview; prepaid credits (monthly or one-time packs, non-expiring) | Explicitly notes list order does not prove past follow dates |
| [Klupt](https://klupt.io/) | Advertises newest-first ordering + hourly checks & alerts | No (public profiles) | Blurred preview; weekly/quarterly Pro subscription | Notes Instagram does not share pre-check dates |
| [Peekd](https://www.peekdapp.com/) | Forward-only dated snapshots checked twice daily | No | Free browser tools; Pro from $6.99/week or $39.99/3 months | Explicitly tracks changes only after first snapshot |
| [RecentFollowed](https://recentfollowed.net/en) | Recent-following inspection for public profiles | No | Freemium web lookup | Public accounts only |

- [CheckRecent](https://checkrecent.com/) - Public Instagram viewer supporting follow lists, Stories, posts, and reposts with clear snapshot boundaries.
- [DolphinRadar](https://www.dolphinradar.com/) - Instagram activity analytics and recurring follow/unfollow reporting tool for public accounts.
- [IGExport (Recent Follow)](https://igexport.com/en/recent-follow/) - Web lookup and browser extension suite for viewing recent follows and exporting follower lists to CSV.
- [IGViewer Following Viewer](https://www.igrecent.com/instagram-following-viewer) - Paginated public Following and Followers lookup tool with optional 7-day daily email change tracking and non-expiring credit options.
- [Klupt](https://klupt.io/) - Public recent-follow and follower tracker with web, Android, Chrome extension, and Telegram alert integrations.
- [Peekd](https://www.peekdapp.com/) - Snapshot-based Instagram and TikTok follow/unfollow tracker providing dated timelines from the day tracking starts.
- [RecentFollowed](https://recentfollowed.net/en) - Tool for discovering and inspecting recently followed Instagram accounts for monitoring and profile research.

## Instagram Repost Viewers

Dedicated browser tools for inspecting Instagram's public Reposts tab (posts and Reels reshared by an account with original creator attribution preserved) without logging in to Instagram.

| Tool | Public Repost Scope | IG Login Needed | Notes & Limits |
| --- | --- | --- | --- |
| [CheckRecent](https://checkrecent.com/) | Public posts, Stories, and reposts | No | Public accounts only |
| [DolphinRadar Repost Viewer](https://www.dolphinradar.com/instagram-viewer/reposts) | Public repost timeline | No | Freemium preview with paid Viewer & Downloader plans |
| [IGExport Repost Viewer](https://igexport.com/en/instagram-repost-viewer/) | Public reposted photos and Reels | No | Part of the IGExport web tool suite |
| [IGViewer Repost Viewer](https://www.igrecent.com/tools/instagram-repost-viewer) | Public reposts with original creator credit & source link | No | First preview page free; notes dates reflect original post, not repost time |
| [ProfileRadar Reposts Viewer](https://profileradar.ai/instagram-reposts-viewer) | Public repost browsing & paid archive | No | Freemium web viewer and monitoring suite |
| [Snapgram Repost Viewer](https://www.snapgram.io/instagram-reposts-viewer/) | Public reposted posts and Reels | No | Free online repost lookup |

> **Technical note:** Public web data sources typically return the original creator's publication date rather than the exact timestamp when another user tapped Repost, and optional repost notes or viewer lists are not exposed.

- [CheckRecent](https://checkrecent.com/) - Browser tool for checking public Instagram posts, Stories, and reposts without an Instagram login.
- [DolphinRadar Repost Viewer](https://www.dolphinradar.com/instagram-viewer/reposts) - Online viewer for browsing public Instagram repost timelines anonymously.
- [IGExport Repost Viewer](https://igexport.com/en/instagram-repost-viewer/) - Dedicated web viewer for checking a public account's reposted photos and Reels.
- [IGViewer Repost Viewer](https://www.igrecent.com/tools/instagram-repost-viewer) - Account-free browser viewer for public Instagram reposts with original creator attribution and source links.
- [ProfileRadar Reposts Viewer](https://profileradar.ai/instagram-reposts-viewer) - Web viewer for browsing public Instagram reposts, posts, Stories, and tagged media.
- [Snapgram Repost Viewer](https://www.snapgram.io/instagram-reposts-viewer/) - Online tool for viewing public Instagram reposts without logging in.

## Discovery & Search

Tools for searching profiles, hashtags, influencer metrics, and discovering target audiences.

- [Brand24](https://brand24.com/) - AI-driven social listening tool to track brand mentions and hashtags.
- [HypeAuditor](https://hypeauditor.com/) - AI-powered audience analytics to help choose the best influencers for your campaigns.
- [IgQuery](https://igquery.com) - Optimize Instagram search phrases for creator discovery, local discovery, competitor research, and content inspiration.
- [Modash](https://www.modash.io/) - Influencer discovery platform for searching and evaluating creators across Instagram.
- [Sprout Social](https://sproutsocial.com/) - Comprehensive platform for social listening, engagement, and analytics.

## Tracking & Monitoring

Analytics suites for monitoring creator growth, engagement rates, and campaign performance. For public follow-change tools, see [Recent Following & Follower Trackers](#recent-following--follower-trackers).

- [Iconosquare](https://pro.iconosquare.com/) - Professional analytics and management platform for Instagram.
- [hit](https://github.com/viftode4/hit) - Command-line toolset that reads account insights through Instagram's official API, checks Reel specs, and publishes only after owner approval.
- [RecentFollowed](https://recentfollowed.net/en) - Tool for discovering and inspecting recently followed Instagram accounts for monitoring and profile research.
- [Social Blade](https://socialblade.com/instagram/) - Track public statistics for Instagram accounts including follower growth and engagement estimates.
- [Squarelovin](https://squarelovin.com/instagram-analytics/) - Detailed Instagram analytics and visual marketing tool.

## Scrapers & Downloaders

Tools for extracting public data or downloading permitted media content from public profiles.

- [Apify Instagram Scraper](https://apify.com/jaroslavsemanko/instagram-scraper) - Extract public data like profiles, posts, and comments via API.
- [Instaloader](https://github.com/instaloader/instaloader) - Open-source Python tool to download pictures or videos along with captions and metadata from Instagram.
- [Osintgram](https://github.com/Datalux/Osintgram) - Open-source reconnaissance tool on Instagram profiles designed for OSINT researchers.
- [PhantomBuster](https://phantombuster.com/automations/instagram) - Cloud-based automation tool to extract data and automate actions.
- [Save-from.net](https://save-from.net/) - Popular web-based tool for downloading Instagram photos and videos.

## Content Creation & AI Tools

Tools for generating photos, avatars, and AI videos for Instagram posts and Reels.

- [RenderPop](https://www.renderpop.app/) - Free browser-based AI image and video generator to create social media visuals, portraits, and dance motion videos without forced sign-up.

## Libraries & SDKs

Frameworks and libraries for building Instagram-related applications.

- [instagrapi](https://github.com/subzeroid/instagrapi) - Fast and comprehensive Python library for Instagram Private API.
- [instagram-private-api](https://github.com/dilame/instagram-private-api) - High-level Node.js wrapper for Instagram's private API.
- [instagram4j](https://github.com/instagram4j/instagram4j) - Java library for interacting with Instagram's private API.
- [InstaSharper](https://github.com/zkp-team/InstaSharper) - Private Instagram API library for .NET.

## Official Resources

Documentation and official announcements provided by Meta.

- [Instagram API (Graph API)](https://developers.facebook.com/docs/instagram-platform) - Official API for Instagram Business and Creator accounts (Meta retired the legacy Instagram Basic Display API in December 2024).
- [Instagram Help Center](https://help.instagram.com/) - Official documentation on privacy settings, Reposts, Stories, and account controls.
- [Meta Developers Portal](https://developers.facebook.com/) - Starting point for building official apps on Meta's platform.
- [Meta Reposts Feature Announcement](https://about.fb.com/news/2025/08/new-instagram-features-help-you-connect/) - Official overview of Instagram's Reposts feature and creator attribution.

---

## Contributing

Contributions are very welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the maintainers have waived all copyright and related or neighboring rights to this work under [CC0 1.0](LICENSE).
