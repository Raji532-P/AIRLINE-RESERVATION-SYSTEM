# AIRLINE-RESERVATION-SYSTEM
A Java-based Airline Reservation System using OOP concepts like inheritance, polymorphism, and exception handling to manage flight booking and cancellation.
Airline Reservation System (Java)

Project Overview

The Airline Reservation System is a console-based Java application developed to manage flight bookings efficiently. It demonstrates core Object-Oriented Programming (OOP) concepts such as inheritance, polymorphism, encapsulation, and exception handling.

The system allows users to view available flights, book seats, cancel bookings, and check flight details through a menu-driven interface.

---
Features

* View all available flights
* Book seats on a flight
* Cancel booked seats
* Search flight by flight number
* Handles invalid inputs using exception handling
* Simple and user-friendly console interface

---

Technologies Used

* Java
* Object-Oriented Programming (OOP)
* ArrayList (Collections Framework)
* Exception Handling

---
Project Structure

```
AirlineReservationSystem.java

Classes:
- Flight (Parent Class)
- DomesticFlight (Child Class)
- InternationalFlight (Child Class)
- AirlineReservationSystem (Main Class)
```

---

How to Run

1. Compile the program:

```
javac AirlineReservationSystem.java
```

2. Run the program:

```
java AirlineReservationSystem
```

---

Sample Output

```
=== Airline Reservation System ===
1. View All Available Flights
2. Book a Flight
3. Cancel a Booking
4. View Flight Details by Number
5. Exit
Choose an option:
```

---

OOP Concepts Used

* Encapsulation: Flight details are stored within classes
* Inheritance: DomesticFlight and InternationalFlight extend Flight
* Polymorphism: Method overriding for displaying flight details
* Exception Handling: Handles invalid inputs and booking errors

---

Future Enhancements

* Add database connectivity (MySQL)
* Implement payment system
* Develop GUI using Java Swing or JavaFX
* Add user authentication

---

Author

Rajeshwari P

