# Railway Deployment Fix

## What Was Fixed

Your Railway deployment was failing because:
1. Vite wasn't being installed before the build step
2. The build script didn't install dependencies for all workspaces
3. Railway's NIXPACKS builder wasn't configured to handle the monorepo structure

## Files Updated

### 1. `package.json`
**Changed the build script from:**
```json
"build": "cd client && npm run build"
```

**To:**
```json
"build": "npm install && cd server && npm install && cd ../client && npm install && npm run build"
```

This ensures all dependencies (root, server, and client) are installed before building.

### 2. `railway.json`
**Added explicit build command:**
```json
"build": {
  "builder": "NIXPACKS",
  "buildCommand": "npm run build"
}
```

### 3. `nixpacks.toml` (NEW FILE)
Created a Nixpacks configuration that clearly defines the build phases:
- **Setup**: Use Node.js 20
- **Install**: Install deps for all workspaces
- **Build**: Build the client
- **Start**: Run the server

### 4. `.npmrc` (NEW FILE - rename to remove "project")
Prevents Railway from skipping devDependencies (where Vite lives) and handles peer dependency warnings.

## How to Deploy

### Option 1: Quick Fix (Replace Files)

1. **Replace these files in your repository:**
   - `package.json` (root)
   - `railway.json`

2. **Add these new files:**
   - `nixpacks.toml` (at root)
   - `.npmrc` (at root - rename `project.npmrc` to `.npmrc`)

3. **Commit and push:**
```bash
git add package.json railway.json nixpacks.toml .npmrc
git commit -m "Fix Railway deployment configuration"
git push
```

4. **Railway will automatically detect the changes and redeploy**

### Option 2: Add Environment Variable Only

If you don't want to modify files, add this in Railway:

1. Go to your Railway service
2. Click "Variables"
3. Add: `NPM_CONFIG_PRODUCTION=false`
4. Redeploy

However, the file-based approach (Option 1) is more reliable.

## Verification

After deployment, check the Railway logs. You should see:
```
âœ" Installing root dependencies...
âœ" Installing server dependencies...
âœ" Installing client dependencies...
âœ" Building client with Vite...
âœ" Starting server...
```

## Troubleshooting

### Build still fails?
Check that all package.json files exist:
- `/package.json` (root)
- `/server/package.json`
- `/client/package.json`

### Vite still not found?
Verify `vite` is in `/client/package.json` dependencies:
```json
{
  "dependencies": {
    "vite": "^5.0.0"
  }
}
```

### Database errors?
Your server needs to initialize the SQLite database. Add to your server's startup:
```javascript
// In server.js before app.listen()
await db.init(); // or whatever your init function is called
```

## What This Fixes

âœ… Installs all workspace dependencies before build
âœ… Ensures Vite is available during build
âœ… Handles monorepo structure correctly
âœ… Prevents Railway from skipping devDependencies
âœ… Clear build phases for debugging

## Need Help?

If you still see errors:
1. Check the Railway deployment logs
2. Look for the specific error message
3. Share the full build log for more specific help
