---
description: "Definitions for the marketing, attribution and player-lifecycle terms used across the TRACKS documentation."
noindex: true
---

# Glossary

!!! info "Looking for a single term?"

    Every term below also has its own page on
    [secondstage.io/glossary](https://secondstage.io/glossary), which is the
    version search engines index. This page keeps all definitions together for
    reading alongside the documentation.

<nav class="glossary-jump" aria-label="Jump to letter">
  <a href="#a">A</a>
  <a href="#b">B</a>
  <a href="#c">C</a>
  <a href="#d">D</a>
  <a href="#e">E</a>
  <a href="#f">F</a>
  <a href="#g">G</a>
  <a href="#h">H</a>
  <a href="#i">I</a>
  <a href="#j">J</a>
  <a href="#k">K</a>
  <a href="#l">L</a>
  <a href="#m">M</a>
  <a href="#n">N</a>
  <a href="#o">O</a>
  <a href="#p">P</a>
  <a href="#q">Q</a>
  <a href="#r">R</a>
  <a href="#s">S</a>
  <a href="#t">T</a>
  <a href="#u">U</a>
  <a href="#v">V</a>
  <a href="#w">W</a>
  <a href="#x">X</a>
  <a href="#y">Y</a>
  <a href="#z">Z</a>
</nav>

## A

**Ad Fatigue**  
A decline in user engagement and effectiveness of an advertisement due to repeated exposure. When users see the same ad too often, they tend to ignore it or react negatively, leading to lower click-through and conversion rates.

**Ad Format**  
The structure or layout of an advertisement, such as static ads or video ads.

**Ad Group (Ad Set)**  
A collection of ads within a campaign that share the same targeting criteria and budget.

**Ad Type**  
The specific category or style of an ad, such as display, video, or native ads.

**Attribution Metrics**  
Metrics used to determine how different marketing touchpoints contribute to conversions or other key actions.

**Awareness Metrics**  
Metrics that measure the effectiveness of marketing efforts in generating awareness and interest in a product or brand.

## B

**Beat**  
A campaign phase, such as Announce, Demo, Launch or Sale, set by date for each game. Use it to compare phases with each other.

**Brand Health Metrics**  
Metrics that assess the overall health and perception of a brand, including aspects such as brand sentiment or brand equity. These metrics are categorized by source:

- Videos: Mentions in video content on platforms like YouTube or Twitch.
- Facebook, TikTok, Twitter, Reddit: Mentions from major social media platforms.
- Podcasts: Mentions within podcast episodes on platforms like Spotify or Apple iTunes.  
- Blogs: Mentions from personal and professional blog articles.
- News: Mentions in online news articles and press releases.
- Web: Mentions from web-based sources like newsletters that don’t fit other categories.

## C

**Campaign**  
A coordinated series of marketing activities aimed at achieving specific goals, such as promoting a new game or feature.

**Campaign Date**  
The day an ad is shown to a user. If a table is sorted by Campaign Date, the install is attributed to the last day the user was exposed to the ad.

**Campaign Objective**  
The specific measurable outcome a campaign is aiming to achieve, such as generating installs, purchases, leads, or website visits. Objectives define what success looks like and are used to measure performance.

**Campaign Strategy**  
The overarching approach used to guide an ad campaign toward its objective. Most strategies fall into three categories: Awareness (maximizing visibility), Consideration (encouraging users to engage or learn more), and Conversion (driving users to take specific actions like installing or purchasing).

**Channel**  
The medium through which marketing messages are delivered, such as gaming websites or social media platforms.

**Channel Grouping**  
Paid or Organic, derived from the channel.

**Churn 30d (Churn Rate %, 30-day lookback)**  
First-month churn: the share of new installs that never played again in their first 30 days. Two rules: an install is only judged once it is at least 30 days old (a Matured Install), and it counts as churned when it had no game session on days 1 to 30 after the install day. Activity after day 30 is not looked at and never changes the label. A player who stops playing later is not counted here (see Inactive Players, Reactivated Player). See [Player Lifecycle](reporting/player-lifecycle.md).

**Consent Mode (GCS)**  
Google Consent Mode v2 tells Google tags, and through GTM the other ad platforms, what a website visitor agreed to. Google records it as a GCS code on every hit: G100 (nothing allowed), G101 (analytics only) or G111 (analytics and advertising). See [Website Tracking & Consent](platform/website-tracking.md).

**Cohort Matrix**  
A table of install cohorts (players grouped by install date) showing how many players from each cohort were active on each day after install (Day 0 to Day 30).

**CPA**  
Cost Per Action; the average amount spent to drive one user to complete a desired action on the website — such as clicking the 'Buy Now' button or completing a sign-up. Calculated as campaign cost divided by number of conversions.

**CPC**  
Cost Per Click; the amount an advertiser pays each time a user clicks on their ad. It reflects the efficiency of driving traffic to a destination (such as a website or store page) through paid media.

**CPCV**  
Cost Per Completed View; the average cost an advertiser pays for each completed view of a video ad, where a 'completed view' means the viewer watched the video ad to its end or to a predefined threshold.

**CPI**  
Cost Per Install; the amount an advertiser pays to acquire one user who installs the game generated through the campaign. It is calculated by dividing the advertising cost by the number of installs.

**CPM**  
Cost Per Mille (or Cost Per Thousand) represents the amount an advertiser pays for 1,000 ad impressions.

**CPQ**  
Cost Per Quality; what you pay for attention that meets a quality bar (engaged web visits, ad engagements and video watches) rather than for raw impressions. Lower is better (e.g., engaged users or those with a higher likelihood to convert).

**CPWL (Cost Per Wishlist)**  
Campaign cost divided by Paid Wishlists — what one campaign-attributed Steam wishlist costs. See [Wishlist Insights](reporting/wishlist-insights.md).

**Creative (Ad)**  
The actual content of the advertisement, including the visual and textual elements.

**CR% (Conversion Rate)**  
The percentage of users who complete a desired action, such as making a purchase or signing up for a newsletter, compared to the total number of users exposed to the ad.

## D

**D0 Install**  
The number of installs attributed to the same day (within the first 24 hours) when a user engaged with an ad or campaign. It reflects immediate conversions occurring on the day of initial exposure.

**D1, D3, D7, D14, D30 Install**  
The number of installs attributed to the period from day 0 (day of first ad engagement) up to day N (1, 3, 7, 14, or 30). It includes installs that happen immediately or within the respective number of days after the user first engaged with the ad or campaign.

**D1 / D3 / D7 / D14 / D30 Retention**  
The share of an install cohort active on **exactly** day N after install (N = 1, 3, 7, 14, 30). Not cumulative: a player who skips day 7 but plays on day 14 counts for D14 only. For "came back at least once by day N", see Returned by DN. See [Player Lifecycle](reporting/player-lifecycle.md).  

**DAU (Daily Active Users)**  
The total number of unique players who opened the game on a specific day, consisting of both new installs and returning users.   

**Demo-to-FullGame CVR %**  
The share of demo players who later launched the full game. See [Demo → Full Game Conversion](reporting/demo-conversion.md).

**Direct**  
A user who was not exposed to any advertising campaign and has no referrer, but accessed the store directly (e.g., by typing the URL or using a bookmark).

**DLC Activations (Units / Unique)**  
The first time the game detects a player's DLC entitlement. Units count every DLC a player activated; Unique counts purchases, so an edition and the packs unlocked with it count once. See [DLC Tracking](reporting/dlc.md).

**DLC Installs**  
The number of installs of downloadable content (DLC) for a game.

## E

**eCPI**  
Effective Cost Per Install; cost divided by all installs, paid and organic. CPI uses paid installs only.

**eCPWL (Effective Cost Per Wishlist)**  
Campaign cost divided by all Steam wishlists, paid and organic. It credits spend with the organic lift campaigns often create. See [Wishlist Insights](reporting/wishlist-insights.md).

**Engaged Visits**  
A visit of at least 10 seconds, or one that includes two or more page views, or triggers at least one event like button click or scroll down. It replaces bounce rate to provide a more accurate measure of meaningful user interactions on a website.

**Estimated CPI**  
The estimated cost per install of a game, calculated based on various data sources and predictive models.

**Event Timestamp**  
The specific time at which an event or action, such as a user interaction or conversion, occurs.

## F

**F2P (Free-to-Play)**  
A game that is free to download and earns revenue from in-game purchases or memberships. TRACKS measures F2P titles through accounts, first gameplay and purchase events. See [TRACKS for Free-to-Play Games](support/free-to-play.md).

## G

**Game Open Event**  
The specific user action used to verify active in-game engagement and link behavior back to media channels.

**GCP**  
Google Cloud Platform; a suite of cloud computing services offered by Google for building, testing, and deploying applications.

## H

**Hybrid-hosted**  
The TRACKS deployment model: the services and per-player data run in your own Google Cloud project, and only aggregated results reach the TRACKS Reporting Suite. See [Architecture](support/architecture.md).

## I

**Impressions**  
The number of times an advertisement is displayed to users, regardless of whether it was clicked or not. One impression is counted each time the ad appears on a user’s screen.

**Inactive Players (30d+)**  
Players seen so far who have had no game session in the last 30 days, on a given date. A daily snapshot: never add it up across dates. See [Player Lifecycle](reporting/player-lifecycle.md).

**Influencer / Streamer Analytics Metrics**  
Metrics related to the performance and impact of content created by influencers or streamers, such as engagement rates and audience reach.

**Install CVR%**  
The percentage of website visitors who ultimately installed or purchased the game — calculated as installs divided by website visitors.

**IP Address**  
A unique string of numbers separated by periods (IPv4) or colons (IPv6) that identifies a device on a network.

## J

## K

## L

## M

**Matured Installs 30d**  
Installs that are at least 30 days old, so their first month (days 1 to 30 after install) is over. It is the eligibility rule and the baseline for Churn Rate and Return Rate; the activity checked is still days 1 to 30 after install.

**Month-2 Return %**  
The share of installs at least 60 days old that played at least once on days 31 to 60 after install. See [Player Lifecycle](reporting/player-lifecycle.md).

**Markov Chain**  
A statistical model used to predict future events based on the probabilities of previous events, often applied in attribution modeling.

**Marketing Mix Modelling**  
A statistical technique used to estimate the impact of various marketing activities on sales and other business outcomes.

**MAU (Monthly Active Users)**  
The total count of unique players who opened the game at least once within the last 30 days.

**Media Metrics**  
Metrics that assess the performance of media placements, including impressions, clicks, and engagement rates.

**Modeled Installs**  
Estimates of the number of installs based on predictive models, which may use historical data and other variables.

## N

## O

**Organic Installs**  
Game installs that occur without being driven by paid advertising. These installs typically result from users discovering the game through search, word of mouth, platform features (e.g., Steam discovery) or other unpaid sources.

## P

**Paid Installs**  
New game installations that are directly attributed to a specific advertising or marketing campaign, measured and verified through Tracks Attribution.

**Paid Wishlists**  
The part of Total Wishlists credited to paid channels. See [Wishlist Insights](reporting/wishlist-insights.md).

**Platform**  
The system on which a game is played, such as PC, PlayStation, Xbox or Switch.

**Pixel Lead**  
A user who was tracked and attributed through a pixel-based tracking method, usually by placing a tracking pixel on a webpage or in an ad to record actions such as clicks, views, or conversions.

**Pixel Purchase**  
A purchase event triggered through the TRACKS platform by sending a postback. This allows accurate attribution of user purchases to the corresponding advertising campaign and helps the platform in the learning process.

## Q

## R

**Reactivated Player**  
A player who returns to the game after 30 or more full days without playing (31 or more days between active days), at any point in their life. Each such return counts as a reactivation. A reactivation does not change the player's first-month churn label.

**Referrer**  
The source (such as a website, ad, or platform) that directed a user to a particular page or store, typically captured via HTTP headers or URL parameters.

**Reporting API**  
A read-only HTTP API that returns your TRACKS performance, attribution and player-lifecycle data as JSON or CSV, served from your own Google Cloud project. See [Reporting API](reporting/api.md).

**Return Rate % (30d Lookback)**  
The share of Matured Installs (at least 30 days old) that played at least once on days 1 to 30 after the install day. Return Rate and Churn Rate add up to 100%. Not the same as Share of Returning Players.

**Returned by D1 / D3 / D7 / D14 / D30**  
Cumulative retention: the share of installs at least N days old that played at least once on days 1 to N after install. Returned by D30 checks the same days as Return Rate %; it waits until day 30 is over, so the newest day of installs appears one day later.

**Returning Players**  
Distinct players in the date range who played on at least one day after their install day. Players with no install record (for example, installed before tracking started) always count as returning.

**ROAS (Return on Ad Spend)**  
A metric that measures the revenue generated from advertising campaigns relative to the amount spent on those campaigns.

## S

**Share of Reactivated Players %**  
Reactivated players ÷ distinct players active in the date range.

**Share of Returning Players %**  
Returning players ÷ distinct players active in the date range: how many of the people who played were not on their first day only. It covers your whole player base, not only new installs, so it is usually much higher than Return Rate %.

**Strategy**  
The overall plan or approach used to achieve marketing objectives, including the selection of audiences, channels, targeting, and creative elements.

**Storefront**  
The digital marketplace where a game or application is sold, such as Steam, PSN, Microsoft Store or eShop.

**Steam UTM Conversions**  
Wishlists and purchases that Steamworks' UTM report credits to visits that arrived with UTM tags. A sample, not all of your traffic. See [Wishlist Insights](reporting/wishlist-insights.md).

**Steam Wishlist**  
A feature on Steam that allows users to save games they are interested in and receive notifications about their release or discounts.

**Steamworks Metrics**  
Metrics provided by Steamworks, the set of tools and services used by developers to manage their games on Steam.

## T

**Target**  
The specific demographic or behavioral characteristics that a marketing campaign aims to reach.

**Target Audience**  
The group of consumers that a marketing campaign is designed to engage, based on their interests, demographics, and behavior.

**Targeting**  
The process of identifying and reaching specific segments of the audience that are most likely to respond to a marketing message.

**Total Installs**  
The total count of players who downloaded and opened the game for the first time within the selected date range, accumulating both paid (attributed) and organic installs.

## U

**Unified Marketing Measurement**  
A comprehensive approach to measuring and analyzing marketing performance across various channels and touchpoints.

**User ID**  
A unique identifier assigned to each user to track their interactions and activities across different platforms and services.

**UTM**  
Urchin Tracking Module; parameters added to URLs to track the performance of marketing campaigns in web analytics.

## V

**View**  
An instance in which a user sees content such as a video ad, page, or media asset. A 'view' typically implies that the content was rendered and visible on the user’s screen, and in the case of video, often meets minimum playtime and audibility criteria: 

* Meta: 3-second video views
* TikTok: video plays (starts)
* Google Ads / YouTube: TrueView views (30 seconds, the full ad if shorter, or a click)
* Reddit: video starts (on some accounts, Reddit's own view metric)
* Snapchat: 2-second video views
* X: 2 seconds with at least 50% of the video in view
* DV360: depends on your setup (TrueView views or video starts)
* Gateway: 25% video watched

Each platform defines a view differently, so don't add video views up across channels.
 
## W

**WAU (Weekly Active Users)**  
The total count of unique players who opened the game at least once within the last 7 days.

**Week-2 Return %**  
The share of installs at least 14 days old that played at least once on days 8 to 14 after install.

**Web Analytics Metrics**  
Metrics used to evaluate the performance of a website, including metrics such as page views, session duration, and bounce rate.

**Web Conversions**  
The number of completed actions on a website that align with marketing goals, such as purchases or sign-ups.

**Web Conversions CVR%**  
The percentage of website visitors who completed a desired action, such as clicking a 'Buy Now' button or signing up — calculated as conversions divided by total website visitors.

**Web Visits**  
Sessions on your website, as counted by GA4.

## X

## Y

## Z




