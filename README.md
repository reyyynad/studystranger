# 🤝 StudyStranger

**Study with a stranger. Finish what you came for.**

No friends online? StudyStranger pairs you with another student who's studying right now. You each share what you'll finish, focus together until the timer ends, then check in.

---

## 🎮 How it works

1. **Make your study character.** Strangers only see your character, first name and country flag (from your network). There's an 18+ check.
2. **Pick a length:** 25, 50 or 90 minutes. You're paired with someone who picked the same.
3. **Share your goal.** You both answer *"What do you want to finish in this session?"* and press **I'm in**. The timer starts when you're both in.
4. **Focus together.** One shared timer, both characters, live status (focusing / connection shaky / left). No chatting, only friendly reactions: 👋 🔥 💪 ☕ ✅ 👏
5. **Check in.** When time's up, your partner asks *"did you finish?"*, and you see each other's answers.
6. **Keep going?** If you both say yes, a new round starts with the same partner.

**Why people stay:** both commit before the start · your partner sees if you leave early · leaving early resets your streak · the browser asks "Leave site?" if you try to close mid-session · lose Wi-Fi and you get 3 minutes to come back.

**Safety:** no free text between strangers · 18+ check · **Report** removes you from the session and you're never paired with that person again.

---

## 🛠 For the person deploying it

```
index.html          page layout
style.css           the look
js/main.js          starts the app
js/core.js          shared: helpers, character drawing, character studio
js/focus.js         the screens: pick → finding → session → check-in
api/_lib/redis.js   database helper (not a route)
api/_lib/guard.js   rate limits + the human check
api/focus.js        matching, sessions, presence, check-ins, reports
api/config.js       public settings for the page (is the human check on?)
vercel.json         runs the server in Frankfurt, next to the database
dev-server.js       run everything offline: node dev-server.js
```

**Deploy on Vercel:**

1. Put this folder in its own GitHub repo, e.g. `studystranger`.
2. In Vercel, go to **Add New → Project**, import it, name it `studystranger`, and press **Deploy**.
3. Connect the database: go to **Storage → Upstash for Redis → your existing database → Connect to Project → studystranger**. You can reuse the same database as itsfinalism: the two sites use different keys and never touch each other's data. Upstash's free plan allows only 1 database.
4. **Redeploy** (Deployments → ⋯ → Redeploy).
5. Open `studystranger.vercel.app` in a normal window and a private window, pick the same length, and you should be matched.

**Human check (recommended for a public site):** in Cloudflare Turnstile, add `studystranger.vercel.app` to your widget's hostnames (or make a new widget), then add `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET_KEY` in this Vercel project's **Settings → Environment Variables** and redeploy.

**Built-in limits:** 40 matching checks per minute per person · 10 reports per hour per person · one human check per day.

**Try it offline:** `node dev-server.js`, then open http://localhost:3000 in two windows (one private).

## 📈 Cost and scale

| Per person in a session | Per hour |
|---|---|
| Website calls | ~120 |
| Database commands | ~360 |

- Free plans: roughly 1,400 hours of sessions a month (shared with itsfinalism if you use one database).
- Upstash $10 fixed plan: unlimited commands. Vercel Pro when Vercel's usage page says you're close.
- Tens of thousands online at once: move sessions to a live-push service (Cloudflare Durable Objects).

---

*Made by Renad Elsafi ♥*
# studystranger
