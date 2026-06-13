# Graph-Greener
🌱 A Python script to fill your GitHub contribution graph with backdated commits — for learning how Git dates and contributions work.
# 🌱 Graph-Greener

> Fill your GitHub contribution graph with green squares using backdated commits — for learning and personal use.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![GitHub](https://img.shields.io/badge/GitHub-Contributions-green?logo=github)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 What is Graph-Greener?

**Graph-Greener** is a simple Python script that generates backdated Git commits to fill your GitHub contribution graph with green squares.

This project was created for **learning purposes** — to understand how Git commits, dates, and GitHub's contribution graph work together.

---

## ✨ Features

- ✅ Generate any number of backdated commits
- ✅ Target a specific year (e.g. 2026 only)
- ✅ Random commit dates for a natural look
- ✅ Works with any local Git repository
- ✅ Auto pushes to your GitHub remote repo
- ✅ Simple and beginner friendly

---

## 🛠️ Requirements

Make sure you have these installed before running:

- [Python 3.x](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads/)
- A GitHub account with a configured local Git identity

---

## ⚙️ Setup & Usage

### Step 1 — Create a Private Repository on GitHub

- Go to [github.com](https://github.com) → Click **"+"** → **New repository**
- Name it: `priv`
- Set visibility to: **Private** 🔒
- Click **Create repository**

---

### Step 2 — Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/priv.git
cd priv
```

---

### Step 3 — Create the `data.txt` File

```bash
# Windows
echo. > data.txt

# Mac / Linux
touch data.txt
```

---

### Step 4 — Copy `main.py` into the `priv` Folder

Your folder should look like this:

```
priv/
├── data.txt
└── main.py
```

---

### Step 5 — Run the Script

```bash
python main.py
```

---

### Step 6 — Follow the On-Screen Prompts

```
How many commits do you want to make (default 20): 100
Enter the path to your local git repository (default current directory): [Press Enter]
Enter the filename to modify for commits (default data.txt): [Press Enter]
```

> 💡 **Tip:** Just press **Enter** for the path and filename — it will use the current folder and `data.txt` by default!

---

### Step 7 — Check Your GitHub Profile 🟩

- Wait **5–10 minutes**
- Go to `https://github.com/YOUR_USERNAME`
- Scroll down to see your contribution graph filled with green squares!

---

## 🗓️ Want Only 2026 Green Squares?

By default the script targets the last 365 days. To target **only 2026**, replace the `random_date_in_last_year()` function with:

```python
def random_date_in_2026():
    start_date = datetime(2026, 1, 1)
    today = datetime.now()
    total_days = (today - start_date).days
    random_days = random.randint(0, total_days)
    random_seconds = random.randint(0, 23*3600 + 3599)
    commit_date = start_date + timedelta(days=random_days, seconds=random_seconds)
    return commit_date
```

And update the call inside `main()`:
```python
commit_date = random_date_in_2026()
```

---

## 🔒 Privacy Tip

Keep your `priv` repository **Private** on GitHub so:
- ✅ Green squares show on your profile
- ✅ Nobody can see the commit messages inside

---

## ⚠️ Disclaimer

This tool is for **educational and personal use only.**
It is meant to help you:
- Understand how Git commit dates work
- Learn about GitHub's contribution system
- Experiment with Git in a safe environment

> **Do not misrepresent your contributions in professional settings. Real projects and genuine commits always matter more than green squares!**

---

## 📁 Project Structure

```
Graph-Greener/
├── main.py        # Main script to generate commits
├── data.txt       # File modified by each commit
└── README.md      # You are here!
```

---

## 🤝 Contributing

Pull requests are welcome! If you have ideas to improve this tool:

1. Fork the repository
2. Create a new branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and share!

---

## 🙌 Author

Made with ❤️ for learning and fun!

If this helped you, give it a ⭐ on GitHub!
