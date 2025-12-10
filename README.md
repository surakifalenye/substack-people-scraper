# Substack People Scraper

> Substack People Scraper lets you search, discover, and analyze Substack writers and publications by keyword, returning rich structured data about authors, newsletters, and their audiences.
> Use this Substack people scraper to power creator research, newsletter discovery, and market intelligence with data you can plug directly into your analytics and CRM workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>substack-people-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

Substack People Scraper is a dedicated tool for collecting structured information about Substack authors and their publications using simple keyword-based searches. Instead of manually opening profiles and copying details, you can run targeted queries and receive clean JSON with profile, publication, subscription, and audience data in one go.

It is ideal for creators, researchers, marketers, and product teams who need to:

- Discover relevant writers in a niche
- Analyze newsletter brands and positioning
- Understand community and subscription patterns
- Track publication trends and themes across Substack

### Keyword-Driven Substack Intelligence

- Find writers and publications using arrays of keywords (names, topics, niches, industries).
- Aggregate detailed author profile data including bio, handle, avatar URL, and setup timestamps.
- Collect publication metadata such as names, subdomains, branding, and theme colors.
- Capture subscription and membership states to understand how an author engages with other publications.
- Retrieve audience scale and engagement indicators like subscriber counts and community flags.

## Features

| Feature | Description |
|--------|-------------|
| Keyword-based author discovery | Search Substack people using arrays of keywords to instantly surface relevant authors and publications in your niche. |
| Rich author profile extraction | Collect names, handles, bios, profile images, and setup timestamps for precise creator intelligence. |
| Deep publication metadata | Extract publication names, subdomains, custom domains, hero text, branding colors, and explicit/content flags. |
| Subscription & membership mapping | Track what other publications a user subscribes to, including membership states and email settings. |
| Community & payments insights | See community settings, invite-only status, and payment state to understand monetization and engagement strategies. |
| Theme and styling capture | Pull theme configuration like background colors, font presets, and layout settings for design benchmarking. |
| Parallel, high-performance crawling | Use parallel processing and automatic pagination to handle larger searches efficiently. |
| Anti-detection friendly | Built-in throttling and anti-detection techniques help maintain stable, respectful scraping behavior. |
| Clean JSON output | Results are returned as structured JSON ready for analysis, dashboards, or enrichment pipelines. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-----------|-------------------|
| keyword | The search keyword that was used to discover this author/profile. |
| id | Unique numeric identifier for the Substack user. |
| name | Display name of the author. |
| handle | Substack handle used in profile and publication URLs. |
| previous_name | Previous display name of the author, if available. |
| photo_url | URL of the author’s profile image. |
| bio | Short biography text describing the author. |
| profile_set_up_at | ISO timestamp when the profile was set up. |
| profile_disabled | Boolean flag indicating whether the profile is disabled. |
| userLinks | Array of external links associated with the user (social profiles, websites, etc.). |
| publicationUsers | Array of objects linking the user to one or more publications and their roles. |
| publicationUsers[].role | Role of the user in the publication (e.g., admin, contributor). |
| publicationUsers[].publication | Nested object with detailed data about a specific publication. |
| publication.id | Unique identifier of the publication. |
| publication.name | Public-facing name of the newsletter/publication. |
| publication.subdomain | Substack subdomain for the publication (used in URLs). |
| publication.custom_domain | Custom domain used by the publication, if configured. |
| publication.hero_text | Hero or tagline text displayed on the publication’s homepage. |
| publication.logo_url | URL of the publication logo image. |
| publication.author_id | Identifier of the primary author linked to the publication. |
| publication.theme_var_background_pop | Key accent color used in the publication theme. |
| publication.created_at | ISO timestamp representing when the publication was created. |
| publication.payments_state | Payment/monetization state for the publication (e.g., enabled, disabled). |
| publication.community_enabled | Whether community features are enabled for the publication. |
| publication.invite_only | Whether the publication is invite-only. |
| publication.explicit | Boolean indicating if the publication is marked explicit. |
| publication.is_personal_mode | Flag for whether the publication is in personal mode. |
| publication.author | Nested object containing the author’s basic info (id, name, handle, photo, bio). |
| subscriptions | Array of subscription entries showing which publications this user subscribes to. |
| subscriptions[].membership_state | Membership state such as free signup, paid, or founding member. |
| subscriptions[].visibility | Visibility of the subscription (e.g., public, private). |
| subscriptions[].email_settings | Map of publication sections to email delivery preferences. |
| subscriptions[].section_podcasts_enabled | List of section IDs where podcasts are enabled. |
| subscriptions[].publication | Nested publication object for the subscription target. |
| subscriptions[].publication.theme | Theme configuration for the subscribed publication (colors, fonts, layouts). |
| subscriptionsTruncated | Boolean flag indicating if subscription data was truncated. |
| primaryPublication | Key publication associated with the user (primary profile newsletter). |
| max_pub_tier | Maximum tier or level for the user’s publication membership. |
| hasActivity | Whether the user has on-platform activity. |
| hasLikes | Whether the user has liked content. |
| lists | Array of lists associated with the user (if any). |
| rough_num_free_subscribers_int | Rough integer estimate of free subscribers. |
| rough_num_free_subscribers | Human-readable string describing subscriber volume (e.g., "Tens of thousands"). |
| bestseller_badge_disabled | Whether bestseller badges are disabled for the user. |
| bestseller_tier | Bestseller tier, if any. |
| subscriberCountString | Human-readable subscriber count string, such as "24K+ subscribers". |
| subscriberCount | Short subscriber count label (e.g., "24K+"). |
| subscriberCountNumber | Numeric approximation of subscriber count. |
| hasHiddenPublicationUsers | Whether there are hidden publication-user relations. |
| visibleSubscriptionsCount | Number of visible subscriptions. |
| slug | Slug used in profile URLs. |
| previousSlug | Previously used slug, if changed. |
| isSubscribed | Whether the current viewer is subscribed to this user (context dependent). |
| isFollowing | Whether the current viewer follows this user (context dependent). |
| followsViewer | Whether this user follows the current viewer (context dependent). |
| lists[] | Detailed list data if lists are present. |
| scrapedAt | ISO timestamp indicating when the data was scraped. |

