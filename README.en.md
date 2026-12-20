[Português](README.md) | [English](README.en.md)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:2563EB,50:4F46E5,100:7C3AED&text=Sens%C3%B3ria&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Integrated%20management%20system%20for%20a%20SPA%20network&descSize=20&descAlignY=60" width="100%" alt="Sensória, integrated management system for a SPA network" />

![System screenshot](print.png)


<br />

![React](https://img.shields.io/badge/React-18-2563EB?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-7C3AED?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-336791?style=for-the-badge&logo=postgresql&logoColor=white)

<br />

**[▶ Try the demo](https://nathycarvalhodev.github.io/sensoria/)** · sample data, no installation needed

</div>

---

## 👋 Hi, I am Nathália

I am Nathália Carvalho, a software engineer and junior fullstack developer. At Territorialize, from August 2025 to May 2026, I led the junior automation and AI team and took part in building systems that run the day to day operation of real companies.

Sensória is one of those projects. This README is its manual, written by me, the way I would explain it to someone who has never seen the system: what it is, who it is for, what each area does and how you can test everything at your own pace.

If you only have two minutes, click the demo link above and browse the screens. If you want to understand the size of it, keep reading. I organized the text in short parts, with tables, so you can jump straight to what interests you.

---

## 📑 Table of contents

1. [What Sensória is](#-what-sensória-is)
2. [Who it was made for](#-who-it-was-made-for)
3. [The problem it solves](#-the-problem-it-solves)
4. [Results and impact](#-results-and-impact)
5. [Sensória in numbers](#-sensória-in-numbers)
6. [Map of the system areas](#-map-of-the-system-areas)
7. [Screen gallery](#-screen-gallery)
8. [Features by area](#-features-by-area)
9. [Step by step flows](#-step-by-step-flows)
10. [Technologies used](#-technologies-used)
11. [How the system works inside, in simple language](#-how-the-system-works-inside-in-simple-language)
12. [My role in the project](#-my-role-in-the-project)
13. [How to test the demo](#-how-to-test-the-demo)
14. [Honest notes](#-honest-notes)
15. [Quick glossary](#-quick-glossary)

---

## 🌿 What Sensória is

Sensória is an integrated management system made for a SPA network in Rio de Janeiro.

In practice, it is the place where the whole operation of the network happens:

* the client books a service on her phone;
* the front desk sees the agenda for the day and confirms the appointment;
* the professional checks her own schedule and her own payout closing;
* the unit follows its clients, cash flow and reports;
* the administration sees the whole network, with finance, indicators and settings.

All of this in the same system, with the same rules for everyone. No more each unit working in its own way, with a different spreadsheet and a notebook next to the phone.

In one sentence: **Sensória is the operating system of the business**. Booking, appointment, payment, review, commission and indicators all go through here.

---

## 👥 Who it was made for

The system has four user profiles. Each profile signs in, lands on the right screen and only sees what makes sense for that role.

| Profile | Who it is in real life | What the person does in the system |
| --- | --- | --- |
| 🛠️ Administration | Who runs the network | Sees all units, finance, indicators, settings and audit |
| 🏪 Franchise and unit | Who manages a unit | Operates agenda, clients, professionals, cash flow and reports for her own unit |
| 💆 Professional | Therapist who provides care at the SPA | Sees her own agenda, schedule, time clock, goal and payout closing |
| 📱 Client | Who buys the services | Books on her phone, uses vouchers, follows the club and manages her account |

This care with profiles is not a detail. It is what ensures, for example, that one unit does not see the clients of another, that the professional only sees her own agenda and that the client never lands on an administrative screen by accident.

Besides the four profiles, the system has public pages, for people who are not clients yet to get to know the services and clubs, and kiosk screens, designed for in person service at the unit.

---

## 🧩 The problem it solves

Before a system like this, a SPA network usually operates with a patchwork:

* old software for the agenda;
* spreadsheets to control vouchers and clubs;
* loose WhatsApp messages to confirm appointments;
* reports built by hand, every month, joining data from several sources;
* each unit solving the same problem in its own way.

The result is predictable. A voucher controlled on paper disappears. A commission calculated by hand creates arguments. Finance needs to reconcile data from five places to close the month. And nobody can answer a simple question with confidence, such as "which unit is performing best?".

Sensória solves this by bringing everything together in one place, with centralized rules and isolation by unit. In other words:

* **One single rule:** voucher validity, cancellation policy and commission calculation work the same way for the whole network.
* **Isolation by unit:** each unit sees only its own data. The administration sees everything.
* **A record of everything:** what happened stays saved, with history and audit, instead of depending on someone's memory.

---

## 🎯 Results and impact

Here I will not invent a pretty percentage to decorate the text. The impact of Sensória shows up in the way the operation works, and it can be described with facts from the project context itself:

| Project fact | What this changes in the operation |
| --- | --- |
| Network of 5 units in the same system | The administration sees the whole network in one place, and each unit keeps seeing only its own data |
| Catalog with 89 services | Service, price and description stay in a single registry, instead of each unit keeping its own list |
| 4 loyalty clubs | Club sale, benefit, use and renewal stay recorded in the system, with a dedicated screen to track expiration |
| Operation without loose spreadsheets | Voucher, club, commission and appointment are born recorded in the system, with history and audit, instead of depending on a parallel file and someone's memory |
| Agenda and finance in the same place | The booked appointment already talks to payment, commission and reports, so closing the month does not require joining data from several sources by hand |

In short: the network trades the patchwork for one single rule. Who provides care, who manages the unit and who runs the network look at the same information, each in her own profile. That is the result the system delivers day to day, with no invented number.

---

## 🔢 Sensória in numbers

These are the real numbers of the context the system was built for:

| Item | Number |
| --- | --- |
| Units in the network | 5 |
| Cataloged services | 89 |
| Loyalty clubs | 4 |
| System pages | 186 |
| User profiles | 4 |

There are 186 pages because the system is not just a pretty agenda. It covers administration, finance, indicators, CRM, marketing, communication, client area, professional area, franchise area, public pages and kiosk. Each of those areas has its own screens, which I detail below.

---

## 🗺️ Map of the system areas

Think of Sensória as a house with several rooms. This is the map:

| Area | What it is for | Who uses it |
| --- | --- | --- |
| Dashboard | Overview of the network or the unit, with the numbers of the day | Administration and franchise |
| Agenda | Bookings, blocks, waitlist and home service | Administration, franchise and professional |
| Clients and CRM | Registry, history, anamnesis, segments, scores and relationship journeys | Administration and franchise |
| Professionals | Team, schedules, time clock, goals, commissions and payout closing | Administration, franchise and professional |
| Services and products | Catalog with the 89 services, products and inventory | Administration |
| Clubs and subscriptions | The 4 loyalty clubs, sale, renewal and benefits | Administration, franchise and client |
| Vouchers | Creation, sale, use and control of vouchers | Administration, franchise and client |
| Sales | Goals, consultant ranking and sales commission closing | Administration |
| Finance | Accounts payable and receivable, cash flow, income statement, commissions and payouts | Administration and franchise |
| BI and indicators | LTV, RFM, cohorts, forecasts and analyses by unit and service | Administration |
| Reports | Occupancy, peak hours, cancellations, no-shows and productivity | Administration and franchise |
| Communication | WhatsApp center, campaigns, message templates and internal chat | Administration and franchise |
| Marketing | Campaigns, referrals, promotions and segmentation | Administration |
| Reviews | Client ratings and comments after the appointment | Administration and client |
| Client area | Portal on the phone to book, see vouchers, club and account | Client |
| Professional area | Agenda, schedule, time clock, goal and public profile | Professional |
| Franchise area | Complete unit operation in its own panel | Franchise |
| Public pages | Institutional site, catalog, clubs and open booking | Anyone |
| Kiosk | Check-in, store, vouchers and satisfaction survey at the unit | Client at the unit |
| Settings | Units, users, permissions, integrations and policies | Administration |

---

## 📸 Screen gallery

Now the visual tour. The screens below are from the demo, with sample data created only for presentation. No real client appears here. In each figure I tell you what to look at first, as if we were flipping through the manual together.

### Figure 1: the agenda for the day, professional by professional

![Sensória agenda in a time grid, with one column for each professional](agenda.png)

*Figure 1: the agenda is a time grid with one column for each professional. Each colored block is an appointment, with service and status. You can filter by unit and search for a client, without needing to call the unit to know who is providing care.*

### Figure 2: the client base with score and last visit

![Sensória client list, with indicators at the top and a client table](clientes.png)

*Figure 2: the clients screen brings together indicators at the top, such as active clients and churn risk, with the base table. Each row shows unit, last visit, total spent and score. This is where the team decides who deserves a relationship contact.*

### Figure 3: the overview of the network on a single screen

![Sensória dashboard with network overview, alerts and revenue](print.png)

*Figure 3: this is the overview that opens this README. It sums up the Sensória proposal: agenda, clients, clubs, finance and alerts talking in the same environment, so the whole network works with the same information.*

If any screen made you curious, the demo link is at the top of this README. Click and explore at your own pace, because the data is sample data and nothing breaks.

---

## ✨ Features by area

Now I will open each room and show what is inside. You can read only the areas that interest you.

### 🛠️ Administration

It is the control center of the network. From here, who runs it sees everything:

* **Network dashboard**, with the main numbers of the day and shortcuts to what needs attention.
* **Unit management**, with its own settings for each of the 5 units.
* **Users and permissions**, to create access and define each person's profile.
* **Audit**, to know who did what and when, including client audit.
* **General settings**, such as booking policies, cancellation policy, advance payment rules and the particularities of each unit.
* **Data import and export**, plus backup and a system health screen.
* **Flow tests**, an internal area to check whether the main paths of the system are behaving as they should.

### 📅 Agenda and appointments

The heart of the daily operation:

* **Visual agenda** of appointments, organized by unit, professional and time.
* **Time blocks**, for days off, maintenance and team breaks.
* **Work schedule** of the professionals, with schedule management for those who work as MEI (individual microentrepreneur).
* **Waitlist**, to take advantage of openings when a time slot becomes free.
* **Home service**, with its own agenda and configurable service regions.
* **No-show control**, with a history of missed appointments by client.
* **Cancellation and rescheduling policies** applied by the system itself, without depending on someone remembering the rule.

### 👩 Clients and CRM

This is where the relationship with who buys lives:

* **Complete client registry**, with profile, appointment history and anamnesis form.
* **CRM with segments**, to group clients by behavior and profile.
* **Client scores**, with criteria settings and a tracking panel.
* **Relationship journeys**, with a history of what has already been sent to each person.
* **Reviews**, to track satisfaction after each appointment.
* **Referral program**, for the client to refer friends and the network to track the result.

### 💆 Professionals

The team also has its own space:

* **Professional registry**, with an individual profile and a public portfolio for each one.
* **Schedules and time clock**, to organize who works when.
* **Individual goals**, with progress tracking.
* **Payout closing and commissions**, with each professional's amounts calculated by the system.
* **Professional ranking**, for management to see performance with data, not guesswork.

### 🛍️ Services, products and inventory

* **Service catalog** with the 89 services of the network, including photos and descriptions.
* **Product registry** for products sold at the units.
* **Inventory with movements**, to know what came in, what went out and what is running low.

### 🎟️ Clubs, subscriptions and vouchers

This is one of the most important parts for the network's recurring revenue:

* **The 4 loyalty clubs**, with their own plans, benefits and rules.
* **Club sales** directly through the system, with subscriber tracking.
* **Renewals**, with a dedicated screen so no club expires without anyone noticing.
* **Subscriptions**, with panel, plans and subscriber list.
* **Complete vouchers**: creation, sale, validity, use in the appointment and balance control.
* **Promotions and packages**, for commercial campaigns without messing up the catalog.

### 💰 Finance

Finance was made to close the month without suffering:

* **Accounts payable and accounts receivable**, with categories and suppliers.
* **Cash flow** and **income statement**, to see the health of the business.
* **Recurring expenses**, so the same bill does not need to be entered by hand every month.
* **Overdue accounts**, with a view of who owes money.
* **Commissions**, with configurable rules, calculation, goals and closing.
* **Therapist amounts**, with clear rules for how much each appointment generates.
* **Payouts to the partner hotel**, with its own split rules, detailed report and specific settings, because one of the units operates inside a hotel and has a financial model different from the others.
* **Payment gateway transactions and statement**, to check what really came in.
* **Projections and comparisons**, plus financial analysis by unit and by service.

### 📊 BI and indicators

BI stands for business intelligence. In plain language: turning operation data into answers.

* **BI panel** with the main indicators of the network.
* **LTV**, which shows how much a client is worth over time.
* **RFM**, which classifies clients by recency, frequency and purchase value.
* **Cohorts**, to follow groups of clients over the months.
* **Forecasts**, to help management plan ahead.
* **Analyses by unit and by service**, to know where the result is.

### 📈 Reports

* Agenda occupancy and peak hours.
* Cancellations and no-shows, with dedicated reports.
* Team productivity and professional ranking.
* Report center, with scheduled reports and a history of what has already been generated.
* Hotel payouts in report format, ready for checking.

### 💬 Communication and WhatsApp

The client lives on WhatsApp, so the system does too:

* **WhatsApp center**, to talk to clients without leaving the system.
* **Message campaigns**, with segmentation to speak to the right audience.
* **Reusable message templates**, for standardized confirmations, reminders and notices.
* **Communication settings**, including sending rules by unit.
* **Internal chat**, for the team to talk inside the system itself.
* **Escalation queue**, so no service conversation is forgotten.

### 📣 Marketing and sales

* **WhatsApp campaigns** and audience **segmentation**.
* **Referrals** tracked from start to finish.
* **Configurable promotions**.
* **Sales dashboard**, with goals, consultant ranking and sales commission closing.
* **My goal**, for each consultant to track her own result.

### 📱 Client area

A portal designed for the phone, in app format:

* **Home** with shortcuts to what the client uses most.
* **Book** a service in a few taps.
* **My appointments**, to view, reschedule or cancel.
* **My club**, with benefits and plan use.
* **My vouchers**, with balance and validity.
* **Referrals**, to invite friends.
* **Review** after the appointment.
* **Complete account**: personal data, addresses, payment methods, notifications, password, help and terms.

### 🌸 Professional area

* **My agenda**, with the appointments of the day.
* **My schedule** and **time clock**.
* **My payout closing**, with commissions and amounts to receive.
* **My goal**, with the progress of the month.
* **My professional profile**, which also becomes a public portfolio page.
* **Home service appointments** assigned to her.

### 🏪 Franchise area

Who manages a unit has a panel just for it:

* **Unit dashboard**, with the store numbers.
* **Agenda, clients and professionals** of the unit.
* **Unit finance**, with its own cash flow and reports.
* **Unit reports** and **settings** for what the unit can adjust.
* Everything isolated: one unit does not see the data of another.

### 🌐 Public pages and kiosk

* **Institutional site** presenting the network, services and units.
* **Club catalog** open for people who want to get to know it before buying.
* **Public booking and self-service**, for the client to book without needing to call.
* **Referral page** and **public review**.
* **Public professional portfolio**, for the client to choose who will provide care.
* **Kiosk at the unit**, with attraction, identification, check-in, store, cart, vouchers and satisfaction survey screens.

### 🔌 Integrations

The system talks to external services so nobody has to type the same thing twice:

* **Brazilian payment gateway**, for PIX, card, boleto (bank slip) and payment link, with automatic confirmation when the payment lands.
* **WhatsApp**, with a number per unit, automatic messages and campaigns.
* **Centralized service**, to organize support conversations.
* **Partner booking platform**, with synchronization, control panel and time conflict handling.
* **Webhooks**, which are automatic notices between systems, with a record for audit when something needs to be investigated.
* **Automations and AI** supporting repetitive tasks, client segmentation, forecasts and communication organization, always with the team in control of what is sent.

---

## 🔁 Step by step flows

A loose feature is one thing. What matters is how the pieces fit together day to day. These are four real flows of the system.

### Flow 1: booking an appointment

1. The client enters the portal on her phone, or the front desk opens the unit agenda.
2. She chooses the unit, the service and, if she wants, the professional.
3. The system shows only the times that are really free, already considering schedule, blocks and booked appointments.
4. The client confirms. If advance payment is configured, she pays right there.
5. The booking appears on the unit agenda and on the professional agenda.
6. The client receives the automatic confirmation on WhatsApp.
7. Close to the appointment time, the system sends the reminder. If she needs to reschedule or cancel, the network policy is applied automatically.
8. After the appointment, the client is invited to leave a review. The rating goes into the reports and her history.

### Flow 2: selling a loyalty club

1. The consultant presents the 4 clubs and helps the client choose the plan.
2. The sale is recorded in the system, on the club sales screen.
3. Payment is made through the gateway, by PIX, card or boleto (bank slip).
4. When the payment is confirmed, the club is activated on the client's account.
5. The client starts seeing the club in her portal, with benefits and use.
6. At each appointment, the system debits the benefit according to the plan rule.
7. Close to expiration, the renewals screen shows who needs to be contacted, and the team acts before losing the client.
8. The sale goes into the consultant's goals, the ranking and finance, with no duplicate manual entry.

### Flow 3: closing the month in finance

1. During the month, each sale, club, voucher and appointment is born recorded with amount, unit and person responsible.
2. Accounts payable and receivable are entered, and recurring expenses come in on their own.
3. The gateway confirms payments and the system settles the charges automatically.
4. Management checks cash flow, overdue accounts and the gateway statement.
5. Professional and consultant commissions are calculated by the configured rules.
6. The partner hotel payout is calculated by its own rule and checked in the specific report.
7. With everything reconciled, management reads the income statement and the comparisons by unit and decides the next step with numbers in hand, not impressions.

### Flow 4: talking to the client on WhatsApp

1. An event happens in the system: booking created, appointment reminder, voucher purchased, club close to expiring.
2. The system prepares the message using the template configured for that event.
3. The message goes out from the right unit number, so the client recognizes where it came from.
4. If the client replies, the conversation lands in the WhatsApp center, together with her history.
5. For campaigns, the team chooses a client segment, reviews the message and sends it in an organized way.
6. Everything stays recorded: what was sent, to whom and when. Nothing gets lost on an employee's personal phone.

---

## 🧰 Technologies used

| Layer | Technology | What it is for here |
| --- | --- | --- |
| Interface | React 18 | Building the 186 pages and the reusable components |
| Language | TypeScript 5 | Giving safety to the code and avoiding silly errors in production |
| Build tool | Vite 5 | Fast development and optimized delivery |
| Styling | Tailwind CSS 3 | Consistent, responsive look that is fast to maintain |
| Components | Radix and shadcn/ui | Accessible buttons, dialogs, menus and forms |
| Routes | React Router 6 | Navigation between the areas of each profile |
| Data on screen | React Query 5 | Fetching, caching and updating data without freezing the screen |
| Forms | React Hook Form and Zod | Clear validation, with error messages people understand |
| Charts | Recharts | BI, finance and report panels |
| Animations | Framer Motion | Smooth transitions, without weighing down the page |
| Database | PostgreSQL | Storing clients, agendas, clubs, finance and everything else |
| Backend | REST API and serverless functions | Business rules running on the server, securely |
| Payments | Brazilian gateway | PIX, card, boleto (bank slip) and payment link |
| Communication | WhatsApp and centralized service | Confirmations, reminders and campaigns |
| Automations and AI | Automatic flows and language models | Support in segmentation, forecasts and repetitive tasks |
| Tests | Vitest and Testing Library | Checking important behaviors of the system |

I make a point of separating things well: what is my code and the team's code stays in the system, and what is a specialized service, such as payment and messaging, stays with partners made for that. That is how a serious system is built.

---

## 🏗️ How the system works inside, in simple language

You do not need to be technical to understand this part. I promise.

Imagine a well organized restaurant:

* **The interface is the dining room.** It is what the client and the team see: screens, buttons, agenda, charts. It runs in the browser and on the phone, with no need to install a program.
* **The API is the waiter.** It takes the orders from the dining room to the kitchen and brings the answers back, always checking whether whoever ordered is allowed to order that.
* **The PostgreSQL database is the pantry and the record book.** It is where everything is stored in an organized way: clients, times, clubs, payments, commissions.
* **Serverless functions are the specialist cooks.** They run specific tasks on the server, such as confirming a payment, generating a voucher or sending a message, without needing a server running all the time just for that.
* **Security rules are the manager checking the order.** Each profile only accesses what is hers. The unit only sees its own data. The professional only sees her own agenda. This is applied on the server and in the database, not just by hiding a button on the screen, because hiding a button is not security.

A complete example: the client books on her phone. The interface shows the times, the API checks whether that time is really free, the database records the booking, a serverless function sends the confirmation on WhatsApp and finance already knows that appointment will generate revenue and commission. All in seconds, with nobody typing anything twice.

---

## 🙋 My role in the project

I am a software engineer and junior fullstack developer and, at Territorialize, I led the junior automation and AI team between August 2025 and May 2026.

On Sensória, my work went through:

* building and organizing screens for the administration, finance, BI, client, professional and franchise areas;
* turning business rules into system flows, such as clubs, vouchers, commissions and payouts;
* connecting the system to external payment, WhatsApp and service providers;
* creating automations to take repetitive tasks off the team's back;
* documenting the system in a manual and presentation, in language anyone in the operation can read;
* caring for the experience of who uses it, because a system the front desk does not understand becomes a spreadsheet again.

I believe good technology is the one that fades into the background and lets people work in peace. That is the mindset I used to build every part of this project.

---

## ▶️ How to test the demo

You can browse the system now, without installing anything:

**[https://nathycarvalhodev.github.io/sensoria/](https://nathycarvalhodev.github.io/sensoria/)**

A quick route to make good use of the visit:

1. **Start on the home page** and see how the network presents itself to people who are not clients yet.
2. **Enter the administrative area** and go through the dashboard, the agenda and the client list.
3. **Visit finance** and notice accounts, cash flow, commissions and payouts.
4. **Open BI** and see the LTV, RFM, cohort and forecast indicators.
5. **Go through clubs and vouchers** to understand the loyalty part.
6. **See the WhatsApp center** and the message campaigns.
7. **Switch to the client area** and imagine the experience on the phone: booking, seeing the club, seeing vouchers.
8. **Finish in the professional and franchise areas**, to see how each profile sees only what is hers.

You can click without fear. The demo uses sample data, so nothing you do there affects a real operation.

---

## 🤝 Honest notes

I prefer to be transparent with you:

* **This is a demo.** The public link runs with sample data, created only for presentation. No real client, no real payment and no real unit are involved.
* **The demo does not persist.** What you create, edit or delete during the test is not saved permanently. It is an environment to get to know the screens and flows, not to operate.
* **Some integrations appear in simulated form** in the demo, such as payments and WhatsApp sends, precisely so nobody charges or messages a real person during a test.
* **The complete project code stays in a private repository**, because it was made for a real operation, with the client's business rules. This repository presents the project, the demo and the documentation.
* **The numbers cited here are those of the real project context**: 5 units, 89 services, 4 clubs and 186 pages. I did not invent a result metric to decorate the README.

If you are a recruiter or a technical person evaluating my work, I am happy to talk about the decisions behind each area, show the flows calmly and explain what I would do differently today. Learning from your own code is also part of the job.

---

## 📖 Quick glossary

| Term | Meaning in plain language |
| --- | --- |
| BI | Business intelligence: using data to decide better |
| CRM | Client relationship management |
| Income statement | Statement that shows whether the operation made a profit or a loss |
| LTV | How much revenue a client generates over time |
| RFM | Client classification by recency, frequency and value |
| No-show | When the client books and does not show up |
| Voucher | Credit the client buys or earns and uses on a service |
| Club | Loyalty plan with recurring benefits |
| Webhook | Automatic notice one system sends to another |
| Serverless | Functions that run on the server on demand, with no fixed server |
| REST API | The standardized way the screen talks to the server |
| Kiosk | Self-service screen installed at the unit |

---

<div align="center">

Made with care by **Nathália Carvalho**, software engineer and fullstack developer, automation and AI.

**[▶ Try the Sensória demo](https://nathycarvalhodev.github.io/sensoria/)**

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:7C3AED,50:4F46E5,100:2563EB&section=footer" width="100%" alt="" />

</div>
