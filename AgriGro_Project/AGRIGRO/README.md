# 🌱 Agri Gro – Agriculture Products E-Commerce Platform

Agri Gro is a Django-based e-commerce project designed for selling and purchasing agricultural products, similar to Amazon but focused on farming needs.  
It connects farmers, suppliers, and customers to buy and sell seeds, fertilizers, tools, and fresh produce online.

---

## 🚀 Features
- User authentication (signup, login, logout)
- Product categories (Seeds, Fertilizers, Tools, Crops, etc.)
- Add to Cart & Checkout system
- Order management
- Admin dashboard (manage products, users, and orders)
- Secure and scalable design

---

## 🛠️ Tech Stack
- **Backend:** Django, Python  
- **Frontend:** HTML, CSS, Bootstrap  
- **Database:** SQLite (default), compatible with MySQL/PostgreSQL  
- **Others:** Django ORM, Django Admin, Crispy Forms  

---

## ⚙️ Installation Guide

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/agri-gro.git
   cd agri-gro
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv env
   source env/bin/activate   # On Mac/Linux
   env\Scripts\activate      # On Windows
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply migrations**
   ```bash
   python manage.py migrate
   ```

5. **Create superuser (admin)**
   ```bash
   python manage.py createsuperuser
   ```

6. **Run the server**
   ```bash
   python manage.py runserver
   ```

7. **Open in browser**
   ```
   http://127.0.0.1:8000/
   ```

---

## 📸 Screenshots
(Add screenshots of homepage, product list, and cart system here)  
Example:  
```markdown
![Homepage](screenshots/home.png)
![Cart Page](screenshots/cart.png)
```

---

## 📌 Future Scope
- Payment gateway integration  
- Mobile responsive UI  
- AI-based crop/product recommendations  
- Delivery tracking system  

---

## 👨‍💻 Author
Developed by **[Your Name]**  
📧 Email: your-email@example.com  
🔗 GitHub: [your-username](https://github.com/your-username)
