# Madhila Tech Members

Live site: https://rajkumarg-dev.github.io/madhilatech-members/

A GitHub Pages member hub for Madhila Tech: landing page, local-demo register/sign-in, role selection, member dashboard, projects, budget planning, tech tracks, execution checklist and a rule-based assistant chatbot.

## Important: registration fee and payment

- Registration is shown as **₹5** for information only.
- **Payment setup is pending Raj approval.**
- This site collects **no money** and asks for **no card, UPI or bank details**. There is no payment link.
- Do not pay anyone claiming to collect the ₹5 for this site until Raj approves and publishes an official payment method.

## Roles

- If the entered name contains **Kishore** (case-insensitive), only **Partner / Co-founder** is enabled; Member, Developer, Admin, Mentor, Designer and Contributor are disabled.
- For everyone else, Member / Developer / Admin / Mentor / Designer / Contributor are enabled and Partner / Co-founder is disabled.

This is a front-end demo rule only. A real system must enforce roles on the server.

## Local demo accounts

Register/sign-in stores demo data in the browser `localStorage` only. It is not secure authentication and is not shared between devices. Never reuse an important password.

## Features

- Landing page and member value proposition
- Register, sign in, demo member and sign out (local only)
- Dashboard with project, budget, progress and role stats
- Add projects, add budget-planning items with totals, execution checklist with progress
- Tech tracks: Web, Go backend, Python & AI, chatbots, cloud/DevOps, product/design
- Assistant chatbot answering joining, roles, ₹5/payment-pending, budget, projects and tracks

## Run locally

Open `index.html`, or serve it:

```bash
python3 -m http.server 8000
# visit http://localhost:8000
```

## Backend example: Go

A minimal Go API for a future real backend (members + chatbot reply). Add a database, password hashing (bcrypt/argon2), sessions/JWT, validation, rate limiting and server-side role checks before production.

```go
package main

import (
  "encoding/json"
  "log"
  "net/http"
  "strings"
)

type Member struct {
  Name string `json:"name"`
  Email string `json:"email"`
  Role string `json:"role"`
}

func roleAllowed(name, role string) bool {
  if strings.Contains(strings.ToLower(name), "kishore") {
    return role == "Partner / Co-founder"
  }
  return role != "Partner / Co-founder"
}

func register(w http.ResponseWriter, r *http.Request) {
  var m Member
  if err := json.NewDecoder(r.Body).Decode(&m); err != nil || !roleAllowed(m.Name, m.Role) {
    http.Error(w, "invalid member or role", http.StatusBadRequest)
    return
  }
  // TODO: hash password, save to DB, return a session token.
  // TODO: only after Raj approval, create a ₹5 payment order via an approved gateway.
  json.NewEncoder(w).Encode(map[string]string{"status": "registered", "role": m.Role})
}

func chat(w http.ResponseWriter, r *http.Request) {
  var in struct{ Message string `json:"message"` }
  _ = json.NewDecoder(r.Body).Decode(&in)
  reply := "Ask about joining, roles, projects, budget or tech tracks."
  if strings.Contains(strings.ToLower(in.Message), "pay") {
    reply = "Registration is ₹5, but payment setup is pending Raj approval; no payment is collected yet."
  }
  json.NewEncoder(w).Encode(map[string]string{"reply": reply})
}

func main() {
  http.HandleFunc("/api/register", register)
  http.HandleFunc("/api/chat", chat)
  log.Fatal(http.ListenAndServe(":8080", nil))
}
```

Run: `go run main.go`

## Backend example: Python (FastAPI chatbot)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, EmailStr

app = FastAPI(title="Madhila Tech Members API")

class Member(BaseModel):
    name: str
    email: EmailStr
    role: str

class ChatIn(BaseModel):
    message: str

def role_allowed(name: str, role: str) -> bool:
    if "kishore" in name.lower():
        return role == "Partner / Co-founder"
    return role != "Partner / Co-founder"

@app.post("/api/register")
def register(member: Member):
    if not role_allowed(member.name, member.role):
        raise HTTPException(400, "Role not allowed for this name")
    # TODO: hash password, save to DB, issue session/JWT.
    # TODO: ₹5 payment only after Raj approval via an approved gateway.
    return {"status": "registered", "role": member.role}

@app.post("/api/chat")
def chat(data: ChatIn):
    q = data.message.lower()
    if "pay" in q or "₹5" in q:
        return {"reply": "Registration is ₹5, but payment setup is pending Raj approval; no payment is collected yet."}
    if "kishore" in q or "role" in q:
        return {"reply": "Kishore: Partner / Co-founder only. Others: Member, Developer, Admin, Mentor, Designer or Contributor."}
    return {"reply": "Ask about joining, roles, projects, budget planning or tech tracks."}
```

Run: `pip install fastapi uvicorn pydantic[email]` then `uvicorn main:app --reload`

## Deployment

GitHub Pages: Settings → Pages → Deploy from a branch → `main` / root.

## Roadmap

Real authentication, database, admin approval, server-side roles, project/budget persistence, notifications, and — only after Raj approval — an official ₹5 payment flow.
