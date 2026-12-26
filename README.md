# Analytics Requirements

This project requires the following analytics tracking features:

1. **Track Pageviews and URL Changes**
   - Track initial page loads and all subsequent URL changes (for single page app behavior).
   - Ensure that analytics are triggered on every route change, not just full page reloads.

2. **Track Homepage Button Clicks**
   - Track which of the 4 main buttons are clicked on the homepage.
   - Use this data to identify which use case is the most popular among website visitors.
   - Each button should have a unique identifier in the analytics event.

3. **Segment Performance Data by UTM and GEO**
   - Capture and segment analytics data by UTM parameters (e.g., utm_source, utm_medium, utm_campaign).
   - Segment data by user GEO location (country, region, or city as available).

4. **Track Form Completions (No Identification)**
   - Track when a user completes a form.
   - Do not collect or send any personally identifiable information (PII) with the form completion event.

5. **Track Top 3 Results After Form Completion**
   - After a user completes a form, track which top 3 results are shown to the user.
   - Include identifiers for these results in the analytics event.

---

For implementation, ensure all analytics events are sent in a privacy-conscious manner and comply with relevant data protection regulations (e.g., GDPR, CCPA).

## Resources

Maintained by [Growth Analytics Marketing](https://www.growthanalyticsmarketing.com/partners/mixpanel) and [Vendo](https://vendodata.com/integrations/mixpanel).
