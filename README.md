
# Lesson Feedback (Next.js, Pages Router)

> Internal web app for tutors to send lesson feedback to parents. Uses Google Sheets (published as CSV) for contacts and curriculum.

## Key features

- **Automatic CSV load on first page** for Contacts and Curriculum (with runtime `/api/public-env` fallback so it works under Vercel static optimization).
- **Cache-busted** CSV fetches (`?cb=TIMESTAMP`) to avoid stale caches.
- **Robust CSV parser**: CRLF/CR/LF, quoted commas, case-insensitive headers, extra columns ignored.
- **Strand normalization**: trims a leading `"The "` to ensure dropdown matches.
- **Optional live refresh** of both sheets via `NEXT_PUBLIC_SHEET_REFRESH_MS`.
- **Contacts Admin**: merge/replace from a CSV, optional "Remember contacts link" (localStorage), inline edits and deletes.
- **Auth**: `/login` + `middleware.js` gate using `TUTOR_PASSWORD`.
- **Email sending**: Nodemailer (Gmail).

## New additions (your requests)

- **Alphabetical student dropdown** by *first name* **+ search** (name/email) for quick picking.
- **Contacts Admin search** to filter the table.
- **Include Year in emails**: `Year focus: <Year>` automatically added.
- **Include Tutor in emails**: Tutor chosen at login and inserted (`Tutor: <Name>`).
- **Sign‑off**: `Kind regards,\nSuccess Tutoring Parramatta` automatically ensured.
- **Contact line**: `If you have any queries, feel free to contact us on {NEXT_PUBLIC_CONTACT_PHONE}.`
- **Tutor selection on login**: If `NEXT_PUBLIC_TUTORS_CSV_URL` set, pick from a list; otherwise type your name. Stored locally for reuse.
- **Export Sent Emails (CSV)**: Button in Feedback section to download a CSV log (timestamp, tutor, student, parent email, year, subject, strand, lesson, topic, subject line).
- **Mobile usability**: Single‑column on small screens and bigger tap targets.

## File tree

```
.
├─ .env.example
├─ README.md
├─ middleware.js
├─ next.config.js
├─ package.json
├─ styles.css
├─ public/
│  └─ logo.svg
├─ lib/
│  ├─ csv.js
│  ├─ data-context.js
│  └─ env.js
└─ pages/
   ├─ _app.js
   ├─ index.js
   ├─ login.js
   └─ api/
      ├─ health.js
      ├─ login.js
      ├─ logout.js
      ├─ public-env.js
      └─ send-feedback.js
```

## Environment variables

| Name | Required | Notes |
|---|---|---|
| `NEXT_PUBLIC_CONTACTS_CSV_URL` | ✅ | Published CSV for **Contacts** (`id, firstName, lastName, parentName, parentEmail, years`). |
| `NEXT_PUBLIC_CURRICULUM_CSV_URL` | ✅ | Published CSV for **Curriculum** (`year, subject, strand, lesson, topic, template1, template2, template3`). |
| `NEXT_PUBLIC_SHEET_REFRESH_MS` | ⭕ | Milliseconds; when `> 0` auto‑refresh both CSVs. |
| `NEXT_PUBLIC_TUTORS_CSV_URL` | ⭕ | Optional CSV for **tutor names** (header `name` or `firstName,lastName`). |
| `NEXT_PUBLIC_CONTACT_PHONE` | ⭕ | Phone number included in each email line. |
| `TUTOR_PASSWORD` | ✅ | Password for `/login`. |
| `MAIL_USER` | ✅ | Gmail address (use an **App Password**). |
| `MAIL_PASS` | ✅ | Gmail App Password. |
| `REPLY_TO` | ⭕ | Optional reply‑to address. |

## Deploying to Vercel

1. Import this repo.
2. Set env vars in **Vercel → Project Settings → Environment Variables**.
3. Deploy. The app auto‑loads CSVs on first page request; if public envs are not present on the client, it falls back to `/api/public-env` at runtime.

## Acceptance tests

- First load: banner shows “Using Google Sheets (read at …)”, contacts dropdown populated, curriculum templates reflect selected lesson.
- With `NEXT_PUBLIC_SHEET_REFRESH_MS` set, updates apply without redeploy.
- “Use this” performs `{name}` and `{topic}` substitutions.
- Emails include **Year focus**, **Tutor**, **sign‑off**, and **contact line**.
- `/api/send-feedback` sends real email via Gmail.
- `/login` enforces password; tutor is selected/typed and reused.
