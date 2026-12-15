# Unleashing Potentials

A full-stack e-commerce and service-booking web platform designed to connect local tradespeople and service providers (plumbers, electricians, painters, tailors) directly with local customers.

## Problem Solved
Bridged the digital visibility gap for independent local artisans by providing a searchable service directory, online service booking, shopping basket/checkout workflow, and a dedicated dashboard for service providers.

## Tech Stack
* **Backend:** C#, ASP.NET Web Forms
* **Database:** Microsoft SQL Server / T-SQL (`officialscript.sql`)
* **Frontend:** HTML, CSS, JavaScript, Responsive Master Pages (`Site.Master` & `Site.Mobile.Master`)
* **Tools & Version Control:** Visual Studio 2022, SQL Server Management Studio (SSMS), Git & GitHub

## Key Features
* **Service Directory & Discovery:** Categorized browsing of local services and verified service provider profiles (`ServiceCategories.aspx`, `ServiceProviders.aspx`, `ProviderProfile.aspx`).
* **End-to-End Booking & Checkout Flow:** Service selection, basket management, checkout processing, and real-time booking status tracking (`Basket.aspx`, `Checkout.aspx`, `BookingConfirmation.aspx`, `BookingStatus.aspx`).
* **Role-Based Accounts & Dashboards:** Separate registration, authentication, and management portals for customers, service providers, and system administrators (`Register.aspx`, `RegisterServiceProvider.aspx`, `ServiceProviderDashboard.aspx`, `Admin.aspx`).
* **Customer Trust & Engagement:** Verified customer review system, promotional offers, and direct contact channels (`LeaveReview.aspx`, `Promo.aspx`, `Contact.aspx`).

## Database Setup
The complete relational database schema, tables, and seed data are included in `officialscript.sql` in the root of this repository.
