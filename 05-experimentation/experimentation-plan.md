# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | A1, the Spotlight Curated Rail |
| Persona | The Wanderer. |
| Expected outcome | Wanderers who see the Spotlight rail press play more often and stay with what they pick |
| Primary success metric | the Wanderer watch-through rate |
| Baseline rate | 11%. That's the share of homepage sessions that reach 30+ minutes across the whole mobile base (Snapshot 1, last 90 days; it was 19% six months ago) |
| Guardrail metric | Wanderer sessions per week, the average number of times a Wanderer opens the app each week. |
| Guardrail boundary | 1.1 sessions a week |
| Second guardrail | · |
| Minimum Detectable Effect | +4 points |
| Sample size per arm | 1,109 |
| Traffic split | 50/50 |
| Test duration | 12 weeks |
| Significance threshold | α = 0.05 |

## Control vs. Variant
- **Control (A):** Users see today's Full Library home screen: Trending and the algorithmic rows such as "Because you watched", with no Spotlight rail.

Moment of misery (M2): After twenty minutes of scrolling through 15,000 titles, the user still hasn't found anything worth watching, so they give up and leave the app. "There's 15,000 titles but nothing I actually want. I ended up going back to a DVD." (Priya, UXR-01)
What this experience produces (Snapshot 1, last 90 days):
71% of homepage visitors browse titles, but only 29% start playing, so about 59% of people who browse never press play.
Only 11% of sessions reach 30+ minutes, down from 19% six months ago.
Average session length is 24 minutes, down from 31.
Searches that end in playback have fallen from 41% to 34%.
Segment data (Snapshot 3): Wanderers average 1.1 sessions a week, and 61% of what they watch comes from Trending.
- **Variant (B):** Entry point: Home with Spotlight rail. The rail sits at the top, above Trending, with about 5 curated picks. A "Curator mode" toggle opens a side panel where curators add, remove and reorder picks. It's a panel on this screen, not a separate screen.
- **Held constant (isolation check):** App version and build on every platform, mobile and TV.
Recommendation engine: Trending, "Because you watched" and all algorithmic rows, with the same models and the same ordering.
Catalogue: the same titles and the same releases during the test.
Search and browse: the same search behaviour and the same filters.
Player: the same autoplay and trailer settings outside the rail, the same playback quality.
Continue Watching and My List: same behaviour.
Notifications and email: the same push notifications and marketing emails. The Spotlight Digest Email (A6) must not launch during the test, or must go to both groups.
Onboarding and the sign-up flow.
Pricing and plans: no premium tier for Spotlight during the test.
Bug fixes: any fix that ships, for example sync (BUG-1058), resume (BUG-1061) or buffering (BUG-1042), goes to both groups at the same time, or waits until the test ends.
Tracking: the same logging of events and session time in both groups, so the primary metric is calculated identically.
Marketing and promotions: no campaign aimed at only one group.

## Hypothesis
> I believe that A1, the Spotlight Curated Rail for The Wanderer. will result in Wanderers who see the Spotlight rail press play more often and stay with what they pick, as measured by a +4 points change in the Wanderer watch-through rate within 12 weeks. We will protect Wanderer sessions per week, the average number of times a Wanderer opens the app each week. throughout the test.

## Shipping criteria
> We will **ship** if the Wanderer watch-through rate improves by ≥ +4 points at α = 0.05 and Wanderer sessions per week, the average number of times a Wanderer opens the app each week. does not reach 1.1 sessions a week after 12 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 12 weeks, no results reviewed before this date.
