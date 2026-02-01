# All-Abode - Real Estate Application

A full-stack real estate platform built with React, Node.js, Express, and MongoDB. This application allows users to browse properties, create listings, and communicate with potential buyers/sellers through an integrated chat system.

## 🚀 Features

- **User Authentication**: Secure signup and login system with JWT
- **Property Listings**: Browse and search for properties with filters
- **Interactive Map**: View property locations using React Leaflet
- **Rich Text Editor**: Create detailed property descriptions with React Quill
- **Real-time Chat**: Communicate between users with the chat system
- **Responsive Design**: Works on desktop and mobile devices

## 🛠 Tech Stack

### Frontend
- React 18
- React Router v7
- Vite (Build Tool)
- Axios (HTTP Client)
- React Leaflet (Maps)
- React Quill (Rich Text Editor)
- SCSS (Styling)

### Backend
- Node.js with Express
- MongoDB with Mongoose
- Prisma (ORM)
- JWT (Authentication)
- Bcrypt (Password Hashing)
- CORS (Cross-Origin Resource Sharing)

## 📋 Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- MongoDB Atlas account or local MongoDB installation

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/MuhammadYaafay/realEstateApplication.git
   cd realEstateApplication
   ```

2. **Install server dependencies**
   ```bash
   cd api
   npm install
   ```

3. **Install client dependencies**
   ```bash
   cd ../client
   npm install
   ```

## ⚙️ Configuration

1. **Backend Configuration**
   - Create a `.env` file in the `api` directory with the following variables:
     ```
     PORT=8800
     MONGODB_URI=your_mongodb_connection_string
     JWT_SECRET=your_jwt_secret_key
     ```

2. **Frontend Configuration**
   - Create a `.env` file in the `client` directory with the following variables:
     ```
     VITE_API_URL=http://localhost:8800/api
     ```

## 🏃‍♂️ Running the Application

1. **Start the backend server**
   ```bash
   cd api
   npm run dev
   ```

2. **Start the frontend development server**
   ```bash
   cd ../client
   npm run dev
   ```

3. Open [http://localhost:5173](http://localhost:5173) in your browser

## 📁 Project Structure

```
realEstateApplication/
├── api/                    # Backend server
│   ├── controllers/        # Route controllers
│   ├── middleware/         # Custom middleware
│   ├── models/             # Database models
│   ├── routes/             # API routes
│   ├── app.js              # Express app configuration
│   └── package.json
│
└── client/                 # Frontend React app
    ├── public/             # Static files
    └── src/
        ├── components/     # Reusable UI components
        ├── context/        # React context providers
        ├── routes/         # Page components
        ├── App.jsx         # Main App component
        └── main.jsx        # Entry point
```

## 🔒 Environment Variables

### API (.env)
- `PORT`: Backend server port (default: 8800)
- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: Secret key for JWT token generation

### Client (.env)
- `VITE_API_URL`: Base URL for API requests (default: http://localhost:8800/api)

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.