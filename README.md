<div align="center">

<img src="docs/images/banner.svg" alt="LumaStay: stay somewhere worth remembering. A hotel at night with its windows lighting up." width="100%">

<br><br>

![.NET 8](https://img.shields.io/badge/.NET_8-1a1a2e?style=for-the-badge&logo=dotnet&logoColor=f5cf8e)
![EF Core 8](https://img.shields.io/badge/EF_Core_8-1a1a2e?style=for-the-badge&logo=nuget&logoColor=f5cf8e)
![SQL Server](https://img.shields.io/badge/SQL_Server-1a1a2e?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT_auth-1a1a2e?style=for-the-badge&logo=jsonwebtokens&logoColor=f5cf8e)
![Bootstrap 5](https://img.shields.io/badge/Bootstrap_5-1a1a2e?style=for-the-badge&logo=bootstrap&logoColor=f5cf8e)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-1a1a2e?style=for-the-badge&logo=javascript&logoColor=f5cf8e)

**LumaStay is a full-stack hotel reservation system.**<br>
Guests find a room, book it and review their stay. Administrators run the hotels behind it.

[**Run it**](#run-it-in-two-minutes) &nbsp;·&nbsp; [**Tour**](#take-the-tour) &nbsp;·&nbsp; [**Booking engine**](#how-a-room-gets-booked) &nbsp;·&nbsp; [**Architecture**](#architecture) &nbsp;·&nbsp; [**API**](#api-reference)

</div>

<br>

<img src="docs/images/home.webp" alt="LumaStay home page with a search bar for destination, dates and guests above a grid of hotels" width="100%">

## What you can do

<table>
<tr>
<th width="50%" align="left">🛎️ As a guest</th>
<th width="50%" align="left">🗝️ As an administrator</th>
</tr>
<tr>
<td valign="top">

- **Search** by city or hotel name, dates and party size
- **See only hotels that can host you** for every night of the stay
- **Book a room** and follow it from pending to completed
- **Cancel** a confirmed booking yourself
- **Review** a hotel once your stay is complete

</td>
<td valign="top">

- **Watch the business** on a dashboard with booking charts
- **Confirm, reject, cancel or complete** reservations
- **Manage hotels** and their details
- **Manage room types**, prices and capacity
- **Set inventory** for each room type, day by day

</td>
</tr>
</table>

## Run it in two minutes

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). No database, Node or build step is required.

```bash
git clone https://github.com/dimyanaehab/Hotel-Reservation-System.git
cd Hotel-Reservation-System/backend/HotelReservation.Api/HotelReservation.API
dotnet run -- --ConnectionStrings:DefaultConnection=
```

| Open | To see |
| --- | --- |
| <http://localhost:5007> | The website |
| <http://localhost:5007/admin/dashboard.html> | The admin dashboard |
| <http://localhost:5007/swagger> | Interactive API docs |

The app starts with **36 hotels in 11 cities**, 90 days of room inventory, and 74 bookings in every status. Sign in with a demo account:

| Role | Email | Password |
| --- | --- | --- |
| 🗝️ Administrator | `admin@lumastay.test` | `Admin123!` |
| 🛎️ Guest | `customer@swagger.test` | `Customer123!` |

> [!IMPORTANT]
> Keep the empty `--ConnectionStrings:DefaultConnection=` at the end of the command. It selects a private in-memory database that resets on every restart. Without it, the app connects to the SQL Server in `appsettings` **and adds the demo data to it**.

## Take the tour

<table>
<tr>
<td width="50%"><img src="docs/images/details.webp" alt="Hotel page with a large photo, the hotel description and its room types with nightly prices"><br><b>Hotel page</b><br>Room types, nightly prices and live availability.</td>
<td width="50%"><img src="docs/images/my-bookings.webp" alt="My Bookings page with status totals and a card for each reservation"><br><b>My bookings</b><br>Every reservation with its current status.</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/reviews.webp" alt="Reviews page with an average rating, star filters and verified guest reviews"><br><b>Reviews</b><br>Each one is tied to a completed stay.</td>
<td width="50%"><img src="docs/images/admin-dashboard.webp" alt="Admin dashboard with totals, a booking trend line chart and a booking status doughnut chart"><br><b>Admin dashboard</b><br>Totals, trends and what needs attention.</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/admin-bookings.webp" alt="Admin bookings page with confirm, reject and cancel buttons on each reservation"><br><b>Reservations desk</b><br>Only the actions a booking's status allows.</td>
<td width="50%"><img src="docs/images/admin-hotels.webp" alt="Admin properties page with a searchable grid of hotels and edit and delete buttons"><br><b>Properties</b><br>Add, edit and search the hotel portfolio.</td>
</tr>
</table>

## How a room gets booked

Two guests want the last room on the same night. Only one can have it.

LumaStay tracks inventory **per room type, per night**. A booking checks every night of the stay and reserves them all inside one serializable transaction. If a single night is full, nothing is saved.

```mermaid
sequenceDiagram
    autonumber
    actor Guest
    participant API as Bookings API
    participant Service as Booking service
    participant DB as SQL Server

    Guest->>API: POST /api/bookings
    API->>Service: User ID from the JWT, plus dates and room
    Service->>Service: Check dates and guest count
    Service->>DB: Begin serializable transaction
    Service->>DB: Read inventory for every night
    alt Every night has a free room
        Service->>DB: Add 1 sold room per night, save booking
        Service->>DB: Commit
        API-->>Guest: 201 Created (Pending)
    else Any night is full or not configured
        Service->>DB: Roll back
        API-->>Guest: 409 Conflict
    end
```

The database is the second line of defence: a check constraint makes it impossible to store more sold rooms than total rooms.

### The life of a booking

```mermaid
stateDiagram-v2
    [*] --> Pending: Guest books, room is held
    Pending --> Confirmed: Admin confirms
    Pending --> Rejected: Admin rejects
    Pending --> Cancelled: Admin cancels
    Confirmed --> Cancelled: Guest or admin cancels
    Confirmed --> Completed: Admin, from check-out day
    Completed --> [*]: Guest can leave one review
    Rejected --> [*]: Room released
    Cancelled --> [*]: Room released
```

## Architecture

Four .NET projects, each with one job. The frontend is plain HTML, CSS and JavaScript, served by the API during development.

```mermaid
flowchart TB
    Browser["🌐 <b>Frontend</b><br/>Guest site and admin dashboard"]
    API["<b>API</b><br/>Controllers, JWT, Swagger"]
    App["<b>Application</b><br/>Services, interfaces, DTOs"]
    Infra["<b>Infrastructure</b><br/>EF Core context, migrations, demo data"]
    Domain["<b>Domain</b><br/>Entities and enums"]
    DB[("SQL Server<br/>or in-memory")]

    Browser -->|JSON over HTTP| API
    API --> App
    App --> Infra
    App --> Domain
    Infra --> Domain
    Infra --> DB
```

<details>
<summary><b>Data model</b></summary>
<br>

```mermaid
erDiagram
    USER ||--o{ BOOKING : makes
    USER ||--o{ REVIEW : writes
    HOTEL ||--o{ ROOM_TYPE : offers
    HOTEL ||--o{ BOOKING : receives
    HOTEL ||--o{ REVIEW : receives
    ROOM_TYPE ||--o{ ROOM_INVENTORY : "has per night"
    ROOM_TYPE ||--o{ BOOKING : "is booked as"
    BOOKING ||--o| REVIEW : "earns at most one"

    USER {
        int Id PK
        string Email UK
        string PasswordHash
        string Role "User or Admin"
    }
    HOTEL {
        int Id PK
        string Name
        string City
        int Stars "1 to 5"
    }
    ROOM_TYPE {
        int Id PK
        int HotelId FK
        string Name "unique per hotel"
        int Capacity
        decimal BasePrice
    }
    ROOM_INVENTORY {
        int Id PK
        int RoomTypeId FK
        date Date "unique per room type"
        int TotalRooms
        int SoldRooms
    }
    BOOKING {
        int Id PK
        int UserId FK
        int HotelId FK
        int RoomTypeId FK
        date CheckIn
        date CheckOut
        decimal TotalPrice
        string Status
    }
    REVIEW {
        int Id PK
        int UserId FK
        int HotelId FK
        int BookingId FK "unique"
        int Rating "1 to 5"
        string Comment
    }
```

</details>

<details>
<summary><b>Project structure</b></summary>
<br>

```text
Hotel-Reservation-System
├── backend/HotelReservation.Api
│   ├── HotelReservation.API              Controllers, configuration, startup
│   ├── HotelReservation.Application      Business services, interfaces, DTOs
│   ├── HotelReservation.Domain           Entities and enums
│   ├── HotelReservation.Infrastructure   EF Core context, migrations, demo data
│   └── HotelReservation.sln
├── frontend
│   ├── *.html, css, js                   Guest website
│   └── admin                             Admin dashboard
└── docs                                  Documentation and images
```

</details>

### Security

- Passwords are hashed with **BCrypt** and never stored as text.
- Sign-in returns a **JWT** that is valid for one day. The API checks its signature, issuer, audience and expiry.
- Every `/api/admin` endpoint requires the **Admin role**. The API enforces this, not just the page.
- Guests can cancel and review **only their own** bookings. The user ID always comes from the token.

## API reference

There are 24 endpoints. To try the protected ones in [Swagger](http://localhost:5007/swagger), sign in through `POST /api/auth/login`, select **Authorize** and paste the token.

<details open>
<summary><b>🌍 Public</b></summary>
<br>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create a guest account |
| `POST` | `/api/auth/login` | Sign in and receive a token |
| `GET` | `/api/hotels` | Search by `city`, `checkIn`, `checkOut`, `guests` |
| `GET` | `/api/hotels/{id}` | Get one hotel |
| `GET` | `/api/hotels/{hotelId}/room-types` | List a hotel's room types |
| `GET` | `/api/hotels/{hotelId}/reviews` | List a hotel's reviews |
| `GET` | `/api/room-types/{id}` | Get one room type |
| `GET` | `/api/room-types/{id}/availability` | Check each night between `from` and `to` |

</details>

<details>
<summary><b>🛎️ Signed-in guests</b></summary>
<br>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/bookings` | Book a room |
| `GET` | `/api/me/bookings` | List your bookings |
| `PATCH` | `/api/bookings/{id}/cancel` | Cancel your confirmed booking |
| `POST` | `/api/hotels/{hotelId}/reviews` | Review a completed stay |

</details>

<details>
<summary><b>🗝️ Administrators</b></summary>
<br>

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/admin/bookings` | List bookings, with an optional `status` filter |
| `PATCH` | `/api/admin/bookings/{id}/confirm` | Confirm a pending booking |
| `PATCH` | `/api/admin/bookings/{id}/reject` | Reject it and release the room |
| `PATCH` | `/api/admin/bookings/{id}/cancel` | Cancel it and release the room |
| `PATCH` | `/api/admin/bookings/{id}/complete` | Complete it, from check-out day |
| `POST` | `/api/admin/hotels` | Add a hotel |
| `PUT` | `/api/admin/hotels/{id}` | Update a hotel |
| `DELETE` | `/api/admin/hotels/{id}` | Delete a hotel |
| `POST` | `/api/admin/hotels/{hotelId}/room-types` | Add a room type |
| `PUT` | `/api/admin/room-types/{id}` | Update a room type |
| `DELETE` | `/api/admin/room-types/{id}` | Delete an unused room type |
| `PUT` | `/api/admin/room-inventory` | Set the rooms for one date |

</details>

**Try it:** find a hotel in Cairo for two.

```bash
curl "http://localhost:5007/api/hotels?city=Cairo&guests=2"
```

## Use your own SQL Server

Store the connection string with .NET user secrets, so it stays out of Git. Run this from the `HotelReservation.API` folder:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your connection string>"
dotnet run
```

In Development, the first start creates the tables in an empty database and adds the demo data.

<details>
<summary><b>Settings for other environments</b></summary>
<br>

Set these as environment variables:

| Variable | Purpose |
| --- | --- |
| `ConnectionStrings__DefaultConnection` | SQL Server connection string. Required outside Development. |
| `Jwt__Key` | Secret that signs tokens. Use at least 64 random characters. |
| `Jwt__Issuer`, `Jwt__Audience` | Optional. Defaults are in `appsettings.json`. |

Before you deploy:

- The API serves the `frontend` folder only in Development, so host those files separately.
- Pages call `http://localhost:5007/api`. Change `baseUrl` in `frontend/js/api.js` to your API address.
- Tables are created automatically only in Development. A migration is in `HotelReservation.Infrastructure/Data/Migrations`. To run it with `dotnet ef`, first add the `Microsoft.EntityFrameworkCore.Design` package to `HotelReservation.API`.

</details>

## What's next

- [ ] Automated tests for the booking rules
- [ ] Password reset by email
- [ ] Online payment

## The team

Built during the MCV internship by **Dimyana Ehab Sidrak**, **Mina Samaan Zakaria**, **Youssef Fares Antoun**, **Sara Samir** and **Nour Amr**.

See everyone's work on the [contributors page](https://github.com/dimyanaehab/Hotel-Reservation-System/graphs/contributors).

<div align="center">
<br>

**If LumaStay helped you, leave the light on with a ⭐**

</div>
