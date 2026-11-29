# Feasibility and Economics for a Syria-Resident Individual Developer: Building, Publishing and Earning from a Mobile App (status as of 29 Nov 2026)

> **How these notes were made, and their limits (read first).** Every finding below comes from web-search result summaries. Direct page fetches failed for every host tried (support.google.com, unblocksyria.com, codrex.co, newarab.com, karamshaar.com): their DNS lookups are blocked in this session. The Exa connector also failed to connect. The shared web-search budget then ran out before searches on Telegram Mini Apps, MVP cost/time ranges, Syria OS share, electricity and internet, NGO programs, Expo pricing and ChatGPT/Claude country lists could run. So quoted numbers and wording are "as reported by the cited page via search", and each should be re-checked on the live page before the final report relies on it.
> **Labels:** [OFFICIAL] = government notice or platform documentation; [LEGAL] = law-firm or think-tank analysis; [NEWS] = media report; [INDUSTRY] = benchmark report from a data or analytics company; [VENDOR] = commercial blog or marketing; [TRACKER] = community-run status tracker, forum or user reports (anecdotal); [SPECULATIVE] = forecast.

## 1. Sanctions and legal status as of late 2026, and whether it changed Syria's status in Google/Apple services

### Takeaway
US comprehensive sanctions on Syria are gone. The steps were: OFAC GL 25 (23 May 2025); EO 14312 (signed 30 Jun 2025, effective 1 Jul 2025); the Syrian Sanctions Regulations removed from the CFR (final rule 25 Aug 2025); the Caesar Act repealed in the FY2026 NDAA (signed about 18 Dec 2025); and the State Sponsor of Terrorism (SST) designation rescinded effective 24 Aug 2026. The EU lifted its economic sanctions on 28 May 2025, and the UK lifted most of its sanctions on 6 Mar and 24 Apr 2025. What remains is list-based sanctions (Assad network, Captagon, ISIS/al-Qaeda), EAR end-use/end-user controls, and further export-control easing that was still only "expected" as of Aug 2026.

Platform status has lagged behind the law:
- **Changed:** Google's ad products removed Syria from their country-restriction lists (Aug 2025, official). The Play Store became reachable without VPN (Jan 2026, Syrian ministry). GitHub restored access (official).
- **Still unavailable in reports through Sep–Oct 2026:** payments-linked services such as the Play merchant/paid-content system, Google Pay, Apple App Store purchases, PayPal, Wise, Payoneer, Upwork and Stripe-billed tools.

### Cited Findings

