# POS_System_Showcase
# POS System – Android Point-of-Sale App

> An Android point-of-sale app **used every day by a real café** to take orders, apply discounts, record payments and track sales.

**Note:** The source code is in a private repository because a live business uses it. This repo shows the project's features, architecture and screenshots. A code walkthrough or live demo is available on request.

---

## Screenshots

| Login | Menu | Drink Options |
|:---:|:---:|:---:|
| <img src="screenshots/1-login.png" width="220"> | <img src="screenshots/2-menu.png" width="220"> | <img src="screenshots/3-drink-options.png" width="220"> |

| Cart & Checkout | Sales Reports |
|:---:|:---:|
| <img src="screenshots/4-cart.png" width="220"> | <img src="screenshots/5-sales-report.png" width="220"> |

<sub>Sales figures are blurred to protect the business's data.</sub>

---

## Features

**Ordering**
- Menu grouped by category, with item photos
- Drink customisation options per item
- Cart with quantity editing
- Discounts as a **percentage** or a **fixed amount**
- Payment methods: **Cash**, **E-Wallet** and **Delivery**

**Sales & Reporting**
- **Daily, monthly and yearly** sales reports, filterable by payment method
- Export reports to **Excel (.xlsx)** and **PDF**
- Email reports directly from the app
- **Bluetooth thermal receipt printing** (ESC/POS)

**Menu Management**
- Add and delete categories and menu items
- Upload item images to the cloud

**Reliability**
- **Offline-first**: orders are saved locally and sync to the cloud when the device is back online, so a dropped connection never stops sales

---

## Tech Stack

| Area | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM (ViewModel + Repository) |
| Local storage | Room (SQLite) |
| Background sync | WorkManager (periodic, network-aware) |
| Backend | Firebase Authentication, Cloud Firestore, Cloud Messaging |
| Images | Cloudinary |
| Reports | Apache POI (Excel), iText 7 (PDF), JavaMail |
| Printing | ESC/POS over Bluetooth |

---

## Architecture

```
 Jetpack Compose UI
         │
     ViewModels
         │
    Repositories ──────────────► Cloudinary (menu images)
         │
   Room database  (offline-first: every order is saved here first)
         │
    WorkManager   (periodic sync whenever a network is available)
         │
 Firebase Firestore  ◄──►  Firebase Auth / FCM
```

---

## In Production

- Used daily by a real café since deployment
- Over 2,000 orders recorded
- Built and maintained by [Cheng Shin Nie](https://github.com/shinnie221)

---

## Related Project

- [**Colfi**](https://github.com/shinnie221/colfi): the customer-facing coffee-shop ordering app
