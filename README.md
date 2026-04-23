# DHJMTDY
import tkinter as tk
from tkinter import ttk, messagebox
import random
import string
import json
import os

class PasswordGeneratorApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Random Password Generator")
        self.root.geometry("600x500")
        
        # История паролей
        self.history = []
        self.load_history()
        
        self.setup_ui()
    
    def setup_ui(self):
        # Рамка настроек
        settings_frame = ttk.LabelFrame(self.root, text="Настройки пароля", padding=10)
        settings_frame.pack(fill="x", padx=10, pady=5)
        
        # Ползунок длины
        ttk.Label(settings_frame, text="Длина пароля:").grid(row=0, column=0, sticky="w")
        self.length_var = tk.IntVar(value=12)
        self.length_slider = ttk.Scale(
            settings_frame, from_=4, to=64, orient="horizontal",
            variable=self.length_var, command=self.update_length_label
        )
        self.length_slider.grid(row=0, column=1, sticky="ew", padx=(10, 0))
        self.length_label = ttk.Label(settings_frame, text="12")
        self.length_label.grid(row=0, column=2, padx=(5, 0))
        
        # Чекбоксы символов
        self.use_letters = tk.BooleanVar(value=True)
        self.use_digits = tk.BooleanVar(value=True)
        self.use_special = tk.BooleanVar(value=True)
        
        ttk.Checkbutton(settings_frame, text="Буквы", variable=self.use_letters).grid(row=1, column=0, sticky="w", pady=2)
        ttk.Checkbutton(settings_frame, text="Цифры", variable=self.use_digits).grid(row=2, column=0, sticky="w", pady=2)
        ttk.Checkbutton(settings_frame, text="Спецсимволы", variable=self.use_special).grid(row=3, column=0, sticky="w", pady=2)
        
        # Кнопка генерации
        self.generate_btn = ttk.Button(self.root, text="Сгенерировать пароль", command=self.generate_password)
        self.generate_btn.pack(pady=10)
        
        # Поле вывода пароля
        ttk.Label(self.root, text="Сгенерированный пароль:").pack()
        self.password_var = tk.StringVar()
        password_entry = ttk.Entry(self.root, textvariable=self.password_var, width=50, state="readonly")
        password_entry.pack(pady=5, padx=20, fill="x")
        
        # Таблица истории
        history_frame = ttk.LabelFrame(self.root, text="История паролей", padding=10)
        history_frame.pack(fill="both", expand=True, padx=10, pady=5)
        
        columns = ("ID", "Пароль", "Длина", "Символы")
        self.history_tree = ttk.Treeview(history_frame, columns=columns, show="headings", height=8)
        for col in columns:
            self.history_tree.heading(col, text=col)
            self.history_tree.column(col, width=100)
        self.history_tree.pack(fill="both", expand=True)
        
        # Кнопка очистки истории
        ttk.Button(history_frame, text="Очистить историю", command=self.clear_history).pack(pady=5)
    
    def update_length_label(self, value):
        self.length_label.config(text=str(int(float(value))))
    
    def generate_password(self):
        length = self.length_var.get()
        if length < 4:
            messagebox.showerror("Ошибка", "Минимальная длина пароля — 4 символа")
            return
        if length > 64:
            messagebox.showerror("Ошибка", "Максимальная длина пароля — 64 символа")
            return
        
        chars = ""
        if self.use_letters.get():
            chars += string.ascii_letters
        if self.use_digits.get():
            chars += string.digits
        if self.use_special.get():
            chars += string.punctuation
        
        if not chars:
            messagebox.showerror("Ошибка", "Выберите хотя бы один тип символов")
            return
        
        password = ''.join(random.choice(chars) for _ in range(length))
        self.password_var.set(password)
        
        # Добавляем в историю
        symbols = ""
        if self.use_letters.get(): symbols += "Б"
        if self.use_digits.get(): symbols += "Ц"
        if self.use_special.get(): symbols += "С"
        
        self.history.append({
            "id": len(self.history) + 1,
            "password": password,
            "length": length,
            "symbols": symbols
        })
        self.update_history_table()
        self.save_history()
    
    def update_history_table(self):
        for item in self.history_tree.get_children():
            self.history_tree.delete(item)
        for record in self.history:
            self.history_tree.insert("", "end", values=(
                record["id"], record["password"], record["length"], record["symbols"]
            ))
    
    def save_history(self):
        with open("password_history.json", "w", encoding="utf-8") as f:
            json.dump(self.history, f, indent=2, ensure_ascii=False)
    
    def load_history(self):
        if os.path.exists("password_history.json"):
            with open("password_history.json", "r", encoding="utf-8") as f:
                self.history = json.load(f)
    
    def clear_history(self):
        self.history = []
        self.update_history_table()
        if os.path.exists("password_history.json"):
            os.remove("password_history.json")

if __name__ == "__main__":
    root = tk.Tk()
    app = PasswordGeneratorApp(root)
    root.mainloop()
