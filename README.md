# 🚗 Car Rental System

A simple console-based Car Rental System built in Java using Object-Oriented Programming (OOP) concepts. Users can rent and return cars, check car availability, and calculate rental prices.

## 📌 Features

- View available cars
- Rent a car
- Return a rented car
- Calculate rental price based on the number of days
- Store customer information
- Track car availability
- Menu-driven console interface

## 🛠️ Technologies Used

- Java
- Object-Oriented Programming (OOP)
- ArrayList
- Scanner
- Git
- GitHub

## 🧠 OOP Concepts Used

The project uses different classes to organize the system:

### Car Class

Stores information about each car, including:

- Car ID
- Brand
- Model
- Price per day
- Availability status

It also handles renting, returning, and rental price calculation.

### Customer Class

Stores customer details such as:

- Customer ID
- Customer name

### Rental Class

Connects a customer with a rented car and stores:

- Car information
- Customer information
- Number of rental days

### CarRentalSystem Class

Handles the main operations of the application:

- Adding cars
- Adding customers
- Renting cars
- Returning cars
- Tracking active rentals
- Displaying the menu

## ▶️ How to Run

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Open the project folder:

```bash
cd Car_Rental_System
```

3. Compile the Java program:

```bash
javac Main.java
```

4. Run the program:

```bash
java Main
```

## 💻 Example Menu

```text
===== Car Rental System =====
1. Rent a Car
2. Return a Car
3. Exit
Enter your choice:
```

## 🚘 Available Cars

The program currently includes the following cars:

| Car ID | Brand | Model | Price Per Day |
|--------|-------|-------|---------------|
| C001 | Toyota | Camry | $60 |
| C002 | Honda | Accord | $70 |
| C003 | Mahindra | Thar | $150 |

## 📂 Project Structure

```text
Car_Rental_System/
│
├── Main.java
├── README.md
└── .gitignore
```

## 🔮 Future Improvements

- Add a graphical user interface (GUI)
- Store data in a database
- Add user login and registration
- Add more car categories
- Add search and filtering options
- Add payment functionality
- Improve input validation and error handling

## 📖 What I Learned

Through this project, I practiced:

- Creating and using classes and objects
- Encapsulation using private fields and public methods
- Working with constructors and methods
- Managing objects using ArrayList
- Building a menu-driven Java application
- Organizing code using OOP principles

## 👤 Author

Developed as a Java OOP project for learning and practicing Object-Oriented Programming concepts.

---

⭐ If you found this project useful, feel free to star the repository!
