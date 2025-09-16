# Relevic Personalization Tag for Google Tag Manager

The Relevic GTM Tag Template allows you to easily add Relevic’s personalization and A/B testing script to your website using Google Tag Manager. This eliminates the need for manual code placement and makes it simple for marketing and product teams to activate personalization campaigns.

---

## How It Works
When configured, the tag dynamically injects your Relevic script:

<script 
  src="https://personalize.relevic.com/workspaces/{workspaceId}.js"
  type="text/javascript"
  async
  data-relevic-script="{workspaceId}">
</script>

- `{workspaceId}` is the ID from your Relevic dashboard.
- Script loads asynchronously and does not block page load.
- Template is restricted to Relevic domains for security.

---

## Setup Instructions

1. Download the Template  
   Clone or download this repository and locate the `template.tpl` file.

2. Import into GTM  
   In Google Tag Manager, go to **Templates → New → Import**.  
   Upload the `template.tpl` file.

3. Create a Tag  
   Go to **Tags → New → Relevic Personalization Tag**.  
   Enter your **Workspace ID** (find this in your Relevic dashboard).

4. Set a Trigger  
   Recommended: **All Pages**.  
   Or target specific pages depending on your personalization strategy.

5. Publish  
   Save and publish your container.  
   Your Relevic script will now load through GTM.

---

## Permissions

This template only injects scripts from:  
- https://personalize.relevic.com/*  
- https://services.relevic.com/*  

---

## Tests

The template includes tests to ensure reliability:  
- **Success Test** → Tag runs when Workspace ID is provided.  
- **Failure Test** → Tag fails safely if no Workspace ID is provided.  

---

## Support
- Website: https://www.relevic.com  
- Email: support@relevic.com  

---

## License
This GTM template is provided exclusively for use with the Relevic SaaS platform.  
All rights reserved.  

