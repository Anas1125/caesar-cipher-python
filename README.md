# Caesar Cipher (Python)

A clean and reusable Python implementation of the **Caesar Cipher** that supports
both **encryption and decryption**, with proper input validation and
uppercase/lowercase handling.

This project demonstrates core Python concepts such as:
- Functions
- String manipulation
- Input validation
- Control flow
- Reusable code design

---

## 🔐 Features

- Encrypt text using a Caesar shift
- Decrypt encrypted messages
- Supports both lowercase and uppercase letters
- Input validation for shift values
- Simple and readable implementation

---

## 🛠️ Technologies Used

- Python 3

---

## 📦 How It Works

The Caesar Cipher shifts each letter in the text by a fixed number of positions
in the alphabet.

Example with shift = 3:

A → D
B → E
C → FThe same logic is reversed for decryption.

---

## ▶️ Usage

### Encrypt text
```python
encrypt("Hello World", 3)
Output:

nginx
Copy code
Khoor Zruog
Decrypt text
python
Copy code
decrypt("Khoor Zruog", 3)
Output:

nginx
Copy code
Hello World
🧪 Example
python
Copy code
encrypted = encrypt("freeCodeCamp", 3)
print(encrypted)

decrypted = decrypt(encrypted, 3)
print(decrypted)
⚠️ Input Validation
shift must be an integer

shift must be between 1 and 25

Invalid inputs return descriptive error messages.

📁 Project Structure
Copy code
caesar-cipher-python/
│
├── caesar_cipher.py
└── README.md
🚀 Future Improvements
Command-line interface (CLI)

User input support

File encryption

Unit tests

👤 Author
Anas Mohamed Sali
B.Tech Information Technology
GitHub: https://github.com/Anas1125

📜 License
This project is open-source and available for learning and educational purposes.

yaml
Copy code

---

## 🚀 How to add it to GitHub

### 1️⃣ Create the file
In your project folder:
```bash
notepad README.md
Paste the content → Save

2️⃣ Commit & push
bash
Copy code
git add README.md
git commit -m "Add professional README"
git push
