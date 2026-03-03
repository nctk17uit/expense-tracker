# Expense Tracker

A simple Flutter application that helps users keep track of personal expenses.  
This project was created as a learning exercise and demonstrates state
management, adaptive UI, charts, and basic form handling in Flutter.

---

##  Features

- Add new expenses with title, amount, date and category.
- Display a running list of expenses.
- Show a summary chart of expenses by day.
- Responsive layout for phones and tablets.
- Persist data locally (using `shared_preferences` or similar – 
  adjust as you extend the app).

---

##  Project Structure

```
lib/
├── main.dart               // app entry point
├── models/
│   └── expense.dart        // Expense data class
└── widgets/
    ├── expenses.dart       // parent widget managing state
    ├── new_expense.dart    // form to input a new expense
    ├── chart/              // chart builder & helpers
    └── expenses_list/      // list & item widgets
```

Other directories correspond to platform-specific boilerplate (`android/`,
`ios/`, `web/`, etc.). Unit/widget tests live in `test/`.

---

##  Getting Started

1. **Clone the repo**

   ```sh
   git clone https://github.com/nctk17uit/expense-tracker.git
   cd expense_tracker
   ```

2. **Install dependencies**

   ```sh
   flutter pub get
   ```

3. **Run the app**

   - Mobile: `flutter run` (attach a device or start an emulator)
   - Web: `flutter run -d chrome`
   - Desktop: `flutter run -d windows` (other platforms also supported)

4. **Run tests**

   ```sh
   flutter test
   ```

---

##  Useful Commands

| Goal                     | Command                     |
|--------------------------|-----------------------------|
| Format code              | `flutter format .`          |
| Analyze for issues       | `flutter analyze`           |
| Build APK                | `flutter build apk`         |
| Clean build artifacts    | `flutter clean`             |

---

##  Contributing

Contributions are welcome!  
Feel free to open issues or submit pull requests to add features such as:

- Persistent storage (SQLite, Hive, etc.)
- Filtering / categorizing expenses
- Export to CSV / PDF
- Authentication and syncing

---

##  License

This project is provided as-is for learning purposes.  
Feel free to adapt or extend it under your own terms.


