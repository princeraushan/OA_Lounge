# 🚀 OaDiscussion

OaDiscussion is a platform designed for discussing Online Assessments (OAs), coding problems, interview questions, and solutions. It helps students and developers collaborate, share knowledge, and prepare effectively for technical interviews and coding contests.

---

## 🌟 Features

- 💬 Discussion forum for coding problems & OAs  
- 🧠 Share and explore solutions  
- 🔍 Search discussions by topic/company/problem  
- 👥 Community-driven Q&A  
- 🛠️ Easy-to-use interface  

---

## 🛠️ Tech Stack

- **Frontend:** HTML / CSS / JavaScript (or React if used)  
- **Backend:** Node.js / Express (if applicable)  
- **Database:** MongoDB / MySQL  
- **Authentication:** JWT / Session-based  

---

## 📸 Screenshots

### 🏠 Home Page
![Home Page](assets/1.png)

### 💬 Discussion Page
![Discussion Page](assets/2.png)

### 🔐 Login Page
![Login Page](assets/3.png)

### 📝 Create Post
![Create Post](assets/create-post.png)

> ⚠️ Make sure your image names match exactly (case-sensitive)

---

## 📂 Project Structure
OaDiscussion/
│── assets/ # Screenshots/images
│── client/ # Frontend code
│── server/ # Backend code
│── routes/ # API routes
│── models/ # Database models
│── controllers/ # Business logic
│── package.json
│── README.md


---

## ⚙️ Installation & Setup

### 1. Clone the repository


git clone https://github.com/princeraushan/OA_Lounge

cd OaDiscussion


### 2. Install dependencies


npm install


### 3. Setup environment variables

Create a `.env` file in the root directory:


PORT=5000
DB_URI=your_database_url
JWT_SECRET=your_secret_key


### 4. Run the project


npm start


---

## 🔌 API Endpoints

| Method | Endpoint        | Description              |
|--------|----------------|--------------------------|
| GET    | /posts         | Get all discussions      |
| POST   | /posts         | Create new discussion    |
| GET    | /posts/:id     | Get a single post        |
| POST   | /auth/login    | User login               |
| POST   | /auth/register | User registration        |

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository  
2. Create your feature branch (`git checkout -b feature-name`)  
3. Commit your changes (`git commit -m 'Add feature'`)  
4. Push to the branch (`git push origin feature-name`)  
5. Open a Pull Request  

---

## 🐛 Issues

If you encounter any issues or have feature requests, feel free to open an issue.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Ayush**  
GitHub: https://github.com/princeraushan 

---

## ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub!
🔧 If your image names are different

Just replace:

assets/home.png
assets/discussion.png

with your actual filenames.

If you want, paste your assets folder file names, and I’ll make it perfectly matched + add fancy badges & GIF preview 🚀