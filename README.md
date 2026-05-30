# BusBookingSystem

A console-based Bus Booking System in Java. reference (per-feature `View` + package-private `Model`, singleton in-memory
repository, DTOs, and small util helpers).

## Requirements implemented (from `Bus_Booking_System3-1.pdf`)

- Passenger registration & login (the **first registered user is promoted to Admin**)
- Bus search by source / destination / travel date
- Seat booking with payment (UPI / Card)
- Booking cancellation with automatic refund
- Booking history view
- Admin: add, update, delete buses; view all bookings

## Project layout

```
src/com/zsgs/busbooking/
├── BusBookingApplication.java        # entry point + landing menu
├── util/
│   ├── ConsoleInput.java             # single shared Scanner
│   ├── ParseHelper.java              # date/int/double/yes-no parsing
│   └── HashHelper.java               # SHA-256 password hashing
├── data/
│   ├── dto/                          # Plain DTOs with enums
│   │   ├── User.java
│   │   ├── Bus.java
│   │   ├── Booking.java
│   │   ├── Payment.java
│   │   └── LoginRequest.java
│   └── repository/
│       └── BusBookingDB.java         # singleton in-memory store
└── features/
    ├── signup/      SignUpView + SignUpModel
    ├── signin/      SignInView + SignInModel
    ├── home/        HomeView  + HomeModel        (routes by Role)
    ├── bus/
    │   ├── add/     BusAddView + BusAddModel
    │   ├── update/  BusUpdateView + BusUpdateModel
    │   ├── delete/  BusDeleteView + BusDeleteModel
    │   ├── list/    BusListView + BusListModel
    │   └── search/  BusSearchView + BusSearchModel
    └── booking/
        ├── create/  BookingCreateView + BookingCreateModel
        ├── cancel/  BookingCancelView + BookingCancelModel
        ├── history/ BookingHistoryView + BookingHistoryModel
        └── all/     BookingAllView + BookingAllModel  (admin)
```

## Architecture pattern (same as ThiranX)

- **View** is `public`, owns the prompts, holds a `Scanner` from
  `ConsoleInput.getScanner()`.
- **Model** is package-private, validates input and talks to the singleton
  `BusBookingDB`. It calls back into the View via package-private callbacks
  (`onXxxSuccess`, `onXxxFailed`).
- DTOs are plain getter/setter classes with nested status enums.
- IDs are auto-generated string codes: `USR00001`, `ADM00001`, `BUS00001`,
  `BKG00001`, `PAY00001`.

## Build & run

```bash
find src -name "*.java" > sources.txt
javac -d out @sources.txt
java -cp out com.zsgs.busbooking.BusBookingApplication
```

## Notes

- Passwords are hashed with SHA-256 (`util/HashHelper`).
- Storage is in-memory only; data is lost on exit.
- The first user created is registered as `ADMIN`; all subsequent users are
  `PASSENGER` (the requirements PDF separates Admin and User features but does
  not specify how an admin is bootstrapped, where the first user becomes a Manager).
- Seat selection rejects already-booked seats per (bus, travel date).
- Cancelling a confirmed booking marks the linked `Payment` as `REFUNDED` and
  restores the bus's available seat count.
