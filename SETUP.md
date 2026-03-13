# Project Setup Guide

## Prerequisites Installation

### Step 1: Install Git

**Windows:**
1. Download from: https://git-scm.com/download/win
2. Run the installer (accept defaults)
3. Restart your terminal/PowerShell
4. Verify installation:
   ```powershell
   git --version
   ```

**macOS:**
```bash
brew install git
git --version
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install git
git --version
```

---

### Step 2: Install Node.js 20.x LTS

**Windows:**
1. Download from: https://nodejs.org/en/download
2. Choose LTS version (20.x)
3. Run installer (accept defaults)
4. Verify installation:
   ```powershell
   node --version
   npm --version
   ```

**macOS:**
```bash
brew install node@20
node --version
npm --version
```

**Linux (Ubuntu/Debian):**
```bash
curl -sL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs
node --version
npm --version
```

---

### Step 3: Configure Git (First Time Only)

```powershell
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global core.editor "code"

# Verify configuration
git config --global --list
```

---

## Initialize Project Repository

Once Git is installed, run these commands in the project directory:

```powershell
# Navigate to project
cd "d:\Personal\Projects\Terraform-Associate-Certification-Exam-Prep"

# Initialize git repository
git init

# Add all files
git add .

# Create initial commit
git commit -m "chore: initial project setup with PRD, design, and tech specs"

# Verify commit
git log

# Check status
git status
```

**Output should show:**
```
On branch master
nothing to commit, working tree clean
```

---

## Command Cheat Sheet

### Basic Git Commands

```powershell
# Check status
git status

# View recent commits
git log

# Create a new branch
git checkout -b feature/feature-name

# Switch branches
git checkout branch-name

# Stage changes
git add .
git add filename.txt

# Commit changes
git commit -m "feat: description of changes"

# Push to remote (after adding remote)
git push origin branch-name

# Pull latest changes
git pull origin main
```

---

## Initialize Next.js Project (After Git Setup)

Once Git is configured, run:

```powershell
cd "d:\Personal\Projects\Terraform-Associate-Certification-Exam-Prep"

# Create Next.js project
npx create-next-app@latest . --typescript --tailwind --eslint
# Choose these options:
# - TypeScript? Yes
# - ESLint? Yes
# - Tailwind CSS? Yes
# - App Router? Yes
# - Src directory? Yes
# - Turbopack? Yes
# - Customize import path? No (accept default)

# Install additional dependencies
npm install zustand react-query axios zod react-hook-form next-auth prisma recharts shadcn-ui

# Initialize Prisma
npx prisma init

# Install Prisma CLI
npm install -D prisma

# Create initial commit
git add .
git commit -m "feat: setup next.js project with typescript and dependencies"
```

---

## Project Structure After Setup

```
terraform-associate-exam-prep/
├── .git/                          (Git repository - auto created)
├── .gitignore                     ✅ (Already created)
├── app/                           (Next.js app directory)
│   ├── layout.tsx
│   ├── page.tsx
│   └── api/                       (API routes)
├── components/                    (React components)
├── .env.local                     (Create with actual values)
├── .env.example                   (Create template)
├── package.json                   (Auto-generated)
├── tsconfig.json                  (Auto-generated)
├── tailwind.config.ts             (Auto-generated)
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── prd.md                         ✅ (Already created)
├── designdoc.md                   ✅ (Already created)
├── datasetdesign.md               ✅ (Already created)
├── tech-rules.md                  ✅ (Already created)
├── task.md                        ✅ (Already created)
├── req.md                         ✅ (Already created)
├── README.md                      (Project overview)
└── docs/                          (Additional documentation)
```

---

## Environment Variables Setup

Create `.env.local` file:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/terraform_exam_dev"

# NextAuth
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate-a-random-secret-key"

# OAuth - Google
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"

# OAuth - GitHub
GITHUB_CLIENT_ID="your-github-client-id"
GITHUB_CLIENT_SECRET="your-github-client-secret"

# Optional - Error Tracking
SENTRY_AUTH_TOKEN="your-sentry-token"
```

**Generate NEXTAUTH_SECRET:**
```powershell
# Windows PowerShell
[Convert]::ToBase64String([System.Random]::new() | % { [byte]::new() } | select -first 32) | select -unique
# Or use online tool: https://generate-secret.vercel.app/
```

---

## Next Steps After Setup

1. **Create GitHub Repository:**
   ```powershell
   # Create repo on GitHub.com
   # Then link it:
   git remote add origin https://github.com/yourusername/terraform-exam-lab.git
   git branch -M main
   git push -u origin main
   ```

2. **Setup Development Tools:**
   - Install VS Code extensions (see tech-rules.md)
   - Configure ESLint & Prettier
   - Install Docker (for local PostgreSQL)

3. **Start Development:**
   ```powershell
   npm run dev
   # Visit http://localhost:3000
   ```

4. **Begin Phase 1 Tasks:**
   - See `task.md` for detailed implementation tasks
   - Reference `tech-rules.md` for standards
   - Check `req.md` for requirements

---

## Troubleshooting

### "git is not recognized"
- **Solution:** Restart terminal/PowerShell after installing Git

### "node is not found"
- **Solution:** Restart terminal after installing Node.js

### npm install fails
- **Solution:** Delete `node_modules` and `package-lock.json`, then run `npm install` again

### Port 3000 already in use
- **Solution:** Run on different port: `npm run dev -- -p 3001`

### Database connection error
- **Solution:** Verify DATABASE_URL in .env.local, ensure PostgreSQL is running

---

## Helpful Resources

- **Git Guide:** https://git-scm.com/doc
- **Next.js Docs:** https://nextjs.org/docs
- **React Docs:** https://react.dev
- **TypeScript Handbook:** https://www.typescriptlang.org/docs
- **TailwindCSS:** https://tailwindcss.com/docs
- **Prisma Docs:** https://www.prisma.io/docs
- **PostgreSQL:** https://www.postgresql.org/docs

---

**Date Created:** March 13, 2026  
**Last Updated:** March 13, 2026
