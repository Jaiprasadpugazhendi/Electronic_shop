# Command Reference

Quick reference for all commands used in the Electronic Shop Billing System.

## Development Commands

### Start Development Server
```bash
npm run dev
```
Opens http://localhost:5173 with hot module replacement

### Build for Production
```bash
npm run build
```
Creates optimized production build in `dist/` folder

### Preview Production Build
```bash
npm run preview
```
Serves production build locally for testing

### Type Checking
```bash
npm run typecheck
```
Runs TypeScript compiler without emitting files

### Linting
```bash
npm run lint
```
Runs ESLint to check code quality

---

## Package Management

### Install Dependencies
```bash
npm install
```
Installs all dependencies from package.json

### Install Specific Package
```bash
npm install package-name
npm install --save-dev package-name  # Dev dependency
```

### Update Dependencies
```bash
npm update                    # Update all packages
npm update package-name       # Update specific package
```

### Check for Updates
```bash
npm outdated
```

### Remove Package
```bash
npm uninstall package-name
```

### Clean Install
```bash
rm -rf node_modules package-lock.json
npm install
```

---

## Git Commands

### Initialize Repository
```bash
git init
git add .
git commit -m "Initial commit"
```

### Add Remote
```bash
git remote add origin <repository-url>
```

### Push to Remote
```bash
git push -u origin main
```

### Check Status
```bash
git status
```

### Create Branch
```bash
git checkout -b feature/new-feature
```

### Commit Changes
```bash
git add .
git commit -m "Description of changes"
```

### Pull Latest
```bash
git pull origin main
```

---

## Supabase CLI (Optional)

### Install Supabase CLI
```bash
npm install -g supabase
```

### Login
```bash
supabase login
```

### Link Project
```bash
supabase link --project-ref your-project-ref
```

### Generate Types
```bash
supabase gen types typescript --local > src/lib/database.types.ts
```

### Run Migrations
```bash
supabase db push
```

### Reset Database
```bash
supabase db reset
```

---

## Database Commands (via psql)

### Connect to Database
```bash
psql -h db.xxxxx.supabase.co -U postgres -d postgres
```

### Backup Database
```bash
pg_dump -h db.xxxxx.supabase.co -U postgres -d postgres > backup.sql
```

### Restore Database
```bash
psql -h db.xxxxx.supabase.co -U postgres -d postgres < backup.sql
```

### Run SQL File
```bash
psql -h db.xxxxx.supabase.co -U postgres -d postgres -f sample-data.sql
```

---

## Deployment Commands

### Vercel CLI

#### Install
```bash
npm install -g vercel
```

#### Login
```bash
vercel login
```

#### Deploy
```bash
vercel                    # Preview deployment
vercel --prod             # Production deployment
```

#### Set Environment Variable
```bash
vercel env add VITE_SUPABASE_URL
vercel env add VITE_SUPABASE_ANON_KEY
```

### Netlify CLI

#### Install
```bash
npm install -g netlify-cli
```

#### Login
```bash
netlify login
```

#### Initialize
```bash
netlify init
```

#### Deploy
```bash
netlify deploy            # Preview deployment
netlify deploy --prod     # Production deployment
```

#### Set Environment Variable
```bash
netlify env:set VITE_SUPABASE_URL "your_value"
netlify env:set VITE_SUPABASE_ANON_KEY "your_value"
```

---

## Docker Commands

### Build Image
```bash
docker build -t electroshop .
```

### Run Container
```bash
docker run -p 3000:3000 \
  -e VITE_SUPABASE_URL=your_url \
  -e VITE_SUPABASE_ANON_KEY=your_key \
  electroshop
```

### Docker Compose
```bash
docker-compose up -d      # Start
docker-compose down       # Stop
docker-compose logs       # View logs
```

---

## Node/NPM Commands

### Check Versions
```bash
node --version
npm --version
```

### Clear npm Cache
```bash
npm cache clean --force
```

### List Installed Packages
```bash
npm list --depth=0        # Top-level only
npm list                  # All packages
```

### Check Package Info
```bash
npm info package-name
npm view package-name versions  # Available versions
```

### Audit Dependencies
```bash
npm audit                 # Check vulnerabilities
npm audit fix            # Auto-fix issues
```

---

## System Commands

### Check Port Usage
```bash
# Linux/Mac
lsof -i :5173

# Windows
netstat -ano | findstr :5173
```

### Kill Process on Port
```bash
# Linux/Mac
kill -9 $(lsof -t -i:5173)

# Windows
taskkill /PID <PID> /F
```

### Clear Terminal
```bash
clear      # Linux/Mac
cls        # Windows
```

---

## File Operations

### Create Directory
```bash
mkdir directory-name
mkdir -p parent/child/grandchild  # Create nested directories
```

### Copy Files
```bash
cp source destination
cp -r source-dir destination-dir  # Recursive copy
```

### Move/Rename Files
```bash
mv old-name new-name
mv file.txt /path/to/destination/
```

### Delete Files
```bash
rm file.txt
rm -r directory/         # Recursive delete
rm -rf directory/        # Force recursive delete
```