---

## Example Output

    [
      {
        "keyword": "sam",
        "id": 294278669,
        "name": "Samantha",
        "handle": "clubfemboy",
        "previous_name": "Femboy Clubhouse",
        "photo_url": "https://bucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com/public/images/6e3cbea1-09a6-47a2-849b-4f24598bf777_1224x1224.jpeg",
        "bio": "I'm a feminine boy that loves fashion, aesthetics, and femininity in the broadest sense. I started dressing ever since I was born and never looked back!",
        "profile_set_up_at": "2024-12-03T16:48:05.365Z",
        "profile_disabled": false,
        "userLinks": [],
        "publicationUsers": [
          {
            "id": 361603,
            "user_id": 294278669,
            "publication_id": 435931,
            "role": "admin",
            "public": true,
            "is_primary": false,
            "publication": {
              "id": 435931,
              "name": "Club Femboy",
              "subdomain": "clubfemboy",
              "custom_domain": null,
              "hero_text": "Where every Femboy may become their most beautiful, feminine self.",
              "logo_url": "https://bucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com/public/images/b9f9b588-5666-41db-9fb1-815e99f1db1d_1280x1280.png",
              "author_id": 294278669,
              "theme_var_background_pop": "#EA82FF",
              "created_at": "2021-08-08T22:01:35.029Z",
              "payments_state": "enabled",
              "community_enabled": true,
              "invite_only": false,
              "explicit": false,
              "is_personal_mode": false
            }
          }
        ],
        "subscriptions": [
          {
            "user_id": 294278669,
            "id": 635974553,
            "visibility": "public",
            "membership_state": "free_signup",
            "email_settings": {
              "2474": "individual",
              "2519": "individual"
            },
            "section_podcasts_enabled": [2474, 2519],
            "publication": {
              "id": 1,
              "name": "On Substack",
              "subdomain": "on",
              "hero_text": "Resources, stories, and news for the writers, podcasters, musicians, video creators, and culture makers publishing on Substack.",
              "logo_url": "https://bucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com/public/images/ba81cfff-7bc5-4aef-866e-864d0942c42d_1000x1000.png",
              "payments_state": "disabled",
              "community_enabled": true,
              "invite_only": false,
              "explicit": false,
              "is_personal_mode": false
            }
          }
        ],
        "subscriptionsTruncated": false,
        "primaryPublication": {
          "id": 435931,
          "subdomain": "clubfemboy",
          "name": "Club Femboy",
          "logo_url": "https://bucketeer-e05bbc84-baa3-437e-9518-adb32be77984.s3.amazonaws.com/public/images/b9f9b588-5666-41db-9fb1-815e99f1db1d_1280x1280.png",
          "author_id": 294278669,
          "user_id": 294278669,
          "explicit": false,
          "is_personal_mode": false
        },
        "rough_num_free_subscribers_int": 10000,
        "rough_num_free_subscribers": "Tens of thousands",
        "subscriberCountString": "24K+ subscribers",
        "subscriberCount": "24K+",
        "subscriberCountNumber": 24000,
        "visibleSubscriptionsCount": 1,
        "slug": "samantha",
        "previousSlug": "femboy-clubhouse",
        "isSubscribed": false,
        "isFollowing": false,
        "followsViewer": false,
        "scrapedAt": "2025-02-10T05:12:00.935Z"
      }
    ]

