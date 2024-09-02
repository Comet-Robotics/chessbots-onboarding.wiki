## Backend
Found in `/src/server`.
The server acts as the backend for the application, facilitating communication between the clients and managing the underlying game engine.

### File Structure:
#### `main.ts`
Launch point for the server. Handles starting the individual services and initialization of various components. 
#### api
An API is basically just an interface between two pieces of code which allows them to communicate with each other.
- `api.ts`: Contains endpoints that handle API requests from the client. It is also what initially receives the websocket messages and passes them off.
- `socket-manager`: Has direct access to the websockets that clients join with.
- `client-manager`: Holds information about, and middlemans all communication from the server to the clients.
- `socket-manager`: Has direct access to the websockets that clients join with.
- `game-manager`: Handles everything about a single game. Stores the board, knows the state, and passes messages to the correct clients.
- `managers`: Exports global variables holding managers that need to be accessed by multiple files.

## Client
Found in `/src/client`.
The client is user-side and handles sending input from the user to the server and updating the board in the browser.

### File Structure:

## Common
Found in `/src/common`.
Holds files that both the client and the server share. Usually they are sending info contained in these between each other.

### File Structure:

## Root
Found in `/`.
These files are setup files and settings for the backbone of running the application.
- `README.md`: This is simply the description page you see when you open the main repo.
- `package.json`: This keeps track of all the dependencies used, and runs the scripts we define (`yarn dev`).
- 'yarn.lock': This is an auto created file. Don't need to touch it.
- `tsconfig.json': This keeps track of all of our Typescript settings. You can allow or deny different ts behaviors in this file.
- `vite.config.ts`: This is for any vite behaviors you want to change. We don't change any.
- `index.html`: This is the home page of the website. Determines the name and icon for the tab. We specify that `main.tsx` will be run (which is the react script that populates the UI elements).
- `.gitignore`: Any paths or files defined in this file won't be tracked by git and committed. (Very useful to avoid needlessly committing hundreds of thousands of lines from the node modules).
#### node_modules
Yarn is basically just an extension of node. NodeJS is the backbone of our server. These node modules are public libraries and dependencies that are used for running our code. They are handled automatically when we run `yarn`.
#### public
This folder just holds the public assets that we use outside of client (Basically just the icon that index.html uses).