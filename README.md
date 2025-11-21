# Text Adventure Game  
By Gabriela Alvarez

## 📖 Overview
This is a simple text-based adventure game where players explore a small world, collect items, and try to escape with treasure. The game is played entirely through typed commands in the console.

The player begins in a forest and can travel to different connected locations, discover items, and use them to win the game.

---

## 🎮 How to Play

### **Available Commands**
- `go <direction>` — Move to another room (north, south, east, west)  
- `get <item>` — Pick up an item you find  
- `use <item>` — Use an item in your inventory  
- `exit` — Quit the game  

Example commands:
go north
get boat
use boat


---

## 🌍 Game Map


 River
   |
Forest --- Cave


- **Forest** — Starting area  
- **River** — Contains a boat  
- **Cave** — Contains gold  

---

## 🎯 Objective / How to Win
You can win in two ways:

### **1. Use the boat at the River**
If you pick up the boat and then `use boat` while at the River, you escape and win the game.

### **2. Collect the gold AND the boat**
If your inventory contains both the gold and the boat, the game automatically declares a win.

---

## 🧩 Features
- Movement between connected rooms  
- Dynamic status display  
- Inventory system  
- Item usage  
- Multiple ways to win  
- Error handling for invalid commands  

---

## ▶️ How to Run the Game

### **Option 1: Run in a terminal**
1. Make sure you have Python installed  
2. Open your terminal  
3. Navigate to the game folder  
4. Run:



python game.py


### **Option 2: Run in an IDE**
You can run the script in programs such as:
- VS Code  
- PyCharm  
- IDLE  

---

## 🛠️ Code Structure



Text-Adventure-Game/
├── game.py
└── README.md


- **game.py** — Main game logic
- **README.md** — Documentation  

---

## ✨ Future Improvements (Optional Ideas)
- Add more rooms  
- Add enemies or traps  
- Add a health system  
- Add puzzles  
- Add a menu or title screen  
- Allow saving/loading the game  

---

## 📬 Author
**Gabriela Alvarez**  
Text Adventure Game Project  
Kansas State University — IS Class 
