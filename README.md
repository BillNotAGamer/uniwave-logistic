# Uniwave Logistics — Bilingual Client Portal

Uniwave Logistics gives clients an English and Vietnamese entry point for shipment lookup, route-based estimates, and freight inquiries. This repository contains the browser-facing portal. Its companion API supplies the shipment and quotation workflows.

![Uniwave Logistics English shipment tracking portal as the primary product view paired with a matched Vietnamese route excerpt](assets/readme/portal-maritime-showcase.webp)

_Offline static render from reviewed revision `207dd255`: English shipment lookup (`/en/tracking-shipment`) paired with its matched Vietnamese edition (`/vi/tracking-shipment`) from shared HTML templates. Placeholder order codes only — no live tracking queries were made._

## Help clients take the next step

The portal serves several moments in a shipment’s life. Before arranging transport, visitors can review services and enter a pickup and delivery location to explore vehicle estimates. A signed-in client can submit a selected option as a quote inquiry. After an order has been recorded, clients can look it up by reference and read the status and milestones returned by the service.

![Uniwave Logistics empty route-based estimate input interface alongside a summary of browser geocoding and server pricing boundaries](assets/readme/portal-tools-preview.webp)

_Empty route-based estimate interface rendered offline. External geocoding and routing calls (`LocationIQ` / `OSRM`) and live quote endpoints are blocked in this capture. Partner logos and restricted documents are excluded._

## Engineering the browser experience

### Keep language part of navigation

Service pages and self-service tools share a static HTML and JavaScript frontend. Hosting rewrites map the English and Vietnamese route prefixes to the corresponding pages. Shared JavaScript loads language dictionaries and applies labeled strings to controls and content. The page templates stay shared across the two language routes.

### Give shipment lookup its own request state

The lookup view presents loading, result, and error states. Starting a new lookup cancels the previous in-flight request. The browser turns the response into a status summary and milestone timeline using the order history supplied by the API.

### Keep estimates and inquiries distinct

The browser uses LocationIQ and OSRM to find places and derive route distance. It supplies that distance to the companion API, which returns estimates by eligible vehicle. When a signed-in client selects an option and submits an inquiry, the API records a quote lead. Order creation is a separate staff workflow. The site’s general contact form submits to a separate contact service.

## The frontend and API boundary

The frontend owns navigation, localization, and browser state. A shared request client handles JSON requests and session refresh for account flows. The FastAPI backend owns shipment history, estimate rules, and lead persistence. Both repositories are part of the same Uniwave Logistics product.

The project owner confirms production delivery. The integration described here is grounded in the [reviewed frontend revision](https://github.com/BillNotAGamer/uniwave-logistic/commit/207dd25511ddbe9349e942ac1222c6faaa87eb6e) and the companion source. Current production behavior was outside this documentation review.

## Project direction

Billy Tran directed the product and engineering work through a human-directed, AI-assisted workflow. AI-assisted tools supported implementation, documentation, and verification.

[Explore the portfolio case study](https://billytran-portfolio.netlify.app/en/work/logistics-client-portal) · [Companion backend repository](https://github.com/BillNotAGamer/uniwave-logistics-server)
