# 🍅 Pomodoro Timer (Python + Tkinter)

A clean and minimal **Pomodoro Timer application** built using **Python and Tkinter**.  
This project follows the classic Pomodoro Technique to improve focus, productivity, and time management.

---

## 🖼️ Screenshot

> Below is a preview of the Pomodoro Timer UI.

![Pomodoro Timer Screenshot](./screenshot.png)

📌 **Note:**  
After running the app, take a screenshot and save it as **`screenshot.png`** in the project root folder (same level as `main.py`).  
GitHub will automatically render it here.

---

## ✨ Features

- ⏱️ **25-minute work sessions**
- ☕ **5-minute short breaks**
- 💤 **20-minute long break after 4 work sessions**
- 🔁 Automatic switching between work & break cycles
- ✅ Visual progress tracker using check marks
- 🎨 Simple, aesthetic Tkinter UI with a tomato theme
- ♻️ Reset timer anytime

---

## 🛠️ Tech Stack

- **Python 3**
- **Tkinter** (GUI)
- **Math module** (time calculations)

---

## 📂 Project Structure

```
pomodoro-timer/
│
├── main.py          # Main application logic
├── tomato.png       # UI image asset
├── screenshot.png   # App screenshot (add manually)
├── README.md        # Project documentation
├── .gitignore       # Git ignore rules
```

---

## ▶️ How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/pomodoro-timer.git
   ```

2. **Navigate to the project folder**
   ```bash
   cd pomodoro-timer
   ```

3. **Run the app**
   ```bash
   python main.py
   ```

> Make sure `tomato.png` is present in the same directory as `main.py`.

---

## ⚙️ Customization

You can easily tweak the timer durations inside `main.py`:

```python
WORK_MIN = 25
SHORT_BREAK_MIN = 5
LONG_BREAK_MIN = 20
```

Change these values to match your workflow.

---

## 📚 Pomodoro Technique (Quick Explanation)

- Work for **25 minutes**
- Take a **5-minute break**
- After **4 sessions**, take a **long 20-minute break**
- Repeat 🔁

This technique helps maintain deep focus while preventing burnout.

---

## 🤝 Contributing

Pull requests are welcome!  
Feel free to fork this project and add features like:
- Sound notifications 🔔
- Dark mode 🌙
- Custom session lengths ⚡

---

## 📄 License

This project is open-source and free to use for learning and personal productivity.

---

### Made with focus & consistency 💪
