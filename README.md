import tkinter as tk
from tkinter import filedialog, messagebox
from PIL import Image, ImageTk
import base64, io, os

# ========== MÀU & FONT ==========
COLOR_BG = "#1A1B26"
COLOR_BTN = "#7AA2F7"
COLOR_TEXT = "#C0CAF5"
COLOR_ENTRY = "#24283B"

# ========== CÁC HÀM MÃ HÓA CƠ BẢN ==========
def b64_encode_bytes(data: bytes) -> str:
    return base64.b64encode(data).decode("utf-8")

def b64_decode_to_bytes(data: str) -> bytes:
    return base64.b64decode(data.encode("utf-8"))

# ========== UNICODE SHIFT CIPHER ==========
def encrypt_unicode(text, key):
    result = []
    key_len = len(key)
    for i, char in enumerate(text):
        if char == '\n':
            result.append(char)
            continue
        shift = ord(key[i % key_len])
        result.append(chr((ord(char) + shift) % 1114112))
    return ''.join(result)

def decrypt_unicode(text, key):
    result = []
    key_len = len(key)
    for i, char in enumerate(text):
        if char == '\n':
            result.append(char)
            continue
        shift = ord(key[i % key_len])
        result.append(chr((ord(char) - shift) % 1114112))
    return ''.join(result)

# ========== CLASS BASE ==========
class BaseScreen(tk.Frame):
    def __init__(self, parent, app):
        super().__init__(parent, bg=COLOR_BG)
        self.app = app

    def styled_button(self, parent, text, cmd, width=15):
        return tk.Button(parent, text=text, command=cmd, bg=COLOR_BTN, fg="white",
                         font=(self.app.ui_font_family, 12, "bold"),
                         relief="flat", width=width, height=1,
                         activebackground="#5D8BF4", cursor="hand2")

# ========== APP CHÍNH ==========
class App(tk.Tk):
    def __init__(self):
        super().__init__()
        self.title("Super Encryptor 🔐")
        self.geometry("900x600")
        self.configure(bg=COLOR_BG)
        self.resizable(False, False)
        self.ui_font_family = "Segoe UI"

        # ⚙️ Fix lỗi current_frame
        self.current_frame = None

        self.show_screen("menu")

    def show_screen(self, name):
        if self.current_frame:
            self.current_frame.destroy()

        if name == "menu":
            self.current_frame = MenuScreen(self, self)
        elif name == "text":
            self.current_frame = TextScreen(self, self)
        elif name == "file":
            self.current_frame = FileScreen(self, self)
        elif name == "image":
            self.current_frame = ImageScreen(self, self)

        self.current_frame.pack(fill="both", expand=True)

# ========== MÀN HÌNH MENU ==========
class MenuScreen(BaseScreen):
    def __init__(self, parent, app):
        super().__init__(parent, app)
        self.columnconfigure(0, weight=1)
        self.rowconfigure([0,1,2,3,4,5], weight=1)

        title = tk.Label(self, text="🔐 SUPER ENCRYPTOR 🔓", 
                         font=(self.app.ui_font_family, 36, "bold"),
                         bg=COLOR_BG, fg="#F5F3FF")
        title.grid(row=0, column=0, pady=(40,10))

        subtitle = tk.Label(self, text="Chọn chế độ bạn muốn sử dụng", 
                            font=(self.app.ui_font_family, 16),
                            bg=COLOR_BG, fg=COLOR_TEXT)
        subtitle.grid(row=1, column=0, pady=(0,20))

        btn_text = self.styled_button(self, "✉️  Mã hóa Văn bản", lambda: app.show_screen("text"), width=20)
        btn_file = self.styled_button(self, "📂  Mã hóa File", lambda: app.show_screen("file"), width=20)
        btn_img = self.styled_button(self, "🖼️  Mã hóa Hình ảnh", lambda: app.show_screen("image"), width=20)

        btn_text.grid(row=2, column=0, pady=10)
        btn_file.grid(row=3, column=0, pady=10)
        btn_img.grid(row=4, column=0, pady=10)

        foot = tk.Label(self, text="© 2025 | Developed by penguin & barone", 
                        font=(self.app.ui_font_family, 10),
                        bg=COLOR_BG, fg="#D3C8FF")
        foot.grid(row=5, column=0, pady=(20,10))

