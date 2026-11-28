# Automation of Weather-Based Sales and Staffing Decisions

**TripleTen AI Automation | Project 5**
**Tools:** Zapier (Schedule by Zapier, Webhooks by Zapier), OpenWeather API, Google AI Studio (Gemini), Gmail

## Problem

Miami's coastal weather changes quickly and directly affects kiosk sales. The manager checked forecasts and planned staffing and products by hand each morning, which was slow and reactive with no advance preparation.

## Solution

A four-step Zapier automation that sends the manager a ready-made plan every morning.

![Zapier workflow diagram](screenshots/workflow-diagram.png)

1. **Schedule by Zapier (7:00 AM daily):** starts the workflow with no manual action.
2. **Webhooks by Zapier (OpenWeather API):** a custom request fetches Miami's real-time temperature and weather description.
3. **Google AI Studio (Gemini):** turns the weather data into a product focus, a staffing suggestion, and two short promo messages for the day.
4. **Gmail:** delivers it all as an easy-to-read morning email.

## Benefits

- **Saves time every morning:** the plan is in the inbox before the shift starts.
- **Faster reaction to changing weather:** same-day guidance instead of guesswork or yesterday's plan.
- **Consistent, data-driven decisions:** recommendations come from live weather data, not habit.

## Challenges

**Field mapping and prompt precision.** Early in the build, hardcoded or badly mapped weather fields caused Gemini to invent weather details instead of using the live data. AI output is only as reliable as the data and instructions you give it.

## Next improvements

1. Route each part of the output to the right person, such as staffing to shift leads and promo copy to marketing.
2. Tune the AI output settings (token and thinking budget) so responses are always complete.

---

Built by **Brandon Williams** as part of the TripleTen AI Automation program. See the full portfolio on my [GitHub profile](https://github.com/Bwill2025).
