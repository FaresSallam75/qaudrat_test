<div align="center">

<img src="docs/images/logo_1.png" alt="Quadrat logo" width="120" />


# Qudurat · قدرات

**An aptitude test practice app for students, teachers, and admins, built with Flutter and PHP.**
Take timed quizzes, move up level by level, learn from your mistakes, and earn rewards, in Arabic.

![Flutter](https://img.shields.io/badge/Flutter-3.50%2B-02569B?logo=flutter&logoColor=white)
![Backend](https://img.shields.io/badge/backend-PHP%208-777BB4?logo=php&logoColor=white)
![Database](https://img.shields.io/badge/database-MariaDB-003545?logo=mariadb&logoColor=white)
![State](https://img.shields.io/badge/state-BLoC%20%2F%20Cubit-8A2BE2)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.0%2B1-0d2d6b)
![Status](https://img.shields.io/badge/status-in%20development-orange)

[العربية](#نبذة-بالعربية) · [Features](#features) · [Architecture](#architecture) · [Privacy Policy](https://faressallam75.github.io/qudurat/privacy/)

</div>

---

## Table of Contents

1. [Overview](#overview)
2. [Screenshots](#screenshots)
3. [Features](#features)
4. [How Levels Work](#how-levels-work)
5. [Points and Rewards](#points-and-rewards)
6. [Tech Stack](#tech-stack)
7. [Architecture](#architecture)
8. [About This Repository](#about-this-repository)
9. [Privacy & Security](#privacy--security)
10. [Roadmap](#roadmap)
11. [Contact](#contact)
12. [License](#license)
13. [نبذة بالعربية](#نبذة-بالعربية)

---

## Overview

**Qudurat** (Arabic: *قدرات*, "aptitudes") helps students prepare for the Saudi General Aptitude Test (القدرات العامة) and for school subjects. One app serves three roles:

- **Student:** takes short timed quizzes, unlocks levels, reviews explained answers, practices past mistakes, and collects points toward rewards.
- **Teacher:** creates sections, writes questions or imports them from Excel, and adds topic summaries with lesson videos.
- **Admin:** approves accounts, follows results and registrations, and hands out rewards.

Quizzes are **graded on the server**. The app receives the correct answer to a question only after the student's answer has been recorded.

**Release status:** version **1.0.0+1**, in development. The app runs against a local server and is not published yet.

---

## Screenshots

| Student home | Section levels | Student results |
|:---:|:---:|:---:|
| <img src="docs/screenshots/student_home.png" alt="Student home" width="200"/> | <img src="docs/screenshots/levels.png" alt="Section levels" width="200"/> | <img src="docs/screenshots/student_result.png" alt="Student results" width="200"/> |

| Teacher home | Question management |
|:---:|:---:|
| <img src="docs/screenshots/teacher_home.png" alt="Teacher home" width="200"/> | <img src="docs/screenshots/teacher_questions.png" alt="Question management" width="200"/> |

---

## Features

### 🎓 Student
- **Timed quizzes:** up to 10 random questions, 30 seconds each, with shuffled options.
- **Three levels per section:** beginner, intermediate, and advanced. Each one opens after the level before it is passed.
- **Answer review** with an explanation for each question that has one.
- **Practice your mistakes:** a quiz built from the questions the student last got wrong. A correct answer removes the question from the list.
- **Topic summaries:** the rule, a solved example, the common mistake, and an optional YouTube lesson. A wrong answer links straight to the summary of its topic.
- **Practice by topic**, using only the levels the student has opened.
- **AI assistant** powered by Google Gemini, with a daily limit of 30 messages.
- Results history, top scores, and rewards.

### 👩‍🏫 Teacher
- Registers with a specialty, then waits for admin approval.
- Creates and manages sections.
- Adds questions with text, an image, or both, and sets the level, topic, and explanation.
- **Imports questions from Excel**, up to 5,000 rows per file. The file is checked before anything is saved, rejected rows are listed with the reason (the first 100), and duplicates are skipped.
- **Fast question list:** pages load while scrolling, and search and level filters run on the server.
- Writes topic summaries and previews the lesson video before saving.

### 🛠️ Admin
- **No self-registration:** admin accounts cannot be created from the app.
- Approves or rejects students and teachers, and can delete accounts.
- A dashboard with charts: accounts by status, and new registrations over the last 7 days.
- Follows student results and confirms reward payouts.

### ⚙️ App
- Arabic interface that keeps math and code readable inside right-to-left text.
- Password reset with a code sent by email.
- An offline screen when the connection drops.
- **In-app account deletion** and an in-app privacy policy.

---

## How Levels Work

```mermaid
stateDiagram-v2
    [*] --> Beginner
    Beginner --> Beginner: Below 70%, try again
    Beginner --> Intermediate: 70% or more
    Intermediate --> Intermediate: Below 70%, try again
    Intermediate --> Advanced: 70% or more
    Advanced --> Advanced: Keep practicing
```

The server decides which levels are open, so a locked level cannot be started by changing the app. Practice quizzes do not affect levels or points.

---

## Points and Rewards

- Points come from **perfect scores (10 out of 10)** at the student's current level.
- One perfect score counts per section per day, so repeating a quiz on the same day adds nothing.
- Each section gives up to **60 points**, based on the number of days with a perfect score:

| Perfect days | 1 | 2 | 3 | 5 | 7 | 10 | 15 | 20 |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Section points** | 10 | 15 | 20 | 25 | 30 | 40 | 50 | 60 |

- Every **50 points** create one reward. The admin confirms the payout, and any extra points stay with the student.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Flutter 3.50+ · Dart 3.12+ |
| State management | BLoC / Cubit · Equatable · `ValueNotifier` for local UI state |
| Dependency injection | get_it |
| Networking | Dio · dartz (`Either` for errors) |
| Backend | PHP 8 (PDO) REST API · MariaDB · PHPMailer |
| AI assistant | Google Gemini API, called from the server |
| Local storage | flutter_secure_storage · Hive |
| Charts | fl_chart |
| Media and files | youtube_player · image_picker · file_picker · cached_network_image |
| Monitoring | Sentry |

---

## Architecture

```text
lib/
├── business_logic/   # Cubits + states (auth, student, teacher, admin, questions, import, summaries)
├── core/             # Theme, routes, Dio client, endpoints, services, helpers
├── data/
│   ├── model/        # User, section, question, quiz, summary, score models
│   └── repository/   # One repository per feature
├── presentation/
│   ├── screens/      # auth · student · teacher · admin
│   └── widgets/
├── chat_bot.dart     # AI assistant
└── main.dart
```

```mermaid
flowchart LR
    UI[Screens and Widgets] -->|calls| C[Cubits]
    C -->|emits states| UI
    C --> R[Repositories]
    R --> D[Dio client]
    D -->|HTTP and session token| API[PHP API]
    API --> DB[(MariaDB)]
    UI -->|assistant messages| API
    API --> G[Google Gemini]
```

**Principles**

- **The server decides.** Grading, level locks, points, rewards, and daily limits are all enforced in the API.
- **Access by role.** Protected endpoints check the session token and the account's role, and teachers can manage only their own sections.
- **Steady paging.** The question list continues from the last loaded question instead of an offset, so adding or deleting a question never repeats or skips another.

---

## About This Repository

This repository presents the project: its features, architecture, screenshots, and privacy policy. **The source code is not included.** For questions about the code or a demo, [contact me](#contact).

---

## Privacy & Security

- Passwords and session tokens are stored on the server only as hashes. Sessions expire after 30 days.
- Five wrong passwords lock sign-in for that account for 15 minutes.
- Password reset codes expire after 10 minutes.
- The Gemini API key stays on the server and is never shipped in the app.
- Assistant messages are sent to Google Gemini to get a reply and are not stored in the app's database.
- Lists shown to students and teachers never include identity numbers, phone numbers, or emails.
- Students and teachers can delete their account and its data from the app.

📄 **Privacy policy (Arabic and English):** https://faressallam75.github.io/qudurat/privacy/

---

## Roadmap

- [ ] Host the API over HTTPS
- [ ] Test lesson videos and Excel import on physical phones
- [ ] Expand the question bank and complete teacher review
- [ ] Google Play release
- [ ] Voice and video calls between students and teachers (built with ZEGOCLOUD, currently turned off)

---

## Contact

📧 **faressallam75@gmail.com**

---

## License

© 2026 Fares Sallam. All rights reserved.
The screenshots and descriptions in this repository may not be reused without permission.

---

## نبذة بالعربية

<div dir="rtl">

**قدرات** تطبيق للتدريب على اختبار القدرات العامة والمواد الدراسية، مبني بـ Flutter و PHP، وفيه ٣ أدوار:

- **الطالب:** يحل اختبارات قصيرة بوقت محدد، ويفتح المستويات واحدًا بعد الآخر، ويراجع إجاباته مع الشرح، ويتدرب على أخطائه، ويقرأ ملخصات المواضيع، ويسأل المساعد الذكي، ويجمع نقاطًا للمكافآت.
- **المعلم:** ينشئ الأقسام، ويضيف الأسئلة يدويًا أو يرفعها من ملف Excel، ويكتب الملخصات ومعها فيديو الدرس.
- **الأدمن:** يوافق على الحسابات أو يرفضها، ويتابع النتائج والتسجيلات من لوحة الإحصائيات، ويؤكد تسليم المكافآت.

في كل قسم ٣ مستويات: مبتدئ، ومتوسط، ومتقدم، والنجاح من ٧٠٪. التصحيح والنقاط وفتح المستويات كلها على الخادم.

الإصدار الحالي **1.0.0+1** قيد التطوير، ولم يُنشر التطبيق بعد.

</div>

[سياسة الخصوصية](https://faressallam75.github.io/qudurat/privacy/) · 📧 faressallam75@gmail.com

<div align="center">

Made with ❤️ by **Fares Sallam**

</div>