# ========== MÃ HÓA VĂN BẢN ==========
class TextScreen(BaseScreen):
    def __init__(self, parent, app):
        super().__init__(parent, app)
        tk.Label(self, text="Mã hóa / Giải mã Văn bản", 
                 bg=COLOR_BG, fg=COLOR_TEXT, 
                 font=(self.app.ui_font_family, 20, "bold")).pack(pady=15)

        self.text_input = tk.Text(self, width=80, height=10, bg=COLOR_ENTRY, fg="white")
        self.text_input.pack(pady=8)

        tk.Label(self, text="Nhập khóa (≥8 ký tự và có '@'):", 
                 bg=COLOR_BG, fg=COLOR_TEXT).pack()
        self.key_entry = tk.Entry(self, width=30, show="*")
        self.key_entry.pack(pady=4)

        btns = tk.Frame(self, bg=COLOR_BG)
        btns.pack(pady=8)
        self.styled_button(btns, "Mã hóa", self.encrypt_text).grid(row=0, column=0, padx=8)
        self.styled_button(btns, "Giải mã", self.decrypt_text).grid(row=0, column=1, padx=8)

        self.result_text = tk.Text(self, width=80, height=10, bg=COLOR_ENTRY, fg="white")
        self.result_text.pack(pady=8)

        tk.Button(self, text="← Quay lại", command=lambda: app.show_screen("menu")).pack(pady=6)

    def encrypt_text(self):
        data = self.text_input.get("1.0", "end").rstrip("\n")
        key = self.key_entry.get()
        if not data:
            messagebox.showwarning("Thiếu dữ liệu", "Vui lòng nhập văn bản để mã hóa.")
            return
        if len(key) < 8 or '@' not in key:
            messagebox.showwarning("Khóa không hợp lệ", "Khóa phải có ít nhất 8 ký tự và chứa '@'.")
            return
        try:
            enc = encrypt_unicode(data, key)
            self.result_text.delete("1.0", "end")
            self.result_text.insert("1.0", enc)
        except Exception as e:
            messagebox.showerror("Lỗi", f"Mã hóa thất bại: {e}")

    def decrypt_text(self):
        data = self.text_input.get("1.0", "end").strip()
        key = self.key_entry.get()
        if not data:
            messagebox.showwarning("Thiếu dữ liệu", "Vui lòng nhập văn bản để giải mã.")
            return
        if len(key) < 8 or '@' not in key:
            messagebox.showwarning("Khóa không hợp lệ", "Khóa phải có ít nhất 8 ký tự và chứa '@'.")
            return
        try:
            dec = decrypt_unicode(data, key)
            self.result_text.delete("1.0", "end")
            self.result_text.insert("1.0", dec)
        except Exception as e:
            messagebox.showerror("Lỗi", f"Giải mã thất bại: {e}")

# ========== MÃ HÓA FILE ==========
class FileScreen(BaseScreen):
    def __init__(self, parent, app):
        super().__init__(parent, app)
        tk.Label(self, text="Mã hóa / Giải mã File", 
                 bg=COLOR_BG, fg=COLOR_TEXT, 
                 font=(self.app.ui_font_family, 20, "bold")).pack(pady=15)

        btns = tk.Frame(self, bg=COLOR_BG)
        btns.pack(pady=8)
        self.styled_button(btns, "Chọn file", self.load_file).grid(row=0, column=0, padx=8)
        self.styled_button(btns, "Lưu file", self.save_file).grid(row=0, column=1, padx=8)

        tk.Label(self, text="Nhập khóa (≥8 ký tự và có '@'):", 
                 bg=COLOR_BG, fg=COLOR_TEXT).pack()
        self.key_entry = tk.Entry(self, width=30, show="*")
        self.key_entry.pack(pady=4)

        btns2 = tk.Frame(self, bg=COLOR_BG)
        btns2.pack(pady=8)
        self.styled_button(btns2, "Mã hóa", self.encrypt_file).grid(row=0, column=0, padx=8)
        self.styled_button(btns2, "Giải mã", self.decrypt_file).grid(row=0, column=1, padx=8)

        tk.Button(self, text="← Quay lại", command=lambda: app.show_screen("menu")).pack(pady=6)
        self._file_bytes = None
        self._path = None

    def load_file(self):
        path = filedialog.askopenfilename()
        if not path: return
        with open(path, "rb") as f:
            self._file_bytes = f.read()
        self._path = path
        messagebox.showinfo("Đã tải", f"Tải file thành công: {os.path.basename(path)}")

    def save_file(self):
        if self._file_bytes is None:
            messagebox.showwarning("Không có dữ liệu", "Chưa có file để lưu.")
            return
        path = filedialog.asksaveasfilename()
        if not path: return
        with open(path, "wb") as f:
            f.write(self._file_bytes)
        messagebox.showinfo("Đã lưu", f"Lưu file tại: {path}")

    def encrypt_file(self):
        if self._file_bytes is None:
            messagebox.showwarning("Thiếu dữ liệu", "Chưa chọn file để mã hóa.")
            return
        key = self.key_entry.get()
        if len(key) < 8 or '@' not in key:
            messagebox.showwarning("Khóa không hợp lệ", "Khóa phải ≥8 ký tự và có '@'.")
            return
        try:
            enc = encrypt_unicode(b64_encode_bytes(self._file_bytes), key)
            self._file_bytes = enc.encode("utf-8")
            messagebox.showinfo("Xong", "File đã được mã hóa!")
        except Exception as e:
            messagebox.showerror("Lỗi", f"Mã hóa thất bại: {e}")

    def decrypt_file(self):
        if self._file_bytes is None:
            messagebox.showwarning("Thiếu dữ liệu", "Chưa chọn file để giải mã.")
            return
        key = self.key_entry.get()
        if len(key) < 8 or '@' not in key:
            messagebox.showwarning("Khóa không hợp lệ", "Khóa phải ≥8 ký tự và có '@'.")
            return
        try:
            txt = self._file_bytes.decode("utf-8")
            dec = decrypt_unicode(txt, key)
            self._file_bytes = b64_decode_to_bytes(dec)
            messagebox.showinfo("Xong", "Giải mã file thành công!")
        except Exception as e:
            messagebox.showerror("Lỗi", f"Giải mã thất bại: {e}")