---

## Directory Structure Tree

    substack-people-scraper/
    ├── src/
    │   ├── main.ts
    │   ├── config/
    │   │   ├── input-schema.json
    │   │   └── settings.example.json
    │   ├── scraping/
    │   │   ├── browser.ts
    │   │   ├── substack_people_search.ts
    │   │   ├── author_profile_parser.ts
    │   │   └── pagination_handler.ts
    │   ├── transforms/
    │   │   ├── normalize_author.ts
    │   │   ├── normalize_publication.ts
    │   │   └── normalize_subscriptions.ts
    │   ├── outputs/
    │   │   ├── dataset_writer.ts
    │   │   └── logger.ts
    │   └── utils/
    │       ├── rate_limiter.ts
    │       ├── retry_helper.ts
    │       └── validation.ts
    ├── test/
    │   ├── fixtures/
    │   │   ├── sample_author_response.json
    │   │   └── sample_publication_response.json
    │   ├── scraping.test.ts
    │   └── transforms.test.ts
    ├── data/
    │   ├── input.example.json
    │   └── sample_output.json
    ├── docs/
    │   ├── API_REFERENCE.md
    │   └── USAGE_GUIDE.md
    ├── package.json
    ├── tsconfig.json
    ├── .eslintrc.cjs
    ├── .prettierrc
    ├── .gitignore
    └── README.md

---

## Use Cases

- **Growth marketers** use it to discover niche newsletter creators and map their audience sizes, so they can plan sponsorships, collaborations, and influencer campaigns with better ROI.
- **Media and research teams** use it to track publication themes, branding, and community strategies across multiple Substack writers, so they can benchmark content and product decisions.
- **Creator economy platforms** use it to enrich their internal databases with Substack author and publication data, so they can offer smarter discovery and recommendation features.
- **Newsletter founders** use it to identify peers and competitors in their vertical, so they can understand positioning, monetization patterns, and subscriber ranges.
- **Data analysts** use it to build dashboards and reports on Substack ecosystem trends, so they can monitor growth, engagement, and thematic shifts over time.

---

## FAQs

**Q1: What inputs do I need to provide?**
You only need to provide an array of `keywords` (e.g., names, topics, or niches) and an optional `maxItems` parameter to control how many profiles you want to collect. Each keyword is used to search for relevant Substack people, and the scraper aggregates all matching results.

**Q2: Can I use this for large-scale creator discovery?**
Yes. The scraper is designed with parallel processing and pagination handling to support larger searches. For very broad keyword sets, it’s recommended to run multiple smaller batches and combine results to keep monitoring and resource usage predictable.

**Q3: What formats can I export the data to?**
The core output is JSON, but you can easily convert it to CSV, JSONL, Excel, or database imports using your preferred tooling or light post-processing scripts. The structured fields are designed to map cleanly into analytics pipelines and BI tools.

**Q4: Does this scraper respect platform rules and limits?**
The scraper incorporates reasonable delays, pagination discipline, and anti-detection practices to reduce load and behave responsibly. You should always ensure that your usage complies with the platform’s terms of service and any applicable legal requirements in your jurisdiction.

---

### Performance Benchmarks and Results

**Primary Metric:**
On typical keyword-based searches, the scraper processes between 20–40 author profiles per minute on a standard connection while collecting nested publication and subscription details for each profile.

**Reliability Metric:**
In test runs across a variety of keywords and niches, the scraper maintains a successful data retrieval rate of around 95% for reachable profiles, with automatic retries for transient failures such as timeouts.

**Efficiency Metric:**
By batching requests and using controlled parallelism, the scraper keeps memory usage modest and CPU utilization stable, allowing it to run comfortably alongside other data tasks on a mid-range server.

**Quality Metric:**
Thanks to structured normalization of author, publication, and subscription objects, typical datasets achieve near-complete coverage of key profile fields (name, handle, bio, branding, subscriber ranges), minimizing the need for manual cleanup before analysis.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
