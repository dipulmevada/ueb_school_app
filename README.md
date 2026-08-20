# UEB School App (Flutter)

Student–Teacher–Admin portal ka starter Flutter project.

## Features included

**Student Panel**
- Login → Attendance → Results → Timetable → Notices → Leave → Profile

**Teacher Panel**
- Login → Mark Attendance → Students → Notices → Leave Approval

Admin panel abhi placeholder hai (login screen se "Admin coming soon" message aata hai) — isse aage extend kiya ja sakta hai.

## Project structure

```
lib/
 ├── main.dart
 ├── screens/
 │   ├── login_screen.dart
 │   ├── student/
 │   │   ├── student_dashboard.dart
 │   │   ├── attendance_screen.dart
 │   │   ├── results_screen.dart
 │   │   ├── timetable_screen.dart
 │   │   ├── notices_screen.dart
 │   │   ├── leave_screen.dart
 │   │   └── profile_screen.dart
 │   └── teacher/
 │       ├── teacher_dashboard.dart
 │       ├── mark_attendance_screen.dart
 │       ├── students_screen.dart
 │       └── leave_approval_screen.dart
 └── widgets/
     └── role_card.dart   (RoleCard + MenuTile reusable widgets)
```

## How to run

1. [Flutter SDK](https://docs.flutter.dev/get-started/install) install karein (agar pehle se nahi hai).
2. Terminal mein project folder open karein:
   ```
   cd ueb_school_app
   flutter pub get
   flutter run
   ```
3. Emulator/device connected hona chahiye (Android Studio ya VS Code se emulator start kar sakte hain).

## Current state — important

Yeh ek **UI prototype** hai. Saara data (students, attendance, results, notices) abhi **hardcoded/dummy** hai — jahan bhi `// TODO` comment hai, wahan real data ka connection lagana hoga:

- **Authentication**: Login screen mein abhi koi real check nahi hai. Firebase Auth ya apna backend API use karke real login lagayein.
- **Database**: Attendance, results, notices, leave requests ke liye Firebase Firestore, ya apna REST API + backend (Node.js/PHP/Django) use kar sakte hain.
- **Admin panel**: Abhi sirf placeholder hai — teacher/student management, reports jaisa panel aage banaya ja sakta hai.

## Next steps (suggested)

1. Firebase project setup karein (Auth + Firestore) — ya apna backend banayein.
2. Role-based login ko real authentication se connect karein.
3. Attendance marking, results, notices ko database se read/write karayein.
4. Admin panel banayein (teacher/student CRUD, reports).
5. Push notifications add karein (notices ke liye).
