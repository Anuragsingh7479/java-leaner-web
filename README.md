# ForgeLearn AI

ForgeLearn AI is a local-first Java and DSA learning platform built to feel closer to a real product than a classroom demo. It now includes password-protected access, owner/admin controls, one-device locking for student accounts, admin-managed payments, AI tutor memory, real interview-style question banks, local Java execution, and a mobile-optimized interface.

## What is included

- React + Vite + Tailwind frontend
- Express backend with protected API routes
- Local JSON storage in `/database`
- OpenAI tutor support with local memory
- Mock tutor fallback when no OpenAI key is provided
- Local Java compilation and execution using `javac` and `java`
- Owner/admin panel for:
  - approving or blocking users
  - resetting device bindings
  - changing price and plan labels
  - managing payment mode
  - storing Razorpay credentials locally

## Serious-product features added

- Authentication system
  - login
  - registration
  - owner/admin bypass account
  - session cookies
- Device binding
  - student accounts can be locked to one device
  - owner can reset the device lock
- Payment system
  - manual payment-link or QR mode
  - Razorpay Payment Link mode
  - admin-managed price and payment instructions
  - student payment proof submission
  - admin approval flow
- AI tutor memory
  - remembers recent struggles
  - keeps per-topic memory
  - stores local tutor notes
  - uses `previous_response_id` in OpenAI mode when available
- Interview content
  - curated interview-style Java/DSA questions
  - company tags
  - expected approach
  - follow-up questions
- Mobile improvements
  - improved responsive layouts
  - mobile bottom navigation
  - better auth/payment flows on small screens

## Folder structure

```text
.
├── client
│   └── src
├── server
│   └── src
└── database
    ├── content.json
    ├── interview-questions.json
    └── state.template.json
```

## Requirements

- Node.js 18 or newer
- npm
- Java JDK 17 or newer

Check Java:

```bash
java -version
javac -version
```

## Run locally

```bash
npm install
npm run dev
```

That starts:

- backend: `http://localhost:4000`
- frontend: `http://localhost:5173`

## Owner account

The owner account is controlled through environment variables:

```env
ADMIN_EMAIL=owner@forgelearn.local
ADMIN_PASSWORD=change-me-admin
```

Important:

- change the default owner password before selling
- the owner account bypasses all student pricing rules
- pricing rules apply to students, not the owner

## OpenAI setup

The app works without an OpenAI key. If you want the live tutor:

1. Copy `.env.example` to `.env`
2. Add `OPENAI_API_KEY`
3. Restart the server

Without a key, the tutor still works in mock mode with local memory.

## Payment setup

Two payment modes are supported from the owner panel:

1. `manual_link`
   - you set the payment link or QR text yourself
   - the app displays it to students
   - students submit payment proof
   - you approve access

2. `razorpay_link`
   - you set `razorpayKeyId` and `razorpayKeySecret` from the owner panel
   - the app creates Razorpay Payment Links for students
   - students pay through the hosted Razorpay link
   - you can sync payment status from the owner panel

## Important product note

This is still a local-first app. That means:

- it is strong for local admin control on the machine running the app
- it is not a full hosted licensing platform
- if you want remote commercial management across many customer machines, you should later add a hosted licensing/payment verification service

For now, this version gives you a much stronger local product foundation and a clean upgrade path.

## Storage

All data stays local:

- users
- sessions
- progress
- quiz scores
- assignments
- tutor memory
- payment requests
- admin settings

The active file is:

- `database/state.json`

It is created automatically from `database/state.template.json`.

## Useful scripts

```bash
npm run dev
npm run build
npm run start
```

## Verified

The current implementation was verified with:

- server syntax checking
- successful frontend production build
- secure owner login flow
- student registration flow
- payment request and proof submission flow
- owner approval flow
- protected dashboard access after approval
- AI tutor memory updates
- interview-question catalog loading
- local Java code execution
