## Tests

### Front-end
#### Dependencies
- Jest
- Cypress

#### Coverage 
- Navigation Menu Routing
- Proper User SignUp
- Proper User Login
- Proper User Logout
- Logged Status Profile
- Reddit Logo Home
- Post (Create)

#### Run
1. Change the directory to base: `cd simple-reddit\`
2. Run `npx cypress open` in shell to open cypress.
3. Locate the simple-reddit-frontend-testing.js in Test Runner.
4. Run the test, visuals will display on the right. 

Cypress allows developers to view each test frame by frame as well as snapshots of the test in the process.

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
