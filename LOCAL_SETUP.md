# Local HTTPS Testing Setup

## Quick Setup for localhost:8080

### Option 1: Using http-server with SSL
```bash
# Install http-server globally
npm install -g http-server

# Generate self-signed certificates (first time only)
npx mkcert -install
npx mkcert localhost

# Start HTTPS server on port 8080
http-server -p 8080 -S -C localhost.pem -K localhost-key.pem
```

### Option 2: Using Python (if you have Python installed)
```bash
# Generate self-signed cert first
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# Start HTTPS server
python -m http.server 8080 --bind localhost --ssl
```

### Option 3: Using Node.js Express
Create a simple `server.js`:
```javascript
const express = require('express');
const https = require('https');
const fs = require('fs');
const path = require('path');

const app = express();
app.use(express.static(__dirname));

const options = {
  key: fs.readFileSync('localhost-key.pem'),
  cert: fs.readFileSync('localhost.pem')
};

https.createServer(options, app).listen(8080, () => {
  console.log('HTTPS Server running on https://localhost:8080');
});
```

## Testing
1. Start your HTTPS server on port 8080
2. Visit https://localhost:8080/panel.html to test the panel
3. Visit https://localhost:8080/config.html to test the config
4. Upload manifest.json to Twitch Developer Console for testing

## Notes
- Browsers will show security warnings for self-signed certificates - click "Advanced" and "Proceed to localhost"
- Make sure to use HTTPS (not HTTP) as Twitch requires secure connections