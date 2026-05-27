# 🏨 Hotel Reservation System (Java OOP Assessment)

## 📌 Overview

This project is a Java Object-Oriented Programming (OOP) assessment designed to evaluate understanding of core OOP principles through a simplified hotel booking system.

The system allows users to manage hotel rooms, create bookings, and calculate pricing based on room type using polymorphism and abstraction.

---

## 🎯 Learning Objectives

This project assesses the following concepts:

- Classes and Objects
- Encapsulation
- Inheritance
- Abstraction
- Interfaces
- Polymorphism
- Collections (`ArrayList`)
- Exception Handling
- Method Overriding

---

## 🧱 System Features

### 🛏️ Room Management
- Add rooms to the hotel
- Remove rooms by room number
- View all rooms
- View only available rooms

### 📅 Booking System
- Create a booking for a guest
- Assign a room to a booking
- Calculate total booking cost based on room type
- Cancel bookings

### 💰 Pricing Logic
Each room type calculates cost differently:
- Standard Room → base price × nights
- Deluxe Room → base price × nights + fixed surcharge
- Suite Room → base price × nights + premium surcharge

---

## 🧩 Core Components

### 📦 Model Layer
- `Room` (abstract class)
- `StandardRoom`
- `DeluxeRoom`
- `SuiteRoom`

### 🔌 Interface
- `Bookable`

### ⚙️ Service Layer
- `HotelManager`
- `Booking`

### ❗ Exception Handling
- `RoomNotFoundException`

---

# 📁 Project Structure

```text
src
 ├── model
 │     ├── Room.java
 │     ├── StandardRoom.java
 │     ├── DeluxeRoom.java
 │     ├── SuiteRoom.java
 │
 ├── service
 │     ├── HotelManager.java
 │     ├── Booking.java
 │
 ├── interfaces
 │     ├── Bookable.java
 │
 ├── exception
 │     ├── RoomNotFoundException.java
 │
 └── Main.java
```

## 🚀 How to Run the Project

### 1. Compile the project

```bash
javac Main.java
---
```

## ⚠️ Rules & Constraints

- No public fields (use encapsulation)
- Use meaningful variable and method names
- Follow Java naming conventions
- Use inheritance correctly
- Avoid duplicate logic
- Ensure proper exception handling
- Demonstrate polymorphism clearly

---

## 🧠 Key Requirements Checklist

- [ ] Abstract class implemented (`Room`)
- [ ] At least 3 room types created
- [ ] Interface implemented (`Bookable`)
- [ ] ArrayList used for storage
- [ ] Booking system implemented
- [ ] Custom exception used
- [ ] Polymorphism demonstrated
- [ ] Main class demonstrates system flow

---

## 🧑‍🏫 Assessment Focus

This project evaluates:

- Understanding of OOP principles  
- Ability to design class relationships  
- Problem-solving skills  
- Code structure and readability  
- Proper use of Java fundamentals  

---

## 📌 Notes for Students

- Focus on **design first**, then implementation  
- Use inheritance and polymorphism properly  
- Keep code modular and clean  
- Test logic frequently using `Main`