### View File Contents
```bash
cat file.txt             # Display entire file
head -n 20 file.txt      # First 20 lines
tail -n 20 file.txt      # Last 20 lines
less file.txt            # Paginated view
```

### Find Files
```bash
find . -name "*.tsx"
find . -type f -name "package.json"
```

---

## Environment Management

### View Environment Variables
```bash
printenv                 # All variables
echo $VITE_SUPABASE_URL  # Specific variable
```

### Set Environment Variable
```bash
# Linux/Mac
export VITE_SUPABASE_URL="your_value"

# Windows
set VITE_SUPABASE_URL=your_value
```

### Load from .env
```bash
# Automatically loaded by Vite
# No command needed
```

---

## Troubleshooting Commands

### Clear Build Cache
```bash
rm -rf dist
npm run build
```

### Reinstall Dependencies
```bash
rm -rf node_modules package-lock.json
npm install
```

### Check for Errors
```bash
npm run typecheck        # TypeScript errors
npm run lint             # Code quality issues
```

### View Logs
```bash
npm run dev -- --debug   # Vite debug mode
```

---

## Performance Commands

### Analyze Bundle Size
```bash
npm run build -- --report
```

### Measure Build Time
```bash
time npm run build
```

### Check Package Size
```bash
npm install -g cost-of-modules
cost-of-modules
```

---

## Testing Commands (Future)

### Run Tests
```bash
npm test                 # Run all tests
npm test -- --watch      # Watch mode
npm test -- --coverage   # With coverage
```

### Run Specific Test
```bash
npm test -- ProductService
```

---

## Utility Commands

### Format JSON
```bash
cat package.json | python -m json.tool
```

### Count Lines of Code
```bash
find src -name "*.tsx" -o -name "*.ts" | xargs wc -l
```

### Search in Files
```bash
grep -r "searchterm" src/
```

### Replace in Files
```bash
sed -i 's/old/new/g' file.txt
```

---

## Quick Workflows

### Fresh Start
```bash
git pull
rm -rf node_modules package-lock.json
npm install
npm run dev
```

### Before Commit
```bash
npm run typecheck
npm run lint
npm run build
git add .
git commit -m "Your message"
git push
```

### Deploy to Production
```bash
npm run build
npm run preview          # Test locally
git push                 # Auto-deploys on Vercel/Netlify
```

### Update Project
```bash
git pull
npm install
npm run dev
```

---

## Keyboard Shortcuts

### Terminal
- `Ctrl+C` - Stop running process
- `Ctrl+Z` - Suspend process
- `Ctrl+D` - Exit terminal
- `Ctrl+L` - Clear screen
- `Ctrl+R` - Search command history
- `↑` / `↓` - Navigate command history

### Browser Dev Tools
- `F12` - Open dev tools
- `Ctrl+Shift+I` - Open inspector
- `Ctrl+Shift+J` - Open console
- `Ctrl+Shift+C` - Element selector
- `Ctrl+Shift+R` - Hard refresh
- `F5` - Refresh page

---

## Common Command Combinations

### Development Workflow
```bash
npm install && npm run dev
```

### Build and Preview
```bash
npm run build && npm run preview
```

### Clean and Build
```bash
rm -rf dist node_modules && npm install && npm run build
```

### Commit and Push
```bash
git add . && git commit -m "message" && git push
```

---

## Emergency Commands

### Kill All Node Processes
```bash
# Linux/Mac
killall node

# Windows
taskkill /F /IM node.exe
```

### Fix npm Permissions (Mac/Linux)
```bash
sudo chown -R $USER:$GROUP ~/.npm
```

### Reset Git
```bash
git reset --hard HEAD    # Discard all changes
git clean -fd            # Remove untracked files
```

### Rollback Deployment (Vercel)
```bash
vercel rollback
```

---

## Documentation Commands

### Generate JSDoc
```bash
npm install -g jsdoc
jsdoc src -r -d docs
```

### Start Local Docs Server
```bash
python -m http.server 8000
# or
npx serve .
```

---

## Package Scripts (from package.json)

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "typecheck": "tsc --noEmit -p tsconfig.app.json"
  }
}
```

---

## Helpful Aliases (Optional)

Add to `.bashrc` or `.zshrc`:

```bash
alias dev="npm run dev"
alias build="npm run build"
alias lint="npm run lint"
alias typecheck="npm run typecheck"
alias fresh="rm -rf node_modules package-lock.json && npm install"
```

Then reload:
```bash
source ~/.bashrc    # or ~/.zshrc
```

---

## Quick Reference Card

| Task | Command |
|------|---------|
| Install | `npm install` |
| Start dev | `npm run dev` |
| Build | `npm run build` |
| Test build | `npm run preview` |
| Check types | `npm run typecheck` |
| Lint | `npm run lint` |
| Deploy | `git push` (auto-deploy) |

---

**Remember**: Always run commands from the project root directory!

For more help, see [README.md](./README.md) or [QUICKSTART.md](./QUICKSTART.md)
