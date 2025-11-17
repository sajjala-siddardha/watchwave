# 🎬 WatchWave – Movie & Anime Streaming UI  
A modern streaming platform UI inspired by Netflix & Prime Video.  
Fast, responsive, stylish — with categories, filters, watchlist & profile menu.

---

## 🚀 Features

### 🔥 UI / UX
- Fully responsive (Mobile + Laptop)
- Smooth animations  
- Dynamic movie cards  
- Trending slider header  

### 🔍 Search
- Instant autocomplete  
- Filters movies as you type  
- Opens movie page on click  

### 🎭 Categories & Filters
- Action / Crime / Drama / Sci-Fi / Comedy  
- Filter by Year (2000–2025)  
- A–Z Alphabet filter  
- Rating slider  
- Latest uploads section  

### 🧺 Watchlist System
- Add/remove from watchlist with a single click  
- Stored in `localStorage`  
- Watchlist page with movie cards  

### 👤 Profile Menu
- Profile image  
- Dropdown animation  
- Profile page  
- Watchlist button  
- Logout  

### 🌗 Dark / Light Theme
- Saves theme in `localStorage`  
- Smooth transition  

---

## 🗂️ Project Structure

```
watchwave/
│── index.html
│── home.html
│── login.html
│── profile.html
│── watchlist.html
│── style.css
│── app.js
│── movies-data.js
│── updated.js
│── login.js
│── img/
│── mimg/
│── README.md
```

---

## 🛠️ Technologies Used
- HTML5  
- CSS3  
- JavaScript  
- Firebase Authentication  
- LocalStorage  
- Font Awesome  
- Google Fonts (Poppins)

---

## 🧩 How To Run Locally

### 1️⃣ Clone the Repository
```sh
git clone https://github.com/your-username/watchwave.git
```

### 2️⃣ Open Folder
```sh
cd watchwave
```

### 3️⃣ Run the UI  
Just open `home.html` in a browser  
or use VS Code **Live Server**.

---

## 🔑 Firebase Google Login Setup (Optional)

Replace this block inside `updated.js` & `login.js`:

```js
const firebaseConfig = {
  apiKey: "",
  authDomain: "",
  projectId: "",
  storageBucket: "",
  messagingSenderId: "",
  appId: ""
};
```

Enable **Google Auth** in Firebase Console.

---

## 🖼️ Screenshots
(Add your own images here)

```
![Home](img/home-preview.png)
![Search](img/search.png)
![Watchlist](img/watchlist.png)
```

---

## 📌 Future Enhancements
- Real video player  
- Backend API  
- Add admin dashboard  
- Notifications  
- Recently watched list  

---

## 🤝 Contributing
Feel free to open pull requests.  
Issues & suggestions are welcome!

---

## 📄 License
This project is under the **MIT License**.

