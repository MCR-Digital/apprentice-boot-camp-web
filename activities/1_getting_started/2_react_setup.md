- Use `vite` to create a new  `frontend-dashboard` app:

Open the terminal and make sure you are at the top level of the repo, then run the following command:

```
npm create vite@latest 
```

Choose the following options when prompted
- Project name: frontend-dashboard
- Framework: React
- Variant: JavaScript
- Linter: ESLint
- Add Vite DevTools: Yes
- Install with npm and start now: Yes

This starts the site running (probably on http://localhost:5173) but it will tell you in the terminal

In the frontend-dashboard folder find the `vite-config.js` file and add the server section as highlighted below:
```javascript
import react from '@vitejs/plugin-react'
import { defineConfig } from 'vite'

// https://vite.dev/config/
export default defineConfig({
  devtools: {
    // Remove this `apply` property to enable devtools for build as well
    apply: 'serve',
  },
  server: {  
    host: true,
    port: 8000,  
  },
  plugins: [react()],
})
```
This will make it so that when we do the next part with Docker we will be able to access the service via `Port 8000`.

- Update `docker-compose.yml`. Add a new service after the `app` service:

```yml
frontend-dashboard:
    image: 'node:lts' 
    user: 'node'
    working_dir: /home/node/frontend-dashboard
    environment:
      - NODE_ENV=development
      - CHOKIDAR_USEPOLLING=true
    volumes:
      - ./frontend-dashboard:/home/node/frontend-dashboard
    ports:
      - '8000:8000' # The React App will be available on Port 8000
    command: 'npm run dev'
```
