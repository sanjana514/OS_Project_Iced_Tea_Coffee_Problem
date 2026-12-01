# ☕ Iced Tea and Coffee Problem

A **multithreaded conversation simulation system** developed using C to demonstrate Operating System concepts such as **Threads, Semaphores, Synchronization, and String Manipulation**.

## 📌 Project Overview

This project simulates a conversation between two people using POSIX threads and semaphores to ensure proper turn-taking without interruptions.

The system automatically detects the phrase `"iced tea"` in messages and replaces it with `"iced coffee"`, maintaining a consistent conversation while tracking the total number of corrections.

## ✨ Key Features

- **Multithreading:** Uses two POSIX threads to simulate two participants.
- **Semaphore Synchronization:** Controls turn-taking between Person 1 and Person 2.
- **Automatic Error Correction:** Detects and replaces `"iced tea"` with `"iced coffee"`.
- **Conversation Logging:** Stores and displays the complete corrected conversation.
- **Error Tracking:** Counts the total occurrences of detected and corrected phrases.
- **Controlled Termination:** Ends the conversation when a participant enters `Bye.`.

## 🛠️ Technologies Used

- **Programming Language:** C
- **Thread Management:** POSIX Threads (Pthreads)
- **Synchronization:** POSIX Semaphores
- **String Manipulation:** C Standard Library (`string.h`)
- **Development Environment:** Linux / Ubuntu

## ⚙️ How It Works

1. Initializes two semaphores to control the speaking turns.
2. Creates two threads representing Person 1 and Person 2.
3. Person 1 starts the conversation.
4. Semaphores ensure that participants speak alternately.
5. The system detects `"iced tea"` and automatically replaces it with `"iced coffee"`.
6. Corrected messages are stored in a conversation log.
7. The program displays the final conversation and total correction count.
8. The conversation terminates when either participant enters `Bye.`.

## 🚀 How to Run

**1. Clone the repository**

```bash
# Clone the repository
git clone https://github.com/sanjana514/OS_Project_Iced_Tea_Coffee_Problem.git
```

**2. Compile the C program**

```bash
gcc main.c -o iced_coffee -pthread
```

**3. Run the program**

```bash
./iced_coffee
```

## 📊 Sample Output

```text
Person 1: Hey. You know I love iced coffee.

Person 2: I also love iced coffee.

Correction detected:
Changing 'iced tea' to 'iced coffee'

Person 2: I always prefer iced coffee in summer.

Corrected Conversation:
Person 1: Hey. You know I love iced coffee.
Person 2: I also love iced coffee.

Total number of 'iced tea' detected and corrected: 3
```

## 📚 Operating System Concepts Demonstrated

- Process and Thread Management
- Multithreading
- Semaphore Operations (`sem_wait`, `sem_post`)
- Thread Synchronization
- Mutual Exclusion
- Inter-thread Communication

## 🎓 Academic Information

- **Course:** Operating System
- **Course Code:** CSE325
- **Institution:** East West University
- **Semester:** Summer 2024
- **Group:** 01

---

*An academic project demonstrating practical applications of multithreading, semaphore-based synchronization, and string manipulation in Operating Systems.*
