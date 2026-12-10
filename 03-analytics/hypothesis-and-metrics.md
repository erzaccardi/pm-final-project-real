# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** A young professional in her late 20s who pays for three streaming services herself and cancels and re-subscribes to keep costs down.
- **Goal , what this user is ultimately trying to achieve:** She wants to land on something she’ll enjoy within a few minutes, so that this product feels reliable and every subscription dollar feels worth it.
- **Friction / moment of misery , the specific pain blocking their goal:** After a long day, she opens the app and the homepage pushes new releases she doesn’t care about. She can’t remember which service has the show she wanted, so she bounces between apps without picking anything. Eventually she gives up and opens YouTube, and this service moves to the top of her “cancel next month” list.
- **Current workaround , the external tool or manual process they rely on (M2):** YouTube as her fallback when the app stalls, recommendations from friends she trusts more than the algorithm, and a short list of comfort shows she rewatches instead of looking for something new.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** If we don't improve user engagement, we could risk losing our users to a superior experience elsewhere, considering the hyper-competitive landscape.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** With curated streaming, we'll deliver a more personalized experience that wins user preference on a regular basis, therefore protecting churn and driving stronger loyalty.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** The data suggests that quality content or smooth experience could be a core issue. Mayeb the content quality (or quality match) is bad, or maybe the buffering issues are more wide spread. 

Both light and deep engagement are at risk, contributing to the 11% "conversion" of 30m+ session time. The drop in avg session length from 31 min 6 months ago to 24 mins today was significant to me -- it tells me that people are not completing their selection. With 30 mins, many episodes are 30 min, and also it is reasonable that people sometimes only have a 30 min window to watch media. I think this regression is less about loosing 7 minutes, and more about a critical threshold not being met, likely contributing to the DAU rate going down by 21% -- very significant. And connects with the original problem hook. 

62% of people who start playing don’t reach 30 minutes. One hypothesis is poor fit: people settle on something after scrolling and abandon it when it doesn’t hold them, which would mean the drop-off after pressing play is the same discovery problem. Playback bugs may also play a role. To tell these apart, I’d need data on when in a session people stop watching.
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** This data suggests that the approach of the spotlight release does improve retention. However, 52% at month 3 of paying users on the spolight build still suggests more needs to be done to influence the habit required to keep users active and renewals likely.
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** My persona is in the wanderers.  The data confirms their pain in not being able to find value quickly, reliably, and therefore not jsutifying loyslty to the product.
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** _(not filled in)_
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** _(not filled in)_
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** _(not filled in)_

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** The user is currently forced to search elsewhere for more satisfactory ways to consume media content or pass time.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Our persona segment is the largest (41%) of the base and has twice as much churn at 22 pts
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** The young professional "Wanderer" is seeking a satisfactory title to stream in at short amount of time without the selection feeling stale.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Long browsing time and lack-luster experiences streaming, leading to negative perception or churn altogether
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** We expect the user to browse long enough to make a selection and watch the title for more than 30 mintues, leading to a higher likelihood of product retention
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** 30m+ viewing session
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Total play-starts per user

Guardrail boundary:  Play-starts per user in the variant must not fall more than 2% below control.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 28 days: 14 days of enrollment, then 14 days so every enrolled user gets a full window.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on the Young Professional Wanderer's leaving the platform because options feel stale, and the high churn rate of this audience segment, I believe that solving a lack-luster browsing experience will result in stronger retention, as measured by the leading indicator of a 2% change in 30-min sessions streamed. I will protect play-starts and will made a go/no-go decision afer 28 days.
