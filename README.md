# MERN Stack Real-Time Chat Application

This is a full-stack, real-time chat application built with the MERN stack (MongoDB, Express.js, React.js, Node.js) plus Socket.io. It features user authentication, real-time messaging, image sharing, and online presence indicators.

This project is based on the [MERN Stack Project: Realtime Chat App Tutorial](https://www.youtube.com/watch?v=ntKkVrQqBYY) by **Codesistency**.

## ✨ Features

* **User Authentication:** Secure user sign-up, login, and logout using JSON Web Tokens (JWT). Passwords are securely hashed using `bcrypt.js`.
* **Real-Time Messaging:** Instant message delivery and real-time communication powered by **Socket.io**.
* **Text & Image Support:** Users can send both text messages and upload images, which are hosted on **Cloudinary**.
* **Online Presence:** See which users are currently online in real-time.
* **Customizable Themes:** A settings page featuring 32 different themes, built with **Daisy UI**.
* **Profile Customization:** Users can update their profile picture.
* **Responsive Design:** The UI is fully responsive and works on both desktop and mobile devices.
* **Modern UI/UX:** Built with **Tailwind CSS** and includes loading skeletons, error notifications (react-hot-toast), and a clean, modern interface.
* **Global State Management:** Uses **Zustand** for efficient and simple client-side state management.

## 🚀 Technology Stack

### Frontend (Client)
* **React.js:** A JavaScript library for building user interfaces.
* **Zustand:** A small, fast, and scalable state-management solution.
* **Tailwind CSS:** A utility-first CSS framework for rapid UI development.
* **Daisy UI:** A component library for Tailwind CSS.
* **Socket.io-Client:** The client-side library for real-time websocket communication.
* **Axios:** A promise-based HTTP client for making requests to the backend.
* **React Router DOM:** For client-side routing.
* **React Hot Toast:** For user notifications.

### Backend (API)
* **Node.js:** A JavaScript runtime environment.
* **Express.js:** A minimal and flexible Node.js web application framework.
* **MongoDB:** A NoSQL database used to store user and message data (with **Mongoose** as the ODM).
* **Socket.io:** The server-side library for enabling real-time, bidirectional communication.
* **JSON Web Tokens (JWT):** For generating secure authentication tokens.
* **Bcrypt.js:** For hashing user passwords.
* **Cloudinary:** A cloud-based service for image and video management (used for image uploads).
* **Cookie-Parser:** Middleware to parse `Cookie` header and populate `req.cookies`.
* **dotenv:** For managing environment variables.

---

## 🏁 Getting Started

To get a local copy up and running, follow these simple steps.

### Prerequisites

You will need the following tools and services installed on your machine:
* [Node.js](https://nodejs.org/) (v18.x or higher recommended)
* [npm](https://www.npmjs.com/) (comes with Node.js)
* A **MongoDB Atlas** account for the database. [Create one here](https://www.mongodb.com/cloud/atlas)
* A **Cloudinary** account for image hosting. [Create one here](https://cloudinary.com/)

### 1. Clone the Repository

```bash
git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
cd your-repo-name
