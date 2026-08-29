# ✈️ Flight Booking System

A backend application for managing flight bookings, passengers, payments, and flight information. This project is developed using **Spring Boot**, **Spring Data JPA**, and **PostgreSQL**.

## 🚀 Features

- Add and manage flights
- Create single or multiple bookings
- Retrieve all bookings
- Retrieve booking by ID
- Find bookings by flight ID
- Find bookings by booking date
- Find bookings by booking status
- Retrieve passengers associated with a booking
- Retrieve payment details of a booking
- Update booking details
- Delete bookings
- Pagination and sorting of bookings
- Exception handling for invalid IDs and unavailable records
- Automatic calculation of payment amount based on passengers and flight price

## 🛠️ Technologies Used

- Java
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- PostgreSQL
- Maven
- Lombok
- REST API
- Postman

## 📁 Project Structure

```text
src/main/java/com/flight
│
├── controller
│   ├── BookingController.java
│   ├── FlightController.java
│   ├── PassengerController.java
│   └── PaymentController.java
│
├── service
│   ├── BookingService.java
│   ├── FlightService.java
│   ├── PassengerService.java
│   └── PaymentService.java
│
├── dao
│   ├── BookingDao.java
│   ├── FlightDao.java
│   ├── PassengerDao.java
│   └── PaymentDao.java
│
├── entity
│   ├── Booking.java
│   ├── Flight.java
│   ├── Passenger.java
│   └── Payment.java
│
├── dto
│   ├── ResponseStructure.java
│   └── PaymentStatus.java
│
└── exception
    ├── GlobalExceptionHandler.java
    ├── IdNotFoundException.java
    └── NoRecordAvailableException.java
