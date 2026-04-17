# Sign In and Account

AI Tutor uses **Google Sign-In** for authentication. No separate account creation is needed.

## How to Sign In

You can sign in from two places:

1. **Navigation bar** — Click the "Sign in" button in the top-right corner
2. **Home page** — Click the "Sign in with Google" card in the middle of the page

A Google popup will appear. Select your Google account and you're in.

## What Signing In Gives You

| Feature | Without sign-in | With sign-in |
|---------|----------------|-------------|
| Learning Mode chat | Works (no history saved) | Chat history saved and searchable |
| Auto Grader | Works fully | Works fully |
| My Learning Bar | Progress saved in browser only | Progress synced to cloud |
| Switch devices | Progress lost | Progress follows your account |

## How to Sign Out

Click **Sign out** next to your name in the top-right corner of the navigation bar.

## Privacy

- We only access your Google email, display name, and profile photo
- No password is stored — authentication is handled entirely by Google
- Your chat history and learning progress are tied to your Google email
- You can delete individual chat sessions from the Chat History sidebar

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Popup flashes and closes | Make sure the site domain is authorized in your browser. Try disabling popup blockers. |
| "auth/unauthorized-domain" error | The site domain hasn't been registered in Firebase. Contact the admin. |
| Sign-in button does nothing | Firebase may not be configured. Check browser console (F12) for errors. |
