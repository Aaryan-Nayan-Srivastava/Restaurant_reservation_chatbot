## 🍽️ Dining Reservation Chatbot (Rule-Based Demo)

A rule-based dining reservation chatbot built with Streamlit.
This application guides users step-by-step through viewing the menu, booking a table, providing a phone number for SMS confirmation (mocked), and managing post-booking actions such as cancellations or additional reservations.

This project intentionally avoids paid AI APIs and focuses on clear system design, predictable logic, and structured state-driven conversation flow.

## 🚀 Features

Guided conversational booking flow

Optional menu display with ScaleDown text compression

Table availability validation and optimization

Automatic waitlist handling when tables are unavailable

Phone number collection with SMS notification (mocked)

Reservation cancellation support

Booking metrics dashboard

Clean, light-themed Streamlit UI

## 🛠️ Tech Stack

Python

Streamlit

ScaleDown API (for menu text compression)

JSON-based storage

## ⚙️ How It Works

Greet the user

Ask whether they want to view the menu

Collect booking details step-by-step

Validate table availability

Confirm reservation

Request phone number

Send SMS confirmation (mocked)

Offer post-booking options:

Book another table

Cancel reservation

Exit

The chatbot uses a state-driven conversation model to ensure reliable and predictable interactions.

## 📌 Notes

No paid AI services are used

No external database integration

SMS delivery is mocked

Designed as a functional prototype (not production-ready)

dining-reservation-bot/
│
├── app.py                         # Main Streamlit application
│
├── data/
│   ├── menu_scaledown.json        # Restaurant menu
│   ├── policies_scaledown.json    # Opening hours and rules
│   ├── tables.json                # Table size inventory
│   ├── availability.json          # Date-wise time slot availability
│   ├── reservations.json          # Stored reservations
│   └── waitlist.json              # Waitlisted requests
│
├── services/
│   ├── chatbot.py                 # Rule-based logic + ScaleDown compression
│   ├── table_optimizer.py         # Table selection logic
│   ├── waitlist_manager.py        # Waitlist handling
│   ├── sms_mock.py                # SMS notification mock
│   └── metrics.py                 # Booking statistics
