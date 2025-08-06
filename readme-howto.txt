istep by the step
npm create vite ->create project
//select react with typescript
npm i ->to install node modules
npm run dev ->to start project
//create ui folder under src and move the src base files
npm run build //-> to create output (finished html and javascript)
//change vite.config - create output directory for react build output 
//combine ui with electron as a dev depency
npm install --save-dev electron -> to save electron as depency
//create electron folder and main.js, start mainBrowser if app is ready
//config script package to run electron in the main script
//exclude src/electron in tsconfig (well make our own)
//convert main.js in electron to typescript
//create typescript config in electron folder
//transpile electron script in package.json
//change main entry to generated transpile electron at dist-electron