# ========== MÃ HÓA ẢNH ==========
class ImageScreen(BaseScreen):
    def __init__(self, parent, app):
        super().__init__(parent, app)
        tk.Label(self, text="Mã hóa / Giải mã Hình ảnh", 
                 bg=COLOR_BG, fg=COLOR_TEXT, 
                 font=(self.app.ui_font_family, 20, "bold")).pack(pady=15)

        self.preview_label = tk.Label(self, bg=COLOR_BG)
        self.preview_label.pack(pady=8)

        btns = tk.Frame(self, bg=COLOR_BG)
        btns.pack(pady=8)
        self.styled_button(btns, "Tải ảnh lên", self.load_image).grid(row=0, column=0, padx=8)
        self.styled_button(btns, "Lưu ảnh", self.save_image).grid(row=0, column=1, padx=8)

        tk.Label(self, text="Nhập khóa (≥8 ký tự và có '@'):", 
                 bg=COLOR_BG, fg=COLOR_TEXT).pack()
        self.key_entry = tk.Entry(self, width=30, show="*")
        self.key_entry.pack(pady=4)

        btns2 = tk.Frame(self, bg=COLOR_BG)
        btns2.pack(pady=8)
        self.styled_button(btns2, "Mã hóa", self.encrypt_image).grid(row=0, column=0, padx=8)
        self.styled_button(btns2, "Giải mã", self.decrypt_image).grid(row=0, column=1, padx=8)

        tk.Button(self, text="← Quay lại", command=lambda: app.show_screen("menu")).pack(pady=6)
        self._img_bytes = None
        self._preview_cache = None

    def load_image(self):
        path = filedialog.askopenfilename(filetypes=[("Image files", "*.png;*.jpg;*.jpeg;*.bmp;*.gif")])
        if not path: return
        with open(path, "rb") as f:
            self._img_bytes = f.read()
        self._show_preview_from_bytes(self._img_bytes)
        messagebox.showinfo("Đã tải", f"Tải ảnh: {os.path.basename(path)}")

    def save_image(self):
        if self._img_bytes is None:
            messagebox.showwarning("Không có dữ liệu", "Chưa có ảnh để lưu.")
            return
        path = filedialog.asksaveasfilename(defaultextension=".png")
        if not path: return
        with open(path, "wb") as f:
            f.write(self._img_bytes)
        messagebox.showinfo("Đã lưu", f"Lưu ảnh tại: {path}")

    def _show_preview_from_bytes(self, data):
        try:
            img = Image.open(io.BytesIO(data))
            img.thumbnail((400, 300))
            tkimg = ImageTk.PhotoImage(img)
            self.preview_label.config(image=tkimg, text="")
            self._preview_cache = tkimg
        except Exception:
            self.preview_label.config(text="Không thể hiển thị ảnh", fg="white")

    def encrypt_image(self):
        if self._img_bytes is None:
            messagebox.showwarning("Không có dữ liệu", "Chưa có ảnh để mã hóa.")
            return
        key = self.key_entry.get()
        if len(key) < 8 or '@' not in key:
            messagebox.showwarning("Khóa không hợp lệ", "Khóa phải ≥8 ký tự và có '@'.")
            return
        try:
            enc = encrypt_unicode(b64_encode_bytes(self._img_bytes), key)
            self._img_bytes = enc.encode("utf-8")
            self.preview_label.config(image="", text="Ảnh đã mã hóa (không thể xem)")
        except Exception as e:
            messagebox.showerror("Lỗi", f"Mã hóa thất bại: {e}")

    def decrypt_image(self):
        if self._img_bytes is None:
            messagebox.showwarning("Không có dữ liệu", "Chưa có ảnh để giải mã.")
            return
        key = self.key_entry.get()
        if len(key) < 8 or '@' not in key:
            messagebox.showwarning("Khóa không hợp lệ", "Khóa phải ≥8 ký tự và có '@'.")
            return
        try:
            txt = self._img_bytes.decode("utf-8")
            decoded_b64 = decrypt_unicode(txt, key)
            decoded = b64_decode_to_bytes(decoded_b64)
            self._img_bytes = decoded
            self._show_preview_from_bytes(decoded)
        except Exception as e:
            messagebox.showerror("Lỗi", f"Giải mã thất bại: {e}")

# ========== MAIN ==========
if __name__ == "__main__":
    app = App()
    app.mainloop()
