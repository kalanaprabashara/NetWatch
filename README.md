# NetWatch — Network Monitoring Dashboard

A responsive, premium-style network operations dashboard built with vanilla HTML, CSS and JavaScript.

## Features
- Network overview with sample uptime, latency, throughput and device metrics
- Animated traffic charts drawn with the HTML Canvas API
- Illustrative network topology map
- Searchable device inventory with status filters
- Sample system alerts
- IPv4 address validation and address classification
- CIDR subnet calculator (network, mask, broadcast and usable host range)
- Clearly labelled simulated latency test
- Responsive dark UI

## Important demo limitations
This project is a **static frontend demo** for GitHub Pages. Device inventory, uptime, traffic charts, alerts and latency-test output are sample/simulated values. It does not discover devices, capture network traffic, or send ICMP ping packets. IPv4 validation and subnet calculations run locally in the browser.

## Run locally
Open `index.html` in a browser. For best results, use VS Code Live Server.

## Deploy to GitHub Pages
1. Create a new public repository named `NetWatch`.
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for the Pages deployment to finish. Your site will be available at:
   `https://YOUR-USERNAME.github.io/NetWatch/`

## Suggested portfolio description
**NetWatch — Network Monitoring Dashboard** is a responsive network operations interface featuring an interactive topology map, device inventory, traffic visualizations, system alerts, IPv4 analysis and CIDR subnet calculations. Built with HTML5, CSS3 and vanilla JavaScript. The monitoring metrics are simulated for demonstration; IP validation and subnet calculations are functional client-side utilities.

## Tech stack
HTML5 · CSS3 · JavaScript · Canvas API · GitHub Pages
