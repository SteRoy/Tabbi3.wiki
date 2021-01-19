Open terminal to the root of the Tabbi3 clone

To start React frontend:
```
cd frontend
npm install
npm start
```

To start Express backend:
```
npm install
npm start
```

React requests will be proxied to the Express backend automatically (over port 5000). Production builds use a production build of the frontend (`npm run build`).