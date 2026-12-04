# Biteye Group corporate website

During my final-year CESI internship at Biteye Group (January to June 2023), I independently developed and launched the Biteye corporate website with Laravel and Vue.js.

[Visit biteye-group.com](https://biteye-group.com/)

## What it does

- Presents Biteye and its VISION real-estate software and Vision Workspace offering on public pages.
- Collects contact requests and appointment bookings from prospects.
- Gives clients a private space for appointments, quotes, invoices and payments.
- Gives the Biteye team an admin space for users, permissions and site content.

## Public site

<p align="center"><img src="assets/screens/biteye-landing-desktop.webp" width="88%" alt="Biteye home page: the number one real estate development software"></p>
<p align="center"><img src="assets/screens/biteye-landing-product-desktop.webp" width="88%" alt="Home page section presenting the VISION dashboard"></p>

## Client and admin space

<p align="center"><img src="assets/screens/biteye-dashboard-desktop.webp" width="88%" alt="Dashboard with summary tiles and charts"></p>
<p align="center"><img src="assets/screens/biteye-dashboard-dark-desktop.webp" width="88%" alt="Dashboard in dark mode"></p>
<p align="center"><img src="assets/screens/biteye-sales-desktop.webp" width="88%" alt="Overview with revenue charts"></p>

## On mobile

<p align="center">
  <img src="assets/screens/biteye-landing-mobile.webp" width="30%" alt="Home page on mobile">
  <img src="assets/screens/biteye-dashboard-dark-mobile.webp" width="30%" alt="Dashboard on mobile, dark mode">
  <img src="assets/screens/biteye-payments-mobile.webp" width="30%" alt="Payments on mobile">
</p>

<sub>Screenshots come from a local run of the current site with fictional demo data (invented clients, amounts and users). The interface is in French.</sub>

## Architecture

Laravel serves the site and Inertia.js connects its routes to a Vue.js interface styled with Tailwind CSS. The same application holds the public pages and the authenticated client and admin spaces, with role-based permissions.

## My role

I designed, developed and launched the website on my own during the internship. After the internship, Biteye hired me full-time as a full-stack developer.
