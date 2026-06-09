# My experience in building practical business applications with focus on usability and close client collaboration.


## Projects

### 1. Vet App
*Veterinary clinic operations platform*

- **Project type:** Veterinary practice management software
- **Stack:** `.NET 10`, `ASP.NET Core`, `Blazor Server`, `Entity Framework Core`, `PostgreSQL`, `SignalR`, `MudBlazor`, `Radzen`, `Serilog`
- **Delivery focus:** Workflow clarity, business logic accuracy, and continious refinement based on direct customer feedback

VetApp is a full business application for veterinary practice management. It brings client records, pet profiles, medical history, appointments, billing, reminders, inventory, and database maintenance into one connected system so the clinic can run daily operations without jumping between disconnected tools.

#### Key Features

- Client and pet management with linked profiles, warning states, notes, chip details, medical conditions, and visit history
- Medical records with reusable treatment templates, billing defaults, notes, and next-visit guidance
- Calendar scheduling for appointments and follow-up planning
- Wallet and invoice flows for paid visits, unpaid visits, product sales, tax and PDV handling, and financial summaries
- Inventory tracking with categories, search, stock add and remove actions, refill indicators, and low-stock alerts
- Global search across clients, pets, phone numbers, notes, chip numbers, and medical-record content
- Notifications and reminder logic tied to upcoming visits
- Database backup and restore tools for safer day-to-day operations

#### Customer Collaboration

This project required close collaboration with the customer throughout development. The app had to be adjusted repeatedly around real clinic workflows, changing priorities, and feedback from day-to-day use. That meant refining screen structure, warning visibility, reminder behavior, treatment template flows, billing details, and admin tools until the product matched the clinic's actual needs instead of forcing the clinic to adapt to generic software.

<details>
<summary><strong>Click To Expand Screenshot Gallery</strong></summary>

1. **Login**  
   Secure access point before entering the clinic workspace.

   ![VetApp login screen](./image/vetapp/login.png)

2. **Client List**  
   Central starting point for browsing and managing the clinic's client base.

   ![VetApp client list](./image/vetapp/client-list.png)

3. **Client Details**  
   Detailed owner profile with contact information, notes, pets, and visit context.

   ![VetApp client details](./image/vetapp/client-details.png)

4. **Client Warning State**  
   High-visibility alert mode for clients that need extra caution and immediate awareness.

   ![VetApp client warning state](./image/vetapp/client-warning.png)

5. **Pet Details**  
   Pet profile with medical context, notes, visit history, and upcoming care planning.

   ![VetApp pet details](./image/vetapp/pet-details.png)

6. **Wallet**  
   Financial overview covering paid work, unpaid visits, product sales, and stock-related spending.

   ![VetApp wallet dashboard](./image/vetapp/wallet.png)

7. **Inventory**  
   Stock tracking with categories, search, refill indicators, and quick quantity adjustments.

   ![VetApp inventory page](./image/vetapp/inventory.png)

8. **Treatment Template**  
   Reusable medical and billing templates that speed up consistent daily treatment workflows.

   ![VetApp treatment template page](./image/vetapp/treatment-template.png)

9. **Global Search**  
   Fast cross-app search for clients, pets, notes, phones, chip numbers, and record content.

   ![VetApp global search](./image/vetapp/global-search.png)

10. **Database Backup and Restore**  
    Operational safety tools for creating snapshots and restoring clinic data when needed.

    ![VetApp database backup and restore page](./image/vetapp/database-backup-restore.png)

</details>

---

### 2. Ubuntu Top Bar And Notification UX Enhancements
*Custom GNOME Shell extension and desktop workflow automation*

- **Stack:** `JavaScript (GJS)`, `GNOME Shell`, `CSS`, `Bash`, `Python`, `gsettings`, `notify-send`

I built a custom Ubuntu and GNOME top-bar solution to improve daily desktop usability around readability, quicker audio control, and clearer system feedback. The work increased the panel height, enlarged fonts and status icons, tightened spacing so the clock stayed readable, and filtered fake digital and HDMI outputs from Quick Settings so only real audio destinations stayed in the normal workflow.

The notifications enhancement was especially important. I redesigned GNOME notification banners to make them much more visible and readable by increasing their size, strengthening contrast, enlarging titles and body text, scaling icons, and improving the action-button styling. I also paired that with a keyboard-driven audio-output cycling flow that shows short confirmation notifications and reuses notification IDs so repeated output changes do not stack into noisy notification spam.

#### Key Features

- Custom GNOME Shell extension that programmatically resized the top bar and applied scoped styling
- Larger clock, stronger panel typography, and better icon sizing for day-to-day readability
- Quick Settings audio-device filtering that hid unwanted S/PDIF and HDMI outputs
- Output switching shortcut that cycled only real devices and displayed immediate confirmation notifications
- Notification UX redesign focused on visibility, readability, and faster feedback

<details>
<summary><strong>Click To Expand Screenshot Gallery</strong></summary>

1. **Enhanced Notification Example**  
   Enlarged, high-contrast notification styling designed to be easier to notice and read at a glance.

   ![Enhanced Ubuntu notification example](./image/ubuntu-notifications/notifications-example.png)

2. **Sound Output Toggle Confirmation**  
   Confirmation banner shown after cycling to another real audio output device.

   ![Ubuntu sound output toggle confirmation notification](./image/ubuntu-notifications/sound-output-toggle-confirmation.png)

</details>

---

### 3. VaktPray
*iOS prayer-time app for Bosnia and Herzegovina*

- **Stack:** `Swift`, `SwiftUI`, `WidgetKit`, `UserNotifications`, `BackgroundTasks`, `AVFoundation`, `UserDefaults`, `App Groups`

Developed VaktPray, an iOS prayer-time application for Bosnia and Herzegovina with multilingual Bosnian and English support, city-based daily prayer schedules, configurable prayer notifications, custom alert sounds, date-based timetable browsing, and WidgetKit countdown widgets for home and lock screen.

I also handled background refresh and shared app-widget state so prayer times and notifications stayed synchronized across the main app and the widgets, helping the experience remain reliable beyond the foreground app itself.

#### Key Features

- Daily prayer schedules by city for Bosnia and Herzegovina
- Bosnian and English language support
- Configurable prayer notifications and custom alert sounds
- Date-based timetable browsing for upcoming and past days
- Home-screen and lock-screen countdown widgets for the next prayer
- Background refresh and shared data flow between the app and widgets

<details>
<summary><strong>Click To Expand Screenshot Gallery</strong></summary>

1. **Prayer Times**  
   Main daily view showing prayer times and the next-prayer countdown context.
   <img src="image/vaktpray/prayer-times.jpg" height="800" width="400" alt="VaktPray prayer times screen]" />

2. **Settings And Notification Preferences**  
   Configuration screen for app behavior, reminders, and prayer-specific settings.
   <img src="image/vaktpray/settings-1.jpg" height="800" width="400" alt="VaktPray settings screen one" />

3. **Additional Settings**  
   Extended options for tailoring the prayer schedule and notification experience.
   <img src="image/vaktpray/settings-2.jpg" height="800" width="400" alt="VaktPray settings screen two" />

4. **Widgets**  
   Home-screen and lock-screen widgets that surface the next prayer and countdown at a glance.
   <img src="image/vaktpray/widgets.jpg" height="800" width="400" alt="VaktPray widgets" />

</details>
