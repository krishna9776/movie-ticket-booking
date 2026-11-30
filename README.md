
# 🎬 Movie Theatre Seat Booking & Show Management System

A console-based **Movie Ticket Booking System** developed using C++ and Object-Oriented Programming (OOP) concepts. This project allows users to view available movies, check seat layouts, book and cancel seats, and maintain booking history using file handling.

## 📌 Project Overview

The Movie Theatre Seat Booking System is designed to manage movie shows and seat reservations in a theatre. It provides an interactive menu through which users can select movies, book available seats, cancel existing bookings, and check theatre occupancy.

The system also uses file handling to store booking records and seat availability, ensuring that booking information is maintained even after the program is closed.

## ✨ Features

- 🎥 **Multiple Movies:** Choose from three available movies.
- 💺 **Seat Layout:** View the seat arrangement for each movie.
- 🎟️ **Seat Booking:** Book available seats by selecting a row and seat number.
- ❌ **Seat Cancellation:** Cancel previously booked seats.
- 📊 **Occupancy Report:** View booked seats, available seats, and occupancy percentage.
- 📁 **File Handling:** Store and retrieve booking and seat information.
- 🔢 **Unique Booking ID:** Automatically generate booking IDs.
- ⚠️ **Exception Handling:** Handle invalid seat selections and already-booked seats.
- 📜 **Booking History:** View previous booking and cancellation records.

## 🎞️ Available Movies

| Movie | Show Time |
|---|---|
| Avengers | 10:00 AM |
| Avatar 2 | 2:00 PM |
| Spider-Man | 6:00 PM |

## 🪑 Seat Arrangement

Each movie has a separate screen containing 10 seats.

- Row A: A1, A2, A3, A4, A5
- Row B: B1, B2, B3, B4, B5

**Seat Indicators:**
- `[ A1 ]` – Available Seat
- `[ X ]` – Booked Seat

## 🛠️ Technologies Used

- **Programming Language:** C++
- **Concepts:** Object-Oriented Programming
- **File Handling:** `ifstream`, `ofstream`
- **Exception Handling:** `try`, `catch`, `throw`
- **Header Files:** `iostream`, `fstream`, `string`, `stdexcept`

## 🧠 OOP Concepts Implemented

| Concept | Implementation |
|---|---|
| Classes and Objects | Seat, Screen, Show and Booking classes |
| Constructors | Initialize seats and movie shows |
| Encapsulation | Data and related functions organized into classes |
| Static Data Member | Shared booking counter |
| Array of Objects | Multiple seats and movie shows |
| Exception Handling | Handle invalid and unavailable seat bookings |

## 📂 Project Structure

```text
movie-ticket-booking/
│
├── ticketbooking.cpp   # Main C++ source code
├── bookings.txt        # Stores booking and cancellation history
├── seats.txt           # Stores seat booking status
├── counter.txt         # Stores the latest booking ID
└── README.md           # Project documentation
```

## 📁 File Handling

The project uses three text files to maintain records:

**1. bookings.txt**
- Stores booking IDs.
- Stores movie names and selected seats.
- Maintains cancellation records.

**2. seats.txt**
- Stores the booking status of every seat.
- Restores previously booked seats when the program starts.

**3. counter.txt**
- Stores the latest booking ID.
- Helps generate the next booking ID when the program restarts.

## ⚙️ How to Run the Project

**Step 1: Clone the repository**

```bash
git clone https://github.com/krishna9776/movie-ticket-booking.git
```

**Step 2: Open the project folder**

```bash
cd movie-ticket-booking
```

**Step 3: Compile the program**

```bash
g++ ticketbooking.cpp -o movie
```

**Step 4: Run the program**

For Windows:

```bash
movie.exe
```

For Linux/macOS:

```bash
./movie
```

## 📋 Main Menu

The program provides the following options:

```text
===== MOVIE THEATRE MANAGEMENT =====

1. Display Movies
2. Display Seat Layout
3. Book Seat
4. Cancel Seat
5. Occupancy Report
6. Booking History
7. Exit

Enter choice:
```

## 🎯 Learning Outcomes

Through this project, we learned:

- Implementation of real-world problems using C++.
- Designing and managing multiple classes and objects.
- Applying OOP concepts in a practical project.
- Working with text files for permanent data storage.
- Handling runtime errors using exception handling.
- Managing seat reservations and booking records.

## 🚀 Future Improvements

- Add a graphical user interface (GUI).
- Implement different ticket pricing categories.
- Add customer details and payment integration.
- Support multiple screens and larger seat layouts.
- Add user authentication and administrator access.

## 👨‍💻 Author

**Krishna Sharma**

GitHub: [@krishna9776](https://github.com/krishna9776)

---

⭐ If you find this project useful, consider giving this repository a star!
