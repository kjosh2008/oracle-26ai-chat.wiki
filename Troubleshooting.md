# Troubleshooting

## Q: Port 3000 already in use
```bash
# Find and kill process
lsof -i :3000
kill -9 <PID>
```

## Q: API connection error
- Check `NEXT_PUBLIC_API_URL` in `.env`
- Verify backend API is running
- Check CORS settings

## Q: Build fails
```bash
# Clear cache & rebuild
rm -rf .next node_modules
npm install
npm run build
```