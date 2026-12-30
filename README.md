# Personal Development Portfolio

A single-file, responsive portfolio and lead-generation site. There is no build step or package install: open `index.html` locally or deploy the folder as a static site.

## Customize Before Publishing

1. In `index.html`, find the `CONFIG` object near the bottom and replace `name`, `email`, and `whatsapp` with your details. WhatsApp should be a country code and number with digits only.
2. Set `bookingUrl` to your calendar booking page. Until then, the strategy-call button takes visitors to the inquiry form.
3. Set `demos.wellness`, `demos.loop`, and `demos.objects` to real project URLs. Empty demo URLs intentionally show an inquiry link instead of sending visitors to a fake project.
4. Replace the three concept case studies with real projects and permission-cleared results. All listed development services are presented as free; edit the timeline settings in `CONFIG.timelines` if your delivery estimates differ.
5. Update the page title, description, availability message, tech list, service details, and FAQ to match your actual offer.

## Contact Form

The form works without an API key by validating the fields and opening the visitor's email app with a prepared message. For hosted delivery, create a Formspree form and paste its endpoint into `CONFIG.formspreeEndpoint`, for example `https://formspree.io/f/abcdwxyz`. Test a real submission after deployment. Form providers may impose free-plan limits.

## Deploy Free

- **GitHub Pages:** push this folder to a GitHub repository, then enable Pages for the branch containing `index.html`.
- **Netlify:** drag the project folder into Netlify Drop, or connect the repository for automatic updates.
- **Vercel:** import the repository as a static site; no build command is needed, and the output directory is the project root.

Free plan terms can change. A custom domain is usually a separate purchase; third-party service charges are not included in the free development work.

## Performance Notes

The site avoids frameworks, large image assets, and build tools. It currently loads Tailwind's browser CDN and Google Fonts to match the requested no-build stack and typography. Those third-party requests add network and runtime cost, so a 100/100 Lighthouse score cannot be guaranteed across devices, networks, or audit runs. For a production performance pass, replace the Tailwind CDN with a small compiled stylesheet and self-host optimized font files (or use system fallbacks), then test the deployed page with Lighthouse on mobile and desktop.