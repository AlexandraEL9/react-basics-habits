# Set Up App

1) Create the repo on GitHub

- New repository → Name: react-habits
- Do not add a README, .gitignore, or license (keep it empty).
- Copy the HTTPS URL (e.g., https://github.com/<you>/react-habits.git).

2) Clone && open in VS Code

```powershell
# Pick where you keep projects
cd C:\Users\alexa

# Clone the empty repo
git clone https://github.com/<you>/react-habits.git
# ensure in project folder
cd react-habits

# Open in VS Code
code .
```

3) Scaffold React into this folder
```powershell
# Create the React app in the current (cloned) folder
npx create-react-app .
```

4) First commit & Push
```powershell
git add -A
git commit -m "Initial React app setup (CRA)"
git push -u origin main
```

5) Run app
```powershell
npm start
```

---

## Working adaptations.

- Replace App.js