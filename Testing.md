## Tests

### Front-end
#### Dependencies
- Jest
- Cypress

#### Coverage 
- Navigation Menu Routing
- Proper New User SignUp
- Proper User Login
- Proper User Logout

#### Run
1. Change the directory to frontend/forum-app : `cd frontend/forum-app`
2. Run `npx cypress open` in shell to open cypress.
3. Locate the simple-reddit-frontend-testing.js in Test Runner.
4. Run the test, visuals will display on the right. 

Cypress allows developers to view each test frame by frame as well as snapshots of the test in process.

### Backend
#### Libraries
- [testify](https://pkg.go.dev/github.com/stretchr/testify)
- [testing](https://pkg.go.dev/testing)
- [net/http](https://pkg.go.dev/net/http)

#### Coverage 
- Signup
- Login
- Posts (Create, Read, Update, Delete)

#### Run
1. Change the directory to backend: `cd backend`
2. Run Tests: `go test -v ./tests`
