# 🎉 Event RSVP – AWS Serverless Project

A full-stack event RSVP web app built on AWS. Users can browse upcoming events, view event details and live RSVP stats, and submit their RSVP — all backed by a serverless architecture.

> Built as a hands-on AWS project by following a YouTube tutorial, then deployed and configured end-to-end on my own AWS account.

---

## 🧱 Architecture

```
Frontend (S3 + CloudFront)
        │
        ▼
   API Gateway
        │
        ▼
  AWS Lambda (Node.js)
        │
   ┌────┴────┐
   ▼         ▼
 MySQL    DynamoDB
```

- **Frontend**: Static HTML/CSS/JS hosted on Amazon S3, delivered via CloudFront for fast, cached global access.
- **API layer**: Amazon API Gateway routes requests to Lambda functions.
- **Compute**: AWS Lambda handles all backend logic (fetching events, calculating stats, processing RSVPs).
- **Data**: MySQL stores structured event data; DynamoDB is used for RSVP-related data.

---

## ✨ Features

- Browse a list of upcoming events
- View individual event details
- See live RSVP stats and attendee counts per event
- Submit an RSVP for an event
- Fully serverless backend — no servers to manage

---

## 📁 Project Structure

```
.
├── index.html           # Main UI
├── style.css             # Styling
├── app.js                 # Entry script (loads events)
├── events.js              # Event logic, modal, and RSVP handling
├── utils.js               # API helper functions & formatters
├── index.js               # Lambda backend handler
├── database-notes.txt     # SQL setup notes
├── package.json
├── package-lock.json
└── .gitignore
```

---

## 🛠️ Tech Stack

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Node.js (AWS Lambda)
- **API**: Amazon API Gateway
- **Database**: MySQL + DynamoDB
- **Hosting/CDN**: Amazon S3 + CloudFront

---

## ⚙️ Setup & Deployment

### 1. Backend (Lambda)

Set the following environment variables in your Lambda configuration:

| Variable  | Example                                       | Description        |
|-----------|------------------------------------------------|---------------------|
| `REGION`  | `ap-southeast-1`                               | AWS region          |
| `DB_HOST` | `mydb.xxxxx.rds.amazonaws.com`                 | MySQL host          |
| `DB_USER` | `admin`                                        | MySQL username      |
| `DB_PASS` | `********`                                     | MySQL password      |
| `DB_NAME` | `eventsdb`                                     | MySQL database name |

Install dependencies:

```bash
npm install
```

### 2. API Endpoints

| Method | Path                     | Purpose               |
|--------|--------------------------|------------------------|
| GET    | `/events`                | Fetch all events       |
| GET    | `/event/{event_id}`      | Fetch a single event   |
| GET    | `/stats/{event_id}`      | Get RSVP counts        |
| GET    | `/attendees/{event_id}`  | Get attendee list      |
| POST   | `/rsvp`                  | Submit an RSVP         |

Make sure CORS is enabled on your API Gateway routes.

### 3. Hosting (S3 + CloudFront)

1. Upload `index.html`, `style.css`, and JS files to an S3 bucket.
2. Create a CloudFront distribution pointing to that bucket.
3. Set the **Default Root Object** to `index.html`.

### 4. Updating the Frontend

After making changes and re-uploading to S3, invalidate the CloudFront cache so visitors get the latest version:

1. Go to **CloudFront → your distribution → Invalidations → Create invalidation**
2. Enter `/*` to clear the entire cache.
3. Wait for the status to show **Completed**.
4. Hard refresh your browser (`Ctrl+F5` on Windows, `Cmd+Shift+R` on Mac).

---

## 📚 What I Learned

- Setting up a serverless API with API Gateway and Lambda
- Connecting Lambda to both a relational (MySQL) and NoSQL (DynamoDB) database
- Hosting a static frontend on S3 and distributing it globally with CloudFront
- Managing cache invalidation for a CDN-backed frontend
- End-to-end deployment of a full-stack app entirely within AWS

---

## 🙏 Credits

This project was built by following an AWS full-stack tutorial on YouTube, then implemented and deployed on my own AWS account.

---

## 📄 License

Add a license of your choice (e.g., MIT) if you'd like others to reuse this code.
