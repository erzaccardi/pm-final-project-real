# A/B Experiment Brief, StreamLine (B2C)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | Editor-curated “Spotlight” rail placed as the first rail on the homepage |
| Persona | Young professional (25–34). Opens the app in the evening after work with time to watch, but gets stuck choosing and leaves without playing anything. |
| Expected outcome | Young professionals who see an editor-curated rail first find something worth watching faster, so fewer homepage visits end with nothing played and more turn into a sustained (30m+) viewing session. |
| Primary success metric | % of users with at least one 30m+ viewing session within 14 days of first seeing the homepage (per-user, measured from playback logs) |
| Baseline rate | 11% of young-professional users have at least one 30m+ session in a 14-day window (current) |
| Guardrail metric | Total play-starts per user (all homepage sources combined) |
| Guardrail boundary | Play-starts per user in the variant must not fall more than 2% below control. A drop of more than 2% blocks shipping, even if the primary metric wins. |
| Second guardrail | Homepage load time (p75) and app crash rate. Load time must not increase by more than 200 ms, and crash rate must show no statistically significant increase. |
| Minimum Detectable Effect | +1 pts |
| Sample size per arm | 15,976 |
| Traffic split | 50/50 |
| Test duration | 28 days: 14 days of enrollment, then 14 days so every enrolled user gets a full window. One read on day 28, no early peeking. |
| Significance threshold | Two-sided p < 0.05 on the primary metric |

## Control vs. Variant
- **Control (A):** Homepage opens with the existing algorithm rails in their current order (led by New Releases). There is no editorial rail. Tapping any tile opens the standard title detail screen. Playback opens the standard Now Playing screen.
- **Variant (B):** Home: A rail labeled “Spotlight · Picked by our editors” appears as the first rail on the homepage, visible without scrolling, above the existing algorithm rails (which keep their current order below it). It shows 8–12 editor-picked titles in a fixed order, excluding titles unavailable in the user’s region. If fewer than 8 eligible titles remain, the rail is hidden and the user sees the control homepage.

Everything downstream is identical to control: tapping a Spotlight tile opens the standard title detail screen, and playback uses the standard Now Playing screen. Plays started from Spotlight are tagged source = “spotlight” in backend analytics (not shown to users).
- **Held constant (isolation check):** Sign-in flow, launch screen, profile/settings location, the screen that segments content types and offerings, the algorithm rails’ content and order (shifted down one position only), the title detail screen, the Now Playing screen, search, notifications, pricing and subscription flows.

## Hypothesis
> I believe that Editor-curated “Spotlight” rail placed as the first rail on the homepage for Young professional (25–34). Opens the app in the evening after work with time to watch, but gets stuck choosing and leaves without playing anything. will result in Young professionals who see an editor-curated rail first find something worth watching faster, so fewer homepage visits end with nothing played and more turn into a sustained (30m+) viewing session., as measured by a +1 pts change in % of users with at least one 30m+ viewing session within 14 days of first seeing the homepage (per-user, measured from playback logs) within 28 days: 14 days of enrollment, then 14 days so every enrolled user gets a full window. One read on day 28, no early peeking.. We will protect Total play-starts per user (all homepage sources combined) throughout the test.

## Shipping criteria
> We will **ship** if % of users with at least one 30m+ viewing session within 14 days of first seeing the homepage (per-user, measured from playback logs) improves by ≥ +1 pts at Two-sided p < 0.05 on the primary metric and Total play-starts per user (all homepage sources combined) does not reach Play-starts per user in the variant must not fall more than 2% below control. A drop of more than 2% blocks shipping, even if the primary metric wins. after 28 days: 14 days of enrollment, then 14 days so every enrolled user gets a full window. One read on day 28, no early peeking..
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 28 days: 14 days of enrollment, then 14 days so every enrolled user gets a full window. One read on day 28, no early peeking., no results reviewed before this date.