#### United States: sanctions
- [OFFICIAL] **23 May 2025:** OFAC issued Syria General License 25. It authorizes transactions previously prohibited under the Syrian Sanctions Regulations. It does not authorize transactions with SDN-listed persons other than those in its Annex. — [OFAC, "Issuance of Syria General License", 23 May 2025](https://ofac.treasury.gov/recent-actions/20250523_33); [OFAC, FAQs for Syria GL 25](https://ofac.treasury.gov/media/934311/download?inline=)
- [OFFICIAL] **30 Jun 2025:** EO 14312 "Providing for the Revocation of Syria Sanctions" was signed, effective 1 Jul 2025.
  - It revoked the six executive orders that formed the foundation of the Syria sanctions program and terminated the underlying national emergency.
  - Sanctions remain on Bashar al-Assad and associates, human-rights abusers, Captagon traffickers and certain other actors. The order amended EO 13894 to keep these measures.
  - Sources: [White House, 30 Jun 2025](https://www.whitehouse.gov/presidential-actions/2025/06/providing-for-the-revocation-of-syria-sanctions/); [Federal Register, published 3 Jul 2025, doc. 2025-12506](https://www.federalregister.gov/documents/full_text/html/2025/07/03/2025-12506.html); [OFAC FAQs added 30 Jun 2025](https://ofac.treasury.gov/faqs/added/2025-06-30)
- [OFFICIAL] **25 Aug 2025:** The Syrian Sanctions Regulations were removed from the CFR by a final rule. OFAC now files Syria under "Syria Sanctions – Inactive and Archived". GL 25 can still be relied on where needed for authorizations under other programs, such as the Global Terrorism Sanctions Regulations. — [OFAC, Syria Sanctions – Inactive and Archived](https://ofac.treasury.gov/sanctions-programs-and-country-information/syria-sanctions-inactive-and-archived); [OFAC-hosted Tri-Seal overview, updated Aug 2026](https://ofac.treasury.gov/media/934736/download?inline=)
- [OFFICIAL/LEGAL/NEWS] **Caesar Act repeal, FY2026 NDAA:**
  - Final Senate vote 17 Dec 2025; signed and in effect 18 Dec 2025 per most sources.
  - The repeal section is cited as §8369 by Just Security and Covington's Global Policy Watch, but as §6211 by Curtis. This discrepancy is unresolved.
  - There is no mandatory snapback. The President "may consider" targeted sanctions under other authorities if Syria fails set conditions for two consecutive reporting periods.
  - The NDAA did not itself change the SST designation.
  - Sources: [Just Security](https://www.justsecurity.org/125619/removing-syria-state-sponsor-terrorism-designation/); [Global Policy Watch (Covington), Dec 2025](https://www.globalpolicywatch.com/2025/12/new-sanctions-authorities-in-the-fy-2026-ndaa/); [Curtis](https://www.curtis.com/our-firm/news/u-s-repeals-the-caesar-act-in-latest-move-to-ease-syria-sanctions); [Senate Foreign Relations Committee (Shaheen), Dec 2025](https://www.foreign.senate.gov/press/dem/release/icymi-shaheen-secures-repeal-of-caesar-act-sanctions-on-syria-in-annual-defense-bill); [Wikipedia, FY2026 NDAA](https://en.wikipedia.org/wiki/National_Defense_Authorization_Act_for_Fiscal_Year_2026); [Al Jazeera, 11 Dec 2025](https://www.aljazeera.com/news/2025/12/11/us-congress-advances-bill-to-nix-caesar-act-sanctions-on-syria)
  - Conflicting dates: [The National](https://www.thenationalnews.com/news/us/2025/12/10/syria-caesar-act-repeal/) has the headline "Trump signs bill…" under a URL dated 10 Dec 2025. [SANA](https://sana.sy/en/politics/2284409/) dates Senate approval to October 2025, which probably refers to an earlier Senate version.
- [OFFICIAL] **Tri-Seal Advisory** "Sanctions and Export Controls Relief for Syria" from State, Commerce and Treasury:
  - Updated Dec 2025 to reflect the Caesar repeal, and re-posted 9 Mar 2026.
  - Updated again 24 Aug 2026.
  - Sources: [State Dept PDF, Dec 2025](https://www.state.gov/wp-content/uploads/2025/12/updated-Advisory-for-Syria-Final.pdf); [State Dept PDF, re-posted 9 Mar 2026](https://www.state.gov/wp-content/uploads/2026/03/Advisory-for-Syria-3.9.26.pdf); [State Dept PDF, 24 Aug 2026](https://www.state.gov/wp-content/uploads/2026/08/20260824-Advisory-for-Syria-State-Final-1.pdf); [Karam Shaar, Syria Sanctions Monitor Issue 4](https://karamshaar.com/our-work/sanctions-program/syria-sanctions-monitor-issue-4/) (notes the advisory was amended after the repeal)
- [OFFICIAL] **SST rescission:**
  - 8 Jul 2026: the President announced his intent to rescind and certified to Congress that Syria had not supported international terrorism in the preceding six months.
  - The Secretary of State rescinded the designation effective 24 Aug 2026, after the 45-day congressional notification period.
  - The Federal Register notice was published 31 Aug 2026 (91 FR 55965). It cancels the 29 Dec 1979 determination.
  - At the same time, State revoked HTS's SDGT designation and OFAC removed HTS from the SDN List.
  - Sources: [Federal Register, 31 Aug 2026](https://www.federalregister.gov/documents/2026/08/31/2026-17653/rescission-of-the-state-sponsor-of-terrorism-determination-regarding-syria); [CRS Insight IN12712](https://www.congress.gov/crs-product/IN12712); [FDD, 25 Aug 2026](https://www.fdd.org/analysis/2026/08/25/us-rescinds-syrias-designation-as-a-state-sponsor-of-terrorism/); [US Treasury press release sb0612, "Treasury and State Departments Deliver Additional Sanctions Relief on Syria" (date not captured)](https://home.treasury.gov/news/press-releases/sb0612); [State Dept, Syria Sanctions page](https://www.state.gov/syria-sanctions)
- [OFFICIAL] **25 Sep 2026:** A follow-on rule on the Terrorism List Governments Sanctions Regulations was published. Its content was not reviewed; it presumably removes Syria from those regulations. — [Federal Register, 25 Sep 2026](https://www.federalregister.gov/documents/2026/09/25/2026-19657/terrorism-list-governments-sanctions-regulations)

#### United States: export controls (EAR)
- [OFFICIAL/LEGAL] What has been relaxed and what remains:
  - A Sept 2025 Commerce/BIS rule substantially relaxed controls on specified US-origin goods, software, technology, communications equipment and civil-aviation items.
  - The TSU (Technology and Software Unrestricted) exception was broadened for Syria.
  - All exports remain subject to the end-use/end-user controls in EAR Part 744.
  - Commentators note that licence requirements remain for "deemed exports" of CCL-controlled dual-use technology or source code to Syrian nationals, wherever they are.
  - The Aug 2026 advisory says "further regulatory adjustments to the Export Administration Regulations (EAR) are expected". Commentary expects Syria's removal from Country Group E (anti-terrorism licence relief) and a de minimis threshold change from 10% to 25%. These were expectations, not confirmed rules, in the sources seen.
  - Sources: [BIS, Syria export controls](https://www.bis.gov/licensing/country-guidance/syria-export-controls); [State Dept advisory, 24 Aug 2026](https://www.state.gov/wp-content/uploads/2026/08/20260824-Advisory-for-Syria-State-Final-1.pdf); [Holland & Knight, Aug 2026](https://www.hklaw.com/en/insights/publications/2026/08/a-new-sanctions-landscape-in-the-middle-east); [Mondaq, "Syria Sanctions Subside; Software, Cloud Service, And Other Export Concerns Remain"](https://www.mondaq.com/unitedstates/export-controls-trade-investment-sanctions/1690376/syria-sanctions-subside-software-cloud-service-and-other-export-concerns-remain); [Lexology alert on the Tri-Seal Advisory](https://www.lexology.com/library/detail.aspx?g=c579c416-3b4f-4d2a-9961-5683c176af48)

#### EU and UK
- [OFFICIAL] **EU:**
  - Political agreement 20 May 2025. Legal acts adopted per the Council press release of 28 May 2025; some sources date the acts 27 May.
  - All economic restrictive measures were lifted except those based on security grounds.
  - 24 entities were removed from the asset-freeze list, including the Central Bank of Syria.
  - Remaining individual listings were last extended to 1 Jun 2027.
  - Sources: [Council of the EU press release, 28 May 2025](https://www.consilium.europa.eu/en/press/press-releases/2025/05/28/syria-eu-adopts-legal-acts-to-lift-economic-sanctions-on-syria-enacting-recent-political-agreement/); [Council, Syria policy page](https://www.consilium.europa.eu/en/policies/syria/)
- [LEGAL] **UK:** On 6 Mar and 24 Apr 2025 the UK lifted most of its Syria sanctions, including trade sanctions and asset freezes on the government, banking, energy and aviation sectors. At the time of writing (2025), HTS and Ahmed al-Sharaa remained subject to UK measures; later status was not checked. — [Covington, May 2025](https://www.cov.com/en/news-and-insights/insights/2025/05/us-substantially-eases-sanctions-on-syria-eu-and-uk-authorities-pursue-similar-actions); [Freshfields (2025)](https://www.freshfields.com/en/our-thinking/blogs/a-fresh-take/what-does-the-us-eu-and-uk-easing-of-sanctions-on-syria-mean-for-companies-102kgix); [Baker McKenzie Sanctions blog (2025)](https://sanctionsnews.bakermckenzie.com/more-on-syria-sanctions-relaxation-us-and-eu/)

#### Effect on Google, Apple and developer tools
- [OFFICIAL] **Google ad products:**
  - The AdMob and AdSense policy change logs say: "In August 2025, the Understanding AdMob [AdSense] country restrictions page will be updated to reflect the removal of Syria from the US Office of Foreign Asset Control sanctions list."
  - AdMob's current restricted list covers Crimea, Cuba, the so-called DNR and LNR, Iran and North Korea. Syria is absent.
  - Google Ads also published "Update to United States Office of Foreign Asset Control Sanctions list (August 2025)"; its content was not read.
  - Sources: [AdMob policy change log](https://support.google.com/admob/answer/9391084); [AdSense policy change log](https://support.google.com/adsense/answer/9336650?hl=en); [Understanding AdMob country restrictions](https://support.google.com/admob/answer/6163675?hl=en); [Google Ads policy update, Aug 2025](https://support.google.com/adspolicy/answer/16489352?hl=en)
- [NEWS; Syrian government statement] **17 Jan 2026:** Communications Minister Abdulsalam Haykal said on X that many users could now reach the Google Play Store without a VPN, and that most Google platforms would follow nationwide within weeks. He said each service needs legal and procedural approvals, then technical changes, testing and a phased launch. — [Middle East Monitor, 17 Jan 2026](https://www.middleeastmonitor.com/20260117-google-services-resume-in-syria-after-years-long-ban-under-assad-regime/); [SANA (Jan 2026)](https://sana.sy/en/syria/2290992/); [Anadolu Agency (Jan 2026)](https://www.aa.com.tr/en/middle-east/google-services-resume-in-syria-after-years-long-ban-under-assad-regime/3802701)
- [TRACKER] Gemini's country-level restriction for Syria was lifted in Sept 2026; some other services were "still under review". — [ComeSyria, "Which apps work in Syria"](https://comesyria.com/en/guides/which-apps-work-in-syria)
- [TRACKER] **UnblockSyria register** (volunteer-run):
  - Tracks 986 services. As of 22 Aug 2026, 474 were fully blocked, including ChatGPT, PayPal, Google Gemini (before the Sept lift) and TikTok.
  - It argues the SST designation never obliged any company to block Syrian users.
  - Tallies: Google 16 services closed / 24 open; Apple 2 closed / 13 open.
  - Apple Music came back in July 2026 without outreach. Apple Pay is still blocked. Google Pay is blocked as of 22 Sep 2026.
  - Its page statuses sometimes contradict each other.
  - Sources: [UnblockSyria, "Syria Off the U.S. Terror List: What It Changes for Blocked Services"](https://unblocksyria.com/en/articles/syria-sst-removal-what-it-changes); [UnblockSyria, Google Pay](https://unblocksyria.com/en/services/google-pay)
- **GitHub:**
  - [OFFICIAL] GitHub announced it was "moving promptly to lift restrictions on developers in Syria, enabling normal account functionality and access to GitHub Copilot" after new US trade rules (post date not captured; 2025). — [GitHub Blog](https://github.blog/company/github-is-enabling-broader-access-for-developers-in-syria-following-new-government-trade-rules/)
  - [TRACKER] User reports in Jan 2026 said private repos, Actions, Copilot and Codespaces were still blocked for some accounts. UnblockSyria (Aug 2026) rates Copilot "limited": the web version shows a regional block page. — [GitHub Community Discussion #183674 (Jan 2026)](https://github.com/orgs/community/discussions/183674); [UnblockSyria, Copilot](https://unblocksyria.com/en/services/copilot)
- [TRACKER] Cursor (AI code editor) is "partly" usable as of 7 Oct 2026. Cursor reportedly said its payments run through Stripe, so access depends on whether Stripe supports Syria; this was not verified with Cursor. — [UnblockSyria, Cursor](https://unblocksyria.com/en/services/cursor)
- [TRACKER] A third-party compliance checklist makes two points. First, the end of US sanctions (EO 14312, 1 Jul 2025; SST removal, 24 Aug 2026) is a separate question from Apple's and Google's own storefront restrictions. Second, SDN screening and the OFAC 50% rule still apply. — [GitHub PR #967, mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance/pull/967)

#### Status snapshot of services relevant to a developer (latest dated evidence)
| Service | Status for Syria residents (latest evidence) | Evidence type and date | Source |
|---|---|---|---|
| Google Play Store (download free apps) | Reachable without VPN for many users | Syrian minister, 17 Jan 2026 | [MEMO](https://www.middleeastmonitor.com/20260117-google-services-resume-in-syria-after-years-long-ban-under-assad-regime/) |
| Play Console, existing account (free apps) | Works; published apps load | TRACKER, 23 Sep 2026 | [UnblockSyria](https://unblocksyria.com/en/services/google-play-console) |
| Play Console, new registration with Syria as the country | Fails at the payments-profile step; Syria not offered as a country | TRACKER, 23 Sep 2026 | [UnblockSyria](https://unblocksyria.com/en/services/google-play-console) |
| Syrian users buying paid apps or IAP on Play | Reportedly excluded at account-country level | TRACKER citing Google support, Sep 2026 | [UnblockSyria](https://unblocksyria.com/en/services/google-play-console) |
| AdMob/AdSense country restriction | Syria removed from restriction list | OFFICIAL change log, Aug 2025 | [AdMob change log](https://support.google.com/admob/answer/9391084) |
| AdSense payouts to Syria | "Blocked"; Syria missing from payout lists | TRACKER, 2026 | [UnblockSyria](https://unblocksyria.com/en/services/google-adsense) |
| Apple Developer Program (Syria residents) | Unconfirmed; Apple says enrollment may be unsupported in some regions because of sanctions or other restrictions | OFFICIAL (generic wording) | [Apple Developer Help](https://developer.apple.com/help/account/membership/program-enrollment/) |
| Apple App Store purchases with a Syrian account | "Not available in this country or region" (iCloud+ test) | TRACKER, 17 Jul 2026 | [UnblockSyria](https://unblocksyria.com/en/services/apple-app-store) |
| PayPal | Not available; restoration requests declined Mar and Aug 2026 | VENDOR/TRACKER, Aug 2026 | [nsave](https://www.nsave.com/article/is-paypal-available-in-syria); [UnblockSyria](https://unblocksyria.com/en/services/paypal) |
| Wise | Not supported; review refused 7 Sep 2026 | TRACKER | [UnblockSyria](https://unblocksyria.com/en/services/wise) |
| Payoneer | Not supported (as of Jul 2026) | VENDOR, plus older Payoneer page | [nsave](https://www.nsave.com/article/what-payment-methods-are-available-in-syria) |
| Upwork | Blocked (as of 9 Aug 2026) | TRACKER | [UnblockSyria](https://unblocksyria.com/en/services/upwork) |
| Visa/Mastercard in Syria | First international transactions late Aug 2026; not yet nationwide | NEWS (AP), 27 Aug 2026 | [KELO/AP](https://kelo.com/2026/08/27/visa-mastercard-launch-international-card-payments-in-syria-after-us-lifts-terrorism-designation/) |
| SWIFT | First post-war transfer 15 Jun 2025 | NEWS (Reuters), 19 Jun 2025 | [RTÉ](https://www.rte.ie/news/business/2025/0619/1519311-syrias-first-global-swift-transfer-since-war/) |
| GitHub / Copilot | Restored officially; Copilot still partial in practice | OFFICIAL 2025; TRACKER Aug 2026 | [GitHub Blog](https://github.blog/company/github-is-enabling-broader-access-for-developers-in-syria-following-new-government-trade-rules/); [UnblockSyria](https://unblocksyria.com/en/services/copilot) |
| ChatGPT | Blocked (as of 22 Aug 2026) | TRACKER | [UnblockSyria](https://unblocksyria.com/en/articles/syria-sst-removal-what-it-changes) |
| Gemini | Country restriction lifted Sep 2026 | TRACKER | [ComeSyria](https://comesyria.com/en/guides/which-apps-work-in-syria) |

### Inferences
- Since 1 Jul 2025, and more clearly since 24 Aug 2026, US law no longer stops Google or Apple from contracting with, or paying, ordinary (unlisted) Syria-resident developers. The remaining obstacles look like platform-level business and compliance decisions (payment processors, tax and banking rails, risk policy), plus residual list screening and EAR end-use rules. This fits the tracker pattern of services returning one product at a time.
- The SST rescission is only three months old, and the BIS follow-up rule was still "expected" in the latest advisory seen. Platform status may change within weeks or months. The final report should date-stamp every status and advise readers to re-check the official pages.
- For an individual building ordinary consumer apps with standard public tools, export controls are unlikely to be the binding constraint. This is not verified, and companies handling controlled technology should take legal advice.

### Gaps
- The full text of the 24 Aug 2026 Tri-Seal Advisory was not read, so its software- and cloud-specific wording is unconfirmed. It is also unconfirmed whether BIS published the expected post-SST EAR rule (Country Group E change) by Nov 2026.
- UK status of the HTS and al-Sharaa designations after 2025 was not verified.
- The NDAA section number for the Caesar repeal (§8369 vs §6211) is unresolved.
- No official Google or Apple statement was found that explicitly addresses Syria-resident developers after the sanctions changes.

## 2. Google Play: developer registration, merchant selling, AdMob payouts, onboarding rules, and 2026 Android developer verification

### Takeaway
This research found no Google announcement that Syria is now a supported location for Play Console developer or merchant registration. The official country table exists, but it could not be read.

The latest specific evidence is a community tracker dated 23 Sep 2026. It reports that:
- existing Syrian developer accounts work for free apps;
- new registrations from Syria fail at the required payments-profile step;
- Syria is not offered as a payments-profile country;
- Google Play support said Syria is excluded at the account-country level, so Syrian users cannot buy paid apps or in-app items.

AdMob and AdSense removed Syria from their country-restriction lists (official, Aug 2025). Whether earnings can actually be paid out to Syria is unconfirmed, and the tracker says AdSense payouts remain blocked.

Onboarding rules for any new personal account: a one-time US$25 fee, identity verification, and a closed test with at least 12 testers opted in for 14 consecutive days.

Android developer verification began enforcement on 30 Sep 2026 in Brazil, Indonesia, Singapore and Thailand. Global expansion is planned for 2027.

### Cited Findings

#### Official Google rules for registration and merchants
- [OFFICIAL] The page "Supported locations for developer and merchant registration" has a per-country table with three columns: developer registration, merchant registration and default currency. Some locations are developer-only, which means they cannot sell paid apps or IAP; Afghanistan, Andorra and Angola appear this way in search snippets. Syria's row could not be viewed. — [Play Console Help 9306917](https://support.google.com/googleplay/android-developer/answer/9306917?hl=en)
- [OFFICIAL] Merchant eligibility:
  - "If you're legally able to do business in a supported country and agree to that country's Google Payments Terms of Service, you can register as a merchant for that country."
  - The business country of a payments profile cannot be changed.
  - The payout bank account must be in the same country as the payments profile.
  - Default currency follows the payments-profile location.
  - Sources: [Play Console Help 9306917](https://support.google.com/googleplay/android-developer/answer/9306917?hl=en); [Create a payments profile, Play Console Help](https://support.google.com/googleplay/android-developer/answer/7161426?hl=en); [Create a payments profile, Google payments center help](https://support.google.com/paymentscenter/answer/7161426?hl=en)
- [OFFICIAL] Buyer side:
  - Customers must also be in supported locations to buy.
  - Country targeting follows the country of the user's Google Play account, not their physical location.
  - Google's paid-content availability page did not show Syria in retrieved snippets. Its visible Middle East entries include Egypt, Jordan, Lebanon and Saudi Arabia, though that was for ebooks and audiobooks.
  - Sources: [Play Console Help 9306917](https://support.google.com/googleplay/android-developer/answer/9306917?hl=en); [Distribute app releases to specific countries/regions](https://support.google.com/googleplay/android-developer/answer/7550024?hl=en); [Supported locations for distribution to Google Play users](https://support.google.com/googleplay/android-developer/answer/10532353?hl=en); [Country availability for Google Play apps & digital content](https://support.google.com/googleplay/answer/2843119?hl=en); [Paid app availability](https://support.google.com/googleplay/answer/143779?hl=en-GB)
- [OFFICIAL] Payments policy:
  - Google's FAQ says the requirement to use Google Play's billing system does not apply in countries where that billing system is unavailable, and that Google aims to expand support over time.
  - Outside the app, developers "are free to communicate with users about alternative purchase options". Inside the app, steering to non-Play payment is generally barred unless an exception applies.
  - Formal alternative-billing programs exist only for the EEA, Australia, Brazil, India, Indonesia, Japan, South Africa, South Korea, the US and the UK.
  - Sources: [Understanding Google Play's Payments policy](https://support.google.com/googleplay/android-developer/answer/10281818?hl=en); [Learn about Google Play & alternative billing systems](https://support.google.com/googleplay/answer/11174377?hl=en); [Alternative billing for US users](https://support.google.com/googleplay/android-developer/answer/16497028)
- [OFFICIAL] Registration basics:
  - One-time fee of US$25, paid by credit or debit card (Mastercard, Visa, American Express). Prepaid cards are not accepted, and card acceptance varies by location.
  - A valid government ID and a card in the developer's legal name may be required. The fee is not refunded if the information proves invalid.
  - There are personal and organization account types; personal accounts must meet the testing requirement before production.
  - Sources: [Play Console Help (Arabic), "Get started with Play Console"](https://support.google.com/googleplay/android-developer/answer/6112435?hl=ar); [Required information to create a Play Console developer account](https://support.google.com/googleplay/android-developer/answer/13628312?hl=en)
  - [VENDOR] Organization accounts need a D-U-N-S number (secondary sources). — [Salla help center (Arabic)](https://help.salla.sa/article/%D8%A5%D9%86%D8%B4%D8%A7%D8%A1-%D8%AD%D8%B3%D8%A7%D8%A8-%D9%85%D8%B7%D9%88%D8%B1-%D8%AC%D9%88%D8%AC%D9%84-google-play-developer-account/ubmciepmjfeaizhfz8aik3z5)
- [OFFICIAL] Testing requirement (current; no 2026 change found):
  - Personal accounts created after 13 Nov 2023 must run a closed test with at least 12 testers opted in continuously for the 14 days before applying for production access.
  - The days must be consecutive, and testers who leave before 14 days don't count.
  - Review usually takes 7 days or less, and Google may ask the developer to continue testing.
  - [TRACKER] The threshold was 20 testers and was cut to 12 in Dec 2024.
  - Sources: [App testing requirements for new personal developer accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en); [Community guide, "Everything about the 12 testers requirement"](https://support.google.com/googleplay/android-developer/community-guide/255621488/everything-about-the-12-testers-requirement?hl=en)

#### AdMob payouts (official)
- [OFFICIAL] Payout rules:
  - Wire transfer is offered only in a limited number of countries, with no date for expansion.
  - The payout bank must be in the same country as the payments address.
  - "If a form of payment is not shown in your 'Add payment method' page, then it's not available in your country."
  - Depending on address, options can include check, EFT, SEPA, wire, Western Union Quick Cash and PayPal Hyperwallet (specific countries only).
  - For embargoed locations, AdMob says publishers won't be eligible to receive payment for earnings already accrued.
  - Sources: [AdMob, Receive payments by wire transfer](https://support.google.com/admob/answer/3372975?hl=en); [AdSense Payments FAQs](https://support.google.com/adsense/answer/7164701?hl=en); [AdMob, Select your form of payment](https://support.google.com/admob/answer/2772229?hl=en); [AdSense, Western Union Quick Cash](https://support.google.com/adsense/answer/2850006?hl=en); [Understanding AdMob country restrictions](https://support.google.com/admob/answer/6163675?hl=en)

#### Android developer verification (official)
- [OFFICIAL] Timeline:
  - Announced Aug 2025.
  - Mar 2026: rolled out to all developers in Play Console and the new Android Developer Console.
  - Aug 2026: developer APIs, limited-distribution accounts and a power-user "advanced flow".
  - 30 Sep 2026: user protections went live "for participating stores" in Brazil, Indonesia, Singapore and Thailand, on certified devices running Android 8 (API 26) or later. One help page lists only three of those countries in one passage.
  - Developers not registered by then lose new installs in those regions. Installing with adb or through the advanced flow still works.
  - 2027: extension to all apps on certified devices worldwide. One Google post reportedly indicates January 2027; verify.
  - Sources: [Android Developers, Developer verification](https://developer.android.com/developer-verification); [Guides](https://developer.android.com/developer-verification/guides); [Android Developers Blog, Mar 2026: rolling out to all developers](https://android-developers.googleblog.com/2026/03/android-developer-verification-rolling-out-to-all-developers.html); [Blog, Mar 2026: "Balancing openness and choice with safety"](https://android-developers.googleblog.com/2026/03/android-developer-verification.html); [Blog, Jun 2026: "Building a safer ecosystem together"](https://android-developers.googleblog.com/2026/06/android-developer-verification.html); [Blog, "Expanding Android developer verification in 2027"](https://developer.android.com/blog/posts/android-developer-verification-2027); [Blog, Aug 2025: "A new layer of security for certified Android devices"](https://android-developers.googleblog.com/2025/08/elevating-android-security.html); [Android Developer Console Help 16561738](https://support.google.com/android-developer-console/answer/16561738?hl=en); [Android Help 17065026](https://support.google.com/android/answer/17065026)
- [OFFICIAL] Account types:
  - **Full distribution:** one-time US$25 fee; may require a government ID and a payment method in the developer's legal name. The fee is not refunded if the information is invalid.
  - **Limited distribution:** "completely free", "no additional verification requirements… you do not need to provide a government ID"; apps can go to up to 50 authorized devices (raised from 20).
  - Sources: [Developer verification FAQ](https://developer.android.com/developer-verification/guides/faq); [Register for limited distribution](https://developer.android.com/developer-verification/guides/limited-distribution); [Limited distribution accounts, Android Developer Console Help](https://support.google.com/android-developer-console/answer/17131204); [Get started with an Android Developer Console account](https://support.google.com/android-developer-console/answer/16604405?hl=en)

#### Syria-specific reports (not official)
- [TRACKER] UnblockSyria, as of 23 Sep 2026:
  - The Play Console works "partly". A developer signed in from Syria and the home page loaded with their published apps.
  - A new developer account could not be completed from Syria, because registration requires a payments profile and that step failed. Syria was not offered in the country list when setting up a payments profile.
  - In Sept 2026, Google Play Developer Support reportedly confirmed that Syria is excluded at the account-country level, so Syrian users cannot buy paid content or make in-app purchases.
  - Requests for a formal review were redirected to Play Console feedback, and a promised two-business-day reply window passed.
  - A Play Pass purchase from a Syrian mobile connection with an international card failed. This was inferred from a payment report, without a screenshot.
  - Sources: [UnblockSyria, Google Play Console](https://unblocksyria.com/en/services/google-play-console); [UnblockSyria, Google Play](https://unblocksyria.com/en/services/google-play)
- [TRACKER] UnblockSyria lists AdSense as "blocked", saying Syria is missing from payout country lists. It also reports that Google Business Profile support said in writing that businesses in Syria cannot create or manage profiles. — [UnblockSyria, AdSense](https://unblocksyria.com/en/services/google-adsense); [UnblockSyria, Google Business Profile](https://unblocksyria.com/en/services/google-business-profile)
- [VENDOR/SPECULATIVE; older, 2025] ClefinCode (c. late 2025) claimed Google's Help Center showed Syria was no longer a banned location, and that Syrian apps by local developers were appearing on Play. It speculated that registrations reopened around Sept 2025. Trendo (2025, promotional) claimed "full Play Store access". The Sep 2026 tracker reports contradict both. — [ClefinCode](https://clefincode.com/blog/global-digital-vibes/en/from-isolation-to-integration-sanctions-lifting-on-syria-the-global-rise-of-syrian-expertiseandmarketpotential); [Trendo](https://trendofmarketing.com/google-services-in-syria/)
- [VENDOR] A September 2026 guide on publishing to the stores from Syria exists. Its Syria-specific registration claims could not be retrieved. — [Codrex, "How to Publish an App to the Stores from Syria"](https://www.codrex.co/insights/publish-app-stores-syria/)

### Inferences
- **Best-evidence status, late Nov 2026** (moderate-to-low confidence, because it rests on a tracker and the official table could not be read):
  - (a) Publishing free apps from an existing account works.
  - (b) A new registration with Syria as the account and payments country is probably not possible yet.
  - (c) Selling paid apps, IAP or subscriptions as a Syria-based merchant is not possible.
  - (d) Syrian users cannot pay through Google Play.
- Even for a developer registered elsewhere, Google Play Billing cannot currently earn money from a Syrian audience. Realistic in-Syria revenue paths are ads (if payouts become available) and payments outside Play for physical goods and services. A legally registered developer outside Syria can monetize Gulf, European or US users under the normal rules.
- Google's exemption for countries where Play billing is unavailable might, in principle, allow other payment methods for Syrian users of digital goods. Do not rely on it until Google confirms in writing that Syria is on that list.
- Syria is not in the 2026 enforcement wave, so installing APKs from websites, Telegram or WhatsApp is unaffected there until the 2027 global expansion. After that, a Syria-based developer distributing outside Play will need one of these:
  - a verified full-distribution identity, which needs the $25 fee and a payment method and may hit the same country and payments blocker;
  - the free limited-distribution account, capped at 50 devices and suited to pilots or in-house B2B apps;
  - users going through the advanced flow.
- The 12-tester / 14-day closed test is achievable through local communities, since the Play Store is reachable in Syria, but it adds at least about 3 weeks to the first launch (14 days plus up to about 7 days of review).

### Gaps
- The live Syria row in Play Console Help 9306917 could not be read (support.google.com is unreachable in this session).
- Unknown: whether a Syria resident can open an AdMob account, and which payout method, if any, appears for a Syrian payments address.
- No official Google statement or news article on Play merchant support for Syria was found.
- Unknown: whether Syria counts as a country "where Google Play's billing system is unavailable" for the Payments-policy exemption.

## 3. Apple: Developer Program (US$99/year) and App Store storefront and payouts for Syria

### Takeaway
No official Apple page or announcement was found confirming either of these:
- that Syria-resident individuals can enroll in the Apple Developer Program;
- that Syria has an App Store storefront with paid purchases and payouts.

Apple's enrollment help says enrollment "may not be supported in certain regions, for example due to sanctions or other restrictions". In Sept 2025, Syria's ministry said Apple products and the App Store were "available again". But a July 2026 tracker reports that App Store purchases from Syria still fail with "not available in this country or region". As of late 2026, iOS is not a viable direct-monetization channel for a Syria-resident individual.

### Cited Findings
- [OFFICIAL] Membership requirements:
  - US$99 per year for individuals (third-party guides note the price and tax may vary by region).
  - An Apple Account with two-factor authentication, and legal age in the developer's region.
  - Fee waivers only for eligible nonprofits, accredited educational institutions and government entities.
  - Sources: [Apple Developer Program](https://developer.apple.com/programs/); [Apple Developer Help, Enrollment](https://developer.apple.com/help/account/membership/program-enrollment/); [Apple Developer News, "Membership Fee Waivers Now Available in More Countries" (Feb 2020, older)](https://developer.apple.com/news/?id=02032020a)
  - [VENDOR] Apple verifies the legal name and a street address, and PO boxes are not accepted (third-party guides, 2026). — [Adalo Studio, Apple Developer Program guide (2026)](https://studio.adalo.com/blog/apple-developer-program-guide); [Newly, Apple Developer Program enrollment](https://newly.app/how-to/apple-developer-program-enrollment)
- [OFFICIAL] Enrollment help warns that enrollment "may not be supported in certain regions, for example due to sanctions or other restrictions", and that enrollment in India is only available through the Apple Developer app. A community answer points to Exhibit A of Apple's terms as the list of countries where Apple does business; it was not retrieved. — [Apple Developer Help, Enrollment](https://developer.apple.com/help/account/membership/program-enrollment/); [Apple Community thread](https://discussions.apple.com/thread/255387069)
- [OFFICIAL] Apple's "Availability of Apple Media Services" page groups services by region, including a "Middle East and Türkiye" section. The retrieved snippets did not show Syria. — [Apple Support 118205](https://support.apple.com/en-us/118205)
- [NEWS; older, Sept 2025] Syria's Ministry of Communications and Information said Apple products and the official App Store were available again after sanctions eased. Channel8 reports the ministry cited a new US license exception, and that Apple noted Syria was still on the SST list at that time. — [The New Arab (Sept 2025)](https://www.newarab.com/news/apple-products-app-store-return-syria-amid-sanctions-lift); [Channel8](https://channel8.com/english/news/45464)
- [TRACKER] UnblockSyria, as of 17 Jul 2026:
  - The App Store is reachable in Syria with "limited functionality".
  - iCloud+ purchases are blocked with the alert "App Store is not available in this country or region".
  - Volunteers' repeated outreach to Apple has had no substantive response.
  - Apple Music returned in July 2026, and Apple Pay is still blocked.
  - Sources: [UnblockSyria, Apple App Store](https://unblocksyria.com/en/services/apple-app-store); [UnblockSyria, SST article](https://unblocksyria.com/en/articles/syria-sst-removal-what-it-changes)
- [SPECULATIVE; c. Dec 2025] "It's anticipated that in 2026 Apple will formally include Syria in its Developer Program regions." The same source admits no official Apple support document was available to cite. — [ClefinCode](https://clefincode.com/blog/global-digital-vibes/en/from-isolation-to-integration-sanctions-lifting-on-syria-the-global-rise-of-syrian-expertiseandmarketpotential)
- [VENDOR] A vendor page says Apple Developer accounts must be held in a supported jurisdiction, without saying whether Syria qualifies. — [Prolabtech](https://www.prolabtech.net/mobile-apps.html)

### Inferences
- Without a Syria storefront, users with Syrian Apple accounts cannot pay for apps or IAP. Without Syria among Apple's business countries and banking destinations, a Syria-resident individual cannot receive App Store proceeds into Syria.
- iOS development is still possible: Apple accounts, TestFlight and Xcode are separate questions. But publishing and earning would need one of the legal routes in §4: an account in a country where the developer legally resides, or a publisher or client account.
- Apple's addition of Syria in 2026 was a forecast that had not materialized in the evidence found. Re-check the enrollment page and Exhibit A before the final report.

### Gaps
- Exhibit A country list, App Store Connect banking countries and the App Store storefront list were not retrieved.
- iOS vs Android market share in Syria (StatCounter) was not retrieved because the search budget ran out.

## 4. Payments into Syria (2025–2026) and legal routes to receive international income

### Takeaway
Bank rails are reconnecting:
- the first post-war SWIFT transfer took place on 15 Jun 2025;
- Mastercard signed a memorandum with the central bank in Sept 2025, and Visa a roadmap in Dec 2025;
- the first international Visa and Mastercard transactions in Syria took place in late Aug 2026, though not yet nationwide.

The consumer fintech rails that developers usually rely on still did not serve Syria residents in reports through Sep–Oct 2026: PayPal, Wise, Payoneer, Stripe-billed services and Upwork.

Legal routes are:
1. accounts in a country where the developer legally resides;
2. a genuinely operating legal entity in a supported country;
3. a contract with a publisher or partner who pays by bank transfer;
4. local-currency revenue from B2B work and services inside Syria.

### Cited Findings
- [NEWS] **SWIFT:** On 19 Jun 2025, Central Bank of Syria governor Abdelkader Husriyeh announced the first international transaction over SWIFT since the war. It was a direct commercial transfer from a Syrian bank to an Italian bank on Sunday 15 Jun 2025. He said transactions with US banks could start within weeks. — [RTÉ/Reuters, 19 Jun 2025](https://www.rte.ie/news/business/2025/0619/1519311-syrias-first-global-swift-transfer-since-war/); [L'Orient Today (Jun 2025)](https://today.lorientlejour.com/article/1465599/syria-makes-first-direct-international-bank-transfer-via-swift.html); [The Syrian Observer](https://syrianobserver.com/society/syria-rejoins-swift-for-the-first-time-since-the-war-what-are-the-economic-implications.html)
- [Single source, unverified] The central bank sent its first SWIFT message to the Federal Reserve Bank of New York on 20 Nov 2025. — [Wikipedia, Central Bank of Syria](https://en.wikipedia.org/wiki/Central_Bank_of_Syria)
- [NEWS] **Cards:**
  - Sept 2025: Mastercard signed a memorandum with the Central Bank of Syria. QNB Syria later received a Mastercard license.
  - Dec 2025: Visa announced a partnership and roadmap with the central bank covering payment cards, digital wallets, Tap to Phone and QR acceptance through licensed institutions.
  - May 2026: Syrian company Bimera ran a trial through the Visa and Mastercard networks on a Paymera POS terminal.
  - Late Aug 2026, days after the SST removal: the first international Visa and Mastercard transactions in Syria. The Visa test ran through Fransabank Lebanon as acquirer, with Paymera. The central bank called it the start of international card payment services, but coverage is not yet nationwide and no timetable was given for broader reintegration.
  - Sources: [AP via KELO, 27 Aug 2026](https://kelo.com/2026/08/27/visa-mastercard-launch-international-card-payments-in-syria-after-us-lifts-terrorism-designation/); [Algemeiner, 27 Aug 2026](https://www.algemeiner.com/2026/08/27/visa-mastercard-launch-international-card-payments-syria-after-us-lifts-terrorism-designation/); [Al-Monitor, Aug 2026](https://www.al-monitor.com/originals/2026/08/sharaa-taps-visa-syria-reconnects-global-finance-what-know); [SANA, central bank and Visa roadmap (Dec 2025)](https://sana.sy/en/economic/2281745/); [Central Banking](https://www.centralbanking.com/central-banks/payments/7974418/visa-to-launch-payment-operations-in-syria); [Radio Free Syria (Aug 2026)](https://radiofreesyria.com/visa-and-mastercard-transactions-conducted-in-syria-for-the-first-time-in-over-15-years/); [Wikipedia, QNB (Syria)](https://en.wikipedia.org/wiki/QNB_%28Syria%29)
- **PayPal:**
  - [VENDOR] Does not work for Syria residents as of 16 Aug 2026, and nothing changed after sanctions relief; one source says PayPal would first need contracts with Syrian banks. — [nsave, "Is PayPal Available in Syria? (2026)"](https://www.nsave.com/article/is-paypal-available-in-syria)
  - [TRACKER] PayPal declined restoration requests in Mar 2026 and again in Aug 2026. — [UnblockSyria, PayPal](https://unblocksyria.com/en/services/paypal)
  - [Fact-check, c. May 2025, older] PayPal's website was reachable on MTN without a VPN, but Syria was still not on PayPal's supported-countries list. — [Verify-Sy (تأكد) on X](https://x.com/VeSyriaE/status/1923403523791708360)
- **Payoneer:**
  - [OFFICIAL, possibly pre-relief page] Payoneer's resource page says its system automatically blocks transfers to sanctioned countries "such as Syria or North Korea". — [Payoneer resource page](https://www.payoneer.com/resources/how-to-make-international-money-transfers-with-payoneer/)
  - [VENDOR] Payoneer did not support Syria as of Jul 2026. — [nsave, "Payment Methods in Syria (2026)"](https://www.nsave.com/article/what-payment-methods-are-available-in-syria)
- [TRACKER] **Wise:** Blocked. Wise's help centre lists Syria as unsupported. After the SST removal, a volunteer asked Wise to review this, and Wise refused again on 7 Sep 2026. — [UnblockSyria, Wise](https://unblocksyria.com/en/services/wise)
- [TRACKER] **Upwork:** Syria IP block and account restrictions were still in place as of 9 Aug 2026. In Apr 2026 Upwork's legal support said Syria remains unsupported, with no timeline. — [UnblockSyria, Upwork](https://unblocksyria.com/en/services/upwork)
- [VENDOR] **Western Union:** A corridor into Syria exists, but availability depends on the sending country and the payout partner. The source sells its own USD account, so treat it with caution. — [nsave, Payment Methods in Syria (2026)](https://www.nsave.com/article/what-payment-methods-are-available-in-syria)
- [VENDOR] Warning from the same vendor: workarounds that use a foreign address "create account-control risk because residence, identity and login location can conflict during review." — [nsave, PayPal article](https://www.nsave.com/article/is-paypal-available-in-syria)
- [OFFICIAL] Google merchant eligibility requires being legally able to do business in a supported country, accepting that country's Google Payments Terms of Service, and a bank account in the same country as the payments profile (see §2). — [Play Console Help 9306917](https://support.google.com/googleplay/android-developer/answer/9306917?hl=en)

### Inferences (legal routes only)
- **Route 1, legal residence abroad:** A Syrian who genuinely and legally lives in a supported country (for example Turkey, the UAE or an EU state) can register Google and Apple accounts with that real address and a local bank account, and get paid there. Money can then reach Syria by bank wire (SWIFT is now technically possible) or a licensed remittance company.
- **Route 2, a real legal entity:** A company that genuinely operates in a supported country, with a real address, a bank account and a D-U-N-S number for organization accounts, suits a team with a member who legally lives there. Setting up an entity only to disguise where the developer lives would likely breach Google Payments and Apple terms, and is not recommended.
- **Route 3, publisher or partner contract:** A publisher or studio in a supported country publishes the app under its own account as developer of record, collects store revenue, and pays the Syria-based developer a revenue share or licensing fee by bank transfer under a written contract. Both sides should screen against sanctions lists and keep the arrangement transparent with the store.
- **Route 4, local market:** Earn Syrian pounds inside Syria from B2B contracts, custom apps for local businesses, or apps that sell physical goods and services paid through local means, within Syrian law. Google's policy treatment of physical goods and services was not re-verified in this session.
- **To avoid:** VPN-based registration, borrowed identities, or a foreign address where the developer does not legally live. These breach platform terms and risk account termination and withheld earnings, as the vendor warning above describes.

### Gaps
- Stripe's status for Syria was not found; the only hint is indirect, via Cursor.
- Local e-wallets (e.g., Syriatel Cash, MTN Cash, Sham Cash) as payment methods for app services were not researched because the search budget ran out.
- Practical evidence was not found on Syrian banks receiving incoming USD wires from foreign companies (correspondent-banking capacity, fees, delays).
- Payoneer's official post-SST "Global Payment Capabilities" status for Syria was not seen.

## 5. Building costs and tools: no-code, cross-platform, AI-assisted coding, free backends, offline-first

### Takeaway
For someone who can code, the cash cost of an MVP can be close to zero:
- Flutter and React Native are free;
- Firebase Spark and Supabase Free cover early-stage backends, with caveats: Firebase Cloud Storage now needs the paid Blaze plan, and Supabase free projects pause after a week idle.

No-code platforms cost roughly US$25–150 per month. Store fees are US$25 once (Google) and US$99 per year (Apple).

In Syria the real constraints are:
- paying for SaaS: Syrian international cards only began working in Aug 2026, and Stripe-billed tools are reported blocked;
- partial access to AI coding tools: Copilot partial, Cursor partial, ChatGPT blocked as of Aug 2026, Gemini opened Sep 2026.

### Cited Findings
- [VENDOR] **FlutterFlow (2026):**
  - Plans: Free; Basic US$39/mo; Growth US$80/mo for the first seat; Business US$150/mo for the first seat; Enterprise custom.
  - Pricing is per seat.
  - Sources disagree on which tier allows App Store and Play publishing: Basic, or the US$80 tier.
  - The backend (Firebase or Supabase) is billed separately.
  - Sources: [LowCode Agency, "FlutterFlow pricing explained" (Sept 2026)](https://www.lowcode.agency/blog/flutterflow-pricing-plans); [Costbench (2026)](https://costbench.com/software/no-code/flutterflow/); [Adalo, "Adalo vs Bubble vs FlutterFlow" (2026, vendor)](https://www.adalo.com/posts/adalo-vs-bubble-vs-flutterflow-definitive-2026-no-code-comparison/)
- [VENDOR] **Bubble:**
  - Starts from about US$32 to US$69+ per month, depending on source.
  - Usage-based "workload units", introduced April 2023, make bills hard to forecast.
  - One 2026 comparison says Bubble needs a wrapper for native store apps; this may be outdated.
  - Sources: [Adalo comparison (vendor)](https://www.adalo.com/posts/adalo-vs-bubble-vs-flutterflow-definitive-2026-no-code-comparison/); [Superappp, "FlutterFlow vs Adalo vs Bubble (2026)"](https://www.superappp.com/blog/flutterflow-vs-adalo-vs-bubble-2026); [Wikipedia, Bubble](https://en.wikipedia.org/wiki/Bubble_%28programming_language%29)
- [VENDOR] **Adalo:** Flat pricing from about US$36/mo (one source says US$45), with native store publishing on all paid plans. This is Adalo's own claim. — [Adalo comparison](https://www.adalo.com/posts/adalo-vs-bubble-vs-flutterflow-definitive-2026-no-code-comparison/)
- [VENDOR] **Glide:** About US$25/mo. It produces web-based apps rather than native store apps, and is best for spreadsheet-based tools. — [Adalo comparison](https://www.adalo.com/posts/adalo-vs-bubble-vs-flutterflow-definitive-2026-no-code-comparison/); [Superappp](https://www.superappp.com/blog/flutterflow-vs-adalo-vs-bubble-2026)
- [VENDOR] **Supabase Free, as of Oct 2026:**
  - 2 active projects; a 500 MB database per project; 1 GB file storage; 5 GB egress (plus 5 GB cached).
  - 50,000 monthly active users for auth; 500,000 Edge Function invocations.
  - Projects pause after 1 week idle; no backups.
  - Pro starts at US$25/mo.
  - Sources: [IT Path Solutions](https://www.itpathsolutions.com/supabase-free-tier-limits); [UI Bakery](https://uibakery.io/blog/supabase-pricing); [MakerKit](https://makerkit.dev/blog/saas/supabase-pricing)
- [VENDOR] **Firebase Spark (2026):**
  - Firestore: 1 GiB storage, 50,000 reads/day, 20,000 writes/day, 20,000 deletes/day, 10 GiB egress/month. Quotas reset daily.
  - Hosting: 10 GB storage and about 360 MB/day transfer.
  - Cloud Storage now requires the Blaze plan. Sources disagree on when this started: Sept/Oct 2024, or 3 Feb 2026.
  - Cloud Functions and phone sign-in are Blaze-only.
  - Blaze keeps the free quotas, but budget alerts do not cap spending.
  - Sources: [DEV Community, "Spark vs Blaze"](https://dev.to/androve2k/spark-vs-blaze-the-firebase-pricing-guide-i-wish-id-read-sooner-onb); [BudgetForge (2026)](https://www.budgetforge.dev/tools/firebase-pricing-2026); [WoWSQL (2026)](https://wowsql.com/blog/firebase-pricing-explained)
- [OFFICIAL] Store and console fees: Google Play US$25 one-time; the Android Developer Console's limited-distribution account is free; Apple US$99/year (see §2 and §3). — [Developer verification FAQ](https://developer.android.com/developer-verification/guides/faq); [Apple Developer Program](https://developer.apple.com/programs/)
- [OFFICIAL/TRACKER] AI and developer tooling access from Syria (details in §1):
  - GitHub officially restored, but Copilot is partial in practice.
  - Cursor partly usable, with a Stripe payment problem.
  - ChatGPT blocked as of 22 Aug 2026.
  - Gemini's restriction lifted in Sept 2026.
  - Sources: [GitHub Blog](https://github.blog/company/github-is-enabling-broader-access-for-developers-in-syria-following-new-government-trade-rules/); [UnblockSyria, Cursor](https://unblocksyria.com/en/services/cursor); [UnblockSyria, SST article](https://unblocksyria.com/en/articles/syria-sst-removal-what-it-changes); [ComeSyria](https://comesyria.com/en/guides/which-apps-work-in-syria)

### Inferences
- **Minimum outlay** for a solo coder: US$25 (Google, once), optionally US$99/year (Apple), and US$0 infrastructure at MVP scale (Flutter or React Native, Firestore on Spark, or Supabase Free). That is lower than a single month of most no-code plans. No-code adds about US$25–80/mo for one person.
- **Pick tools you can pay for.** Until Syrian-issued international cards work reliably online, choose free or open-source tools, or paid tools reachable by a payment method that actually works for the developer. Tools billed through Stripe may refuse Syrian payment details.
- **Backend choice:**
  - Avoid designs that need Firebase Cloud Storage, Cloud Functions or SMS auth at launch, because they need Blaze billing with a card.
  - Supabase Free gives storage without a card but pauses idle projects. Demo apps need regular activity, or a paid plan once live.
- **Offline-first** suits Syria's unreliable power and internet, though this is a general engineering inference not sourced here: cache data on the device, queue writes for later sync, keep the APK small, add a low-data mode, and use SMS or WhatsApp for critical alerts.

### Gaps
- No sourced cost or time ranges for an MVP built by an agency, a solo developer or an AI-assisted developer: searches were not run before the budget ran out.
- Not verified: Expo EAS free-tier build limits, React Native/Expo pricing, and offline-sync libraries (PowerSync, Drift, WatermelonDB, Firestore offline persistence).
- Official country lists for ChatGPT, Claude and Cursor were not checked.

## 6. Monetization benchmarks for 2025–2026: ads, subscriptions, the share of apps that reach revenue, and cost per install

### Takeaway
App revenue is highly concentrated and depends heavily on where users are.

From RevenueCat's 2026 report:
- Median revenue per install by day 60: US$0.55 in North America, US$0.33 in Europe, US$0.11 in India/SE Asia.
- By store: US$0.16 on Google Play vs US$0.42 on the App Store.
- Median download-to-paid conversion by day 35: 2.0% overall, 0.9% on Google Play.
- Only about 17% of new subscription apps reach US$1,000 in monthly revenue within two years (19% in the 2025 edition), and about 5% reach US$10,000.

For ads, eCPM (revenue per 1,000 ad impressions) for Tier-1 rewarded video is about US$12–30, against about US$0.15–1.50 for banners. Gulf countries sit around US$6 in some rankings. No Syria-specific data was found.

For acquisition, cost per install is several dollars in North America. A single agency source puts Middle East & Africa at about US$1.40 on iOS and US$0.45 on Android.

### Cited Findings

#### Subscriptions (RevenueCat; 2026 edition unless noted)
- [INDUSTRY] Scale and concentration:
  - The report covers about 115,000 apps and more than US$16B in revenue.
  - The top 25% of apps grew 80% year on year, while the bottom 25% shrank 33%.
  - Apps launched before 2020 still earn 69% of subscription revenue; apps launched in 2025 or later earn 3%.
  - New subscription app launches rose from about 2,000 per month (Jan 2022) to more than 14,700 (Jan 2026).
  - Sources: [RevenueCat, State of Subscription Apps 2026](https://www.revenuecat.com/state-of-subscription-apps); [SaaStr summary](https://saastr.com/the-top-10-learnings-from-revenuecats-state-of-subscription-apps-how-115000-mobile-apps-deliver-16b-in-revenue-whats-working-whats-quietly-killing-growth); [PPC Land, "The app middle class is dying"](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)
- [INDUSTRY] Revenue per install (RPI):
  - Day-14 median across categories: US$0.23. US$0.48 or more marks strong early monetization (top quartile in Health & Fitness).
  - Day-60 medians by region: North America US$0.55 (top quartile above US$1.39), Europe US$0.33, India/SE Asia US$0.11.
  - Day-60 global medians by store: App Store US$0.42, Google Play US$0.16.
  - Hard-paywall apps: Day-60 median US$3.09 (top quartile above US$5.50).
  - Geography alone causes up to 5x differences in RPI by Day 60.
  - Sources: [RevenueCat blog, "The State of Subscription Apps in 10 minutes… 2026"](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026); [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps)
- [INDUSTRY] Download-to-paid conversion by Day 35: global median 2.0%, North America 2.8%, India/SE Asia 0.7%. By store: 2.6% on iOS vs 0.9% on Google Play. — [RevenueCat blog 2026](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026); [RevenueCat SOSA 2026, Education edition](https://www.revenuecat.com/state-of-subscription-apps-2026-education)
- [INDUSTRY] Free trials:
  - Trials of 17–32 days have a median trial-to-paid rate of 42.5%, vs 25.5% for trials of 4 days or less.
  - About 50% of paid conversions happen on Day 0.
  - Over half of 3-day-trial cancellations happen within hours of starting.
  - The top 10% of hard-paywall apps reach 38.7% conversion (secondary source).
  - 2025 edition, trial-to-paid by category: Travel 48.7%, Media & Entertainment 43.8%, Health & Fitness 39.9% (Health & Fitness figure from secondary coverage).
  - Sources: [RevenueCat, "How long should your free trial be?"](https://www.revenuecat.com/blog/growth/free-trial-length); [RevenueCat SOSA 2025](https://www.revenuecat.com/state-of-subscription-apps-2025); [ARPU Brothers summary](https://arpubrothers.com/blog/revenuecat-subscription-app-report-2026/); [Business of Apps, trial benchmarks (2026)](https://www.businessofapps.com/data/app-subscription-trial-benchmarks/)
- [INDUSTRY] Middle East & Africa: monthly plans have their highest share in MEA, and North America's Day-0 conversion rate trails MEA by nearly 20 percentage points. No MEA RPI figure was found. — [RevenueCat blog 2026](https://www.revenuecat.com/blog/growth/subscription-app-trends-benchmarks-2026)
- [INDUSTRY] AI-powered apps earn about 41% more per paying user but lose users about 30% faster (another summary says 36%). — [PPC Land](https://ppc.land/ai-apps-earn-41-more-per-user-but-churn-30-faster-revenuecat-finds/)
- [INDUSTRY/NEWS] Share of new apps reaching revenue:
  - 2025 edition (about 75,000 apps): about 19–20% of new apps reached US$1,000 monthly recurring revenue within two years, and about 5% reached US$10,000. For apps that got there, the median time to US$1,000 was 60 days.
  - 2026 edition: 17% (down from 19%). A median of 58 days is reported in secondary coverage, from an unpinned page.
  - Sources: [TechRepublic (Mar 2025)](https://www.techrepublic.com/article/news-apps-revenue-developers/); [Start.io](https://www.start.io/blog/report-80-of-mobile-apps-fail-to-earn-1000-month-in-subscription-revenue/); [GIGAZINE, 18 Mar 2025](https://gigazine.net/gsc_news/en/20250318-mobile-apps-subscriptions-revenue/); [Slashdot, 17 Mar 2025](https://developers.slashdot.org/story/25/03/17/1946256/sobering-revenue-stats-of-70k-mobile-apps-show-why-devs-beg-for-subscriptions); [PPC Land](https://ppc.land/the-app-middle-class-is-dying-and-revenuecats-data-shows-exactly-how-fast/)

#### Ads
- [INDUSTRY] TopOn, H1 2025 (mobile games): Europe and North America lead, with rewarded video eCPM of US$12.24 and interstitial US$10.27. eCPM by format ranks rewarded video, then interstitial, splash, native and banner. — [TopOn Global Mobile Games Monetization Report H1 2025 (PDF)](https://mores.toponad.com/reports/TopOn%20Global%20Mobile%20Games%20Monetization%20Report%20_%202025%20H1.pdf)
- [VENDOR] Playwire (2025), Tier-1 AdMob eCPM: banner US$0.50–1.50, interstitial US$5–8, rewarded US$15–30. Global averages are lower. — [Playwire, AdMob eCPM benchmarks](https://www.playwire.com/blog/admob-ecpm-benchmarks-what-publishers-should-expect)
- [VENDOR] Middle East:
  - Relaydle's top-25 ranking: UAE US$6.35, Kuwait US$6.16. Banners pay about US$0.15–0.50 almost everywhere.
  - Moonetix: UAE iOS rewarded US$9.43, Android rewarded US$6.11, Android interstitial US$3.20, Android banner US$0.15.
  - MAF (older, undated): Middle East interstitial US$2.30 on Android, US$8.40 on iOS.
  - Methods and dates are inconsistent across these.
  - Sources: [Relaydle, "eCPM by country"](https://relaydle.com/blog/ecpm-by-country); [Moonetix, "Highest CPM Countries 2026"](https://moonetix.com/academy/monetization/highest-cpm-countries); [MAF, "Mobile ads eCPM"](https://maf.ad/en/blog/mobile-ads-ecpm/)
- [INDUSTRY] Appodeal's report covers 100,000+ apps (Oct–Dec 2024 data), but no MENA breakdown surfaced. No AppLovin or Unity regional tables were found. — [Playio, 2026 mobile game eCPM benchmarks](https://blog.playio.co/mobile-game-ecpm-benchmarks-2026)

#### Acquisition costs
- [VENDOR/INDUSTRY] Cost per install (CPI):
  - North America has the highest all-category average, about US$5.30 (attributed to Business of Apps, 2025, in a secondary guide).
  - Adjust gaming data, via secondary roundups whose exact page was not pinned: North America US$1.68 (US US$1.71, up 31%), Europe US$0.53, APAC US$0.27.
  - iOS CPIs run 30–50% above Android (attributed to Liftoff, via secondary).
  - North America: iOS about US$5–6 vs Android about US$3.
  - Middle East & Africa: iOS about US$1.40, Android about US$0.45. This comes from a single agency report with no methodology, probably Appfillip's CPI benchmark; attribution not verified. Tier-2 markets (LATAM, SEA, MENA) are said to be 60–80% cheaper than the US.
  - Sources: [Business of Apps, CPI rates (2025)](https://www.businessofapps.com/ads/cpi/research/cost-per-install/); [Mapendo, "2025 Cost per Install by Country"](https://mapendo.co/blog/cost-per-install-by-country-2025); [Segwise](https://segwise.ai/blog/cpi-ipm-roas-benchmarks-optimizing-ad-spend); [Appfillip, CPI Benchmark Report](https://appfillip.com/resources__trashed/cpi-benchmark-report-2/)

### Inferences (illustrative arithmetic, not forecasts)
- **Subscriptions:** At Google Play's median Day-60 RPI of US$0.16, 10,000 installs bring in about US$1,600 over 60 days. At the India/SE Asia-like US$0.11, the same installs bring about US$1,100. Syrian users currently cannot pay through Play (§2), so a Syria-only audience contributes about US$0 in Play subscription revenue.
- **Ads:** 1,000 daily users × 5 banner impressions × US$0.30 eCPM ≈ US$1.50/day (about US$45/month). Rewarded formats in Gulf markets (about US$6 eCPM) pay roughly 20 times more per impression. Syrian traffic is likely priced far lower, but no data was found. Ad income only matters at tens of thousands of daily users, or with Gulf, European or US audiences.
- **Paid acquisition:** It rarely pays back for indie apps at these numbers. For example, an MEA Android install at about US$0.45 vs an emerging-market RPI of about US$0.11–0.16. Organic and community growth is therefore essential.
- **Where the money is:** Arabic-language apps for Gulf, European or diaspora users earn more per user than Syria-only apps. That requires a legal publishing and payout route (§4). For Syria-only audiences, B2B and service models look more promising than consumer IAP.

### Gaps
- No ARPDAU benchmarks (e.g., GameAnalytics) were retrieved, and no country-level AppLovin, Unity or Appodeal tables for MENA. There is no Syria-specific eCPM, ARPDAU or CPI data.
- RevenueCat's MEA revenue per install and category-level revenue after one year were not retrieved; they are in the full report PDF.

## 7. Indie success realities, distribution channels in Syria and the Levant, and partnership routes

### Takeaway
Most apps get very few downloads:
- About 25–26% of Google Play apps have fewer than 100 downloads (AppBrain data via a secondary site).
- An independent 2026 analysis found 36.4% never reach 100 downloads and 62.7% never reach 1,000.

With more than 14,700 new subscription apps launching every month, discoverability is the main barrier.

Sourced evidence on Syria and Levant channels was not obtained before the search budget ran out. That covers WhatsApp, Telegram and Facebook groups, Telegram mini-apps, Huawei AppGallery, PWAs, NGO and livelihood contracts, and B2B licensing.

The signals available are:
- The Play Store has been reachable without VPN since Jan 2026.
- Google Business Profile is still unavailable to Syrian businesses, according to a tracker.
- Web apps (e.g., Glide output) need no store account.
- Android developer verification will limit APK sideloading from 2027.

### Cited Findings
- [VENDOR/INDUSTRY] Download distribution:
  - 25.63% of Google Play apps have fewer than 100 downloads (AppBrain data via Prioridata; undated).
  - Business of Apps (2026, covering 2025): "over one quarter" of Play apps get fewer than 100 downloads.
  - An independent 2026 analysis of 3,037,501 Play listings: 36.4% never reach 100 downloads, and 62.7% never reach 1,000.
  - Sources: [Prioridata](https://prioridata.com/data/google-play-revenue-statistics/); [Business of Apps, Google Play statistics (2026)](https://www.businessofapps.com/data/google-play-statistics/); [Testers Community, "Mobile App Trends 2026: What 3 Million Apps Reveal"](https://www.testerscommunity.com/blog/mobile-app-trends-2026)
- [VENDOR] Google Play had about 1.73M apps (AppBrain tracking, Mar 2026); another count gives 1.9M (Jul 2026). — [About Chromebooks, "How many apps are available"](https://www.aboutchromebooks.com/how-many-apps-are-available-for-download/)
- [INDUSTRY] Concentration and competition: top-quartile apps grew 80% year on year and the bottom quartile shrank 33%. Apps launched in 2025 or later earn only 3% of subscription revenue. More than 14,700 new subscription apps launched per month by Jan 2026. — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps)
- [OFFICIAL/VENDOR/weak] Huawei AppGallery:
  - Huawei's official help publishes a supported countries/regions list for product management (distribution targeting). Syria was not visible in the excerpt retrieved.
  - Developer registration is reported to be free (Medium guide).
  - A user-edited wiki lists Syria among countries where AppGallery is available.
  - Sources: [Huawei AppGallery Connect Help, supported countries/regions](https://developer.huawei.com/consumer/en/doc/app/agc-help-supported-countries-overview-0000001146718725); [Medium (Friflex), publishing in AppGallery](https://medium.com/friflex/how-to-publish-a-mobile-application-in-appgallery-b9dae02e98d); [NamuWiki, Huawei AppGallery](https://en.namu.wiki/w/Huawei%20AppGallery)
- [OFFICIAL] Direct APK distribution:
  - Distribution outside Play will need a developer with a verified identity on certified devices, worldwide from 2027.
  - The free limited-distribution account allows up to 50 authorized devices, without a government ID.
  - adb and the "advanced flow" remain available to power users.
  - Sources: [Android Developers, Developer verification](https://developer.android.com/developer-verification); [Limited distribution](https://developer.android.com/developer-verification/guides/limited-distribution)
- [TRACKER] Google Business Profile is not available to businesses in Syria, per Google support's written statement as reported. This hurts local discoverability on Maps and Search for Syrian app businesses. — [UnblockSyria, Google Business Profile](https://unblocksyria.com/en/services/google-business-profile)
- [VENDOR] Glide builds web-based apps rather than native store apps, i.e., a PWA-style route that needs no store account. — [Adalo comparison (vendor)](https://www.adalo.com/posts/adalo-vs-bubble-vs-flutterflow-definitive-2026-no-code-comparison/)
- [NEWS] The Play Store has been reachable without VPN for many Syrian users since 17 Jan 2026. Syrian users can therefore install free Play apps, which supports Play-based distribution of free or ad-supported apps. — [Middle East Monitor, 17 Jan 2026](https://www.middleeastmonitor.com/20260117-google-services-resume-in-syria-after-years-long-ban-under-assad-regime/)

### Inferences
- Given the skewed download figures, a Syria-based indie developer should plan for very slow growth and build distribution in from day one: store listing optimization (ASO), Arabic-first listings, and community launch channels. The usefulness of WhatsApp, Telegram and Facebook groups in Syria is a reasonable inference but unsourced here.
- **Web apps and PWAs** avoid store registration, store payment systems and Android verification limits, and can take local payments for services. They fit B2B tools, booking or ordering systems, and education content.
- **Direct APK distribution** works today in Syria, but it has a deadline: global enforcement in 2027. Plan to move to Play, or to a verified Android Developer Console identity, as soon as Syria registration becomes possible.
- **B2B and partnership work** looks like the most reliable revenue for a Syria-resident developer in late 2026. Examples: custom apps for local businesses, licensing to Gulf or diaspora firms, and white-label contracts. These sidestep the store-payment blockers entirely. This inference is not backed by sourced examples.

### Gaps
- Not researched before the search budget ran out:
  - Telegram Mini Apps and Telegram Stars monetization terms and payout availability for Syria residents.
  - NGO and livelihood program contracts (UN agencies, INGOs) and B2B licensing examples in Syria.
  - ASO effectiveness data, and data on how well Levant community channels work.
  - Syria's mobile OS share, internet penetration and electricity-hours statistics.
- Huawei AppGallery developer-registration eligibility for Syria residents was not confirmed.
