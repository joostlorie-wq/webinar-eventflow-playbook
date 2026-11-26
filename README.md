# webinar-eventflow-playbook

A reusable way to set up, audit and measure a **recurring webinar** (for example a monthly "feature of the month" session) as an event progression flow, not a one-off broadcast.

The structure comes from the ABM course by CXL on event progression (taught by Mason Cosby of Scrappy ABM), applied to a monthly product webinar run in HubSpot. The audit checklist is what we found when we looked at our own setup.

## The idea

A webinar is not an event, it is a flow with four jobs:

1. **Invite the right accounts**, not the whole database
2. **Get them to register, then to show up**
3. **Treat attendees, no-shows and non-registrants differently afterwards**
4. **Move people on**, to a consultation, trial or purchase, and measure whether that happened

Most setups only do jobs 1 and 2 and stop at "thanks for joining". The money is in job 3 and 4.

## Flow template

| Stage | Who | What happens | Success measure |
|---|---|---|---|
| Invite | Target segment (accounts that could use the topic) | Invitation sequence, 3 touches, edition-specific | Registration rate |
| Reminder | Registered | Reminder 1 day and 1 hour before | Show-up rate |
| Attended | Showed up | Thank-you mail plus a relevant next step (trial, consultation offer, resource) | Next-step rate |
| No-show | Registered, did not attend | Recording plus the same next step | Recording view, next-step rate |
| Non-registrants | Invited, no action | Recording or short summary once, then stop | Unsubscribe rate stays low |
| Progression | Attended or viewed | Trial start, consultation booked, feature adopted | Trial to paid conversion |

Fill in [`template/eventflow.md`](template/eventflow.md) for each new edition.

## Audit checklist: what to look for in an existing setup

These are the problems we found. Check each in your own automation tool.

1. **Hardcoded dates.** Emails scheduled on static timestamps instead of "relative to event date", so the flow only works for one edition.
2. **Suppression pointing at the wrong edition.** A "don't send to people who already registered" filter that references one fixed form, which silently suppresses (or fails to suppress) the wrong people for every other edition.
3. **Broadcast instead of segmentation.** Enrolment into one big list of all customers, regardless of whether the topic is relevant. Check how many of them already have the feature.
4. **No follow-up workflows at all.** Search every workflow: is there anything that reacts to attendance? In our case there was none for the monthly webinars, while other webinar types had one.
5. **Unreliable registration counts.** Counts per form that accumulate across editions are useless for edition-level results. Use a per-edition registration record (marketing-event object or equivalent).
6. **Attendance not stored where you can use it.** Confirm that attendance is captured as data on the contact, and don't assume it is missing without checking. A first analysis of ours concluded wrongly that it was not captured.
7. **A paused or switched-off workflow that nobody remembers.** List the inactive ones.
8. **No attribution field on the outcome.** If a trial or purchase has no source or campaign field, you can't credit it to a webinar. Add one before you promise ROI.

Verify each finding live before you present it. Two of our early conclusions were wrong: one claimed attendance wasn't recorded, another claimed an invitation covered the wrong edition when it was correct.

## Measuring ROI

You need three numbers per topic:

- **Trial to paid conversion** for the feature the webinar is about
- **Average revenue per customer who has that feature**, so you know what one conversion is worth
- **Webinar influence**: trials started by attendees within N days, compared with a control group of non-attendees

Without an attribution field, use the cohort comparison (attendees vs matched non-attendees) as the honest middle road, and say that it is correlation.

## Rhythm

- **T-14 days:** pick topic from product usage data (which feature has high value but low adoption)
- **T-10:** build or clone the edition, check suppression and dates
- **T-7 / T-3 / T-1:** invitation touches
- **T+1:** follow-up flows fire automatically
- **T+30:** read the results and write them into the template

## Related

- [sales-call-insights](https://github.com/joostlorie-wq/sales-call-insights): choose topics buyers actually ask about
