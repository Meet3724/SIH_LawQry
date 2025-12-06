# ⚖️ LawQry – Gamified Constitutional Learning App

**LawQry** is an interactive and gamified desktop application designed to simplify Constitutional learning for Indian citizens.  
Built with **Python (Tkinter)**, it offers **MCQ quizzes, case-study based scenarios** and a **heart/lives system** that enhances learning engagement.

---

## 🎯 Objective
LawQry aims to make learning about Indian law easier and more enjoyable by presenting real-life situations and interactive quizzes, rather than textbook-style content.

---

## 🧠 Key Features

- 📝 **MCQ-based quiz mode**
- 📚 **Case-study scenario mode** with typewriter animation
- ❤️ **3-life heart system** - wrong answers reduce lives
- 🎮 **Keyboard shortcuts** (1–4 to select, `N` for Next)
- 🖥 **Modern GUI** built in Tkinter Canvas
- 📦 **Offline access**, no internet required
- 📊 **Score summary on completion**

---

## 📂 Project Structure
```
📦 LawQry
├── CaseStudy.py # Case-study typewriter story + questions
├── LawQry.py # Main MCQ quiz interface 
├── newlogo.png # App logo
├── pngwing.com1.png # Heart/life icon
├── questions.json # Question bank (MCQ database)
└── README.md
```

---

## 💻 Tech Stack
- **Python 3**
- **Tkinter**
- **JSON (for question storage)**

---

## 🚀 How to Run the Application
```
python LawQry.py 
```
*Ensure questions.json and image files are in the same directory.*

---

## 🚧 Future Enhancements

- Multiple difficulty levels
- Leaderboard & progress tracking
- Multi-language support (Marathi, Hindi, English)
- Sound effects & animations
- Convert to Web/Android app 
- Add API-based leaderboard & database storage
