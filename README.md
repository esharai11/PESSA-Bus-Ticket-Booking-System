# 🚌 PESSA Bus Ticket Booking System

A full-featured **Bus Ticket Booking Desktop Application** built using **Python (Tkinter GUI)** as part of the **CodeAlpha Internship**.

---

## 🚀 Features

- 🔐 User Registration & Login System  
- 🚌 View Available Buses & Routes  
- 🎟 Book Bus Tickets with Seat Selection  
- 💺 Automatic Seat Allocation  
- 💰 UPI Payment Integration (QR Code)  
- 📧 Email Receipt System  
- ❌ Ticket Cancellation Feature  
- ⚙ Admin Panel to View Bookings  
- 🔄 Automatic Seat Reset after 24 hours  

---

## 🛠 Technologies Used

- 🐍 Python  
- 🖼 Tkinter (GUI)  
- 🗄 SQLite Database  
- 📧 SMTP (Email Sending)  
- 📷 QR Code Generator (qrcode library)  
- 🧾 PIL (Image Processing)  

---

## 📂 Project Structure
PESSA-Bus-Booking/
│
├── main.py # Main application file
├── pessa_bus.db # SQLite Database
├── README.md # Project Documentation
---

## ▶️ How to Run the Project

### 1️⃣ Clone Repository
git clone https://github.com/esharai11/pessa-bus-booking.git
### 2️⃣ Open Folder
cd pessa-bus-booking
### 3️⃣ Install Required Libraries
pip install pillow qrcode
### 4️⃣ Run the Application
python main.py
---

## 💳 Payment System

- Uses **UPI QR Code**
- User enters UPI ID  
- QR Code generated for payment  
- Booking confirmed after payment  

---

## 📧 Email Feature

- Sends **E-Ticket Receipt** to user email  
- Uses Gmail SMTP  

⚠️ Note:  
Before running, update your email credentials:
EMAIL_ADDRESS = "your-email@gmail.com"
EMAIL_PASSWORD = "your-app-password"
---

## 🗄 Database Tables

### Users
- Username
- Password
- Email  

### Buses
- Bus Name  
- Route  
- Type  
- Price  
- Time  
- Seats  

### Bookings
- Passenger Details  
- Bus Info  
- Seat Numbers  
- Total Price  

---

## ⚙ Admin Panel

- View all bookings  
- Monitor passengers  
- Check revenue  

---

## 🔮 Future Improvements

- 🌐 Convert to Web Application  
- 💳 Real Payment Gateway Integration  
- 📱 Mobile App Version  
- 🔐 Secure Authentication (Hashing Passwords)  

---

## 🤝 Internship

This project is developed for:

🎯 **CodeAlpha Internship - Task 1 (Bus Booking System)**

---

## 👨‍💻 Author

**Team PESSA**

---

⭐ If you like this project, give it a star!
