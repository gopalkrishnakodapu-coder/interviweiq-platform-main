# InterviewIQ

InterviewIQ is an AI-powered interview preparation platform. It uses AI-generated interview questions and feedback to help users practice and improve their interview skills, with built-in user accounts and payment support for premium features.

## Features

- 🤖 **AI-Powered Interviews** — Dynamic interview question generation and feedback powered by OpenRouter AI
- 👤 **User Authentication** — Secure sign-up and login system
- 💳 **Payments** — Integrated subscription/payment handling via Razorpay
- 📄 **Resume/PDF Support** — Parses and processes PDF documents (resumes, etc.) using `pdfjs-dist`
- ⚡ **REST API** — Clean, modular Express.js backend

## Tech Stack

- **Backend:** Node.js, Express.js
- **AI Integration:** OpenRouter API
- **Payments:** Razorpay
- **PDF Processing:** pdfjs-dist
- **Dev Tooling:** Nodemon for live reload

## Project Structure

```
interviewIQ/
└── server/
    ├── routes/
    │   ├── auth.route.js        # User authentication endpoints
    │   ├── interview.route.js   # Interview session & question endpoints
    │   ├── payment.route.js     # Razorpay payment endpoints
    │   └── user.route.js        # User profile/account endpoints
    ├── services/
    │   ├── openRouter.service.js  # AI question/feedback generation
    │   └── razorpay.service.js    # Payment processing logic
    ├── public/                  # Static assets
    ├── package.json
    └── package-lock.json
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm
- A [Razorpay](https://razorpay.com/) account and API keys (for payment features)
- An [OpenRouter](https://openrouter.ai/) API key (for AI features)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/mtsssrinivas/interviewIQ.git
   cd interviewIQ/server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the `server` folder with your credentials:
   ```env
   PORT=5000
   OPENROUTER_API_KEY=your_openrouter_api_key
   RAZORPAY_KEY_ID=your_razorpay_key_id
   RAZORPAY_KEY_SECRET=your_razorpay_key_secret
   ```
   (Add any additional variables your project uses, e.g. database connection strings, JWT secrets, etc.)

4. Start the development server:
   ```bash
   npm run dev
   ```
   Or, for production:
   ```bash
   npm start
   ```

The server will start on the port specified in your `.env` file (default: `5000`).

## API Overview

| Route | Description |
|---|---|
| `/api/auth` | User registration and login |
| `/api/user` | User profile management |
| `/api/interview` | AI interview session and question endpoints |
| `/api/payment` | Razorpay payment/order endpoints |

## Environment Variables

| Variable | Description |
|---|---|
| `PORT` | Port the server runs on |
| `OPENROUTER_API_KEY` | API key for AI-generated interview content |
| `RAZORPAY_KEY_ID` | Razorpay public key ID |
| `RAZORPAY_KEY_SECRET` | Razorpay secret key |

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open a pull request or issue.

## License

This project is licensed under the MIT License.
