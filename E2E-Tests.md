### e2e Tests

For the end-to-end testing of the homework planner, **Playwright** was used. The purpose of these tests was to verify that important parts of the homework planner work correctly. The test follow our Flaky test strategy.

#### API Testing
Playwright tests exist for the get, post and delete endpoints of the homework planning function. These tests send HTTP requests directly to the backend and check whether the server returns the expected status codes and data. For those test a mongoDB test database is used. 
The tests include: 
- creating homework, 
- retrieving homework entries or a specific one by id, 
- handling non existing homework entry
- deleting a homework entry. 

#### Frontend Testing
Playwright was also used to test important elements and navigation on the homepage, the planner page and the create new entry page. These tests open the deployed application in a browser and interact with it in a similar way to a real user. The tests mainly check that buttons are available and clickable, the table headings are displayed, the headings of pages show and that search fields are visible. The frontend tests are executed against the deployed version of the application.

#### Authentication Testing
- UI: login/register controls are visible and usable
- API: register works
- API: login works and returns a token

#### User Journey
E2e test for the most important User Journey:

1. Log in with a test user
2. Navigate to the task creation page
3. Create a new homework task through the UI
4. Verify that the task appears in the planner
5. Delete the created task
6. Verify that the task is removed
7. Unique test data to prevent conflicts with existing tasks.
8. Configured Playwright to start the frontend and backend locally for E2E testing.
9. The local backend runs with NODE_ENV=test and uses the test database, preventing E2E data from being written to production.

#### Test Environment
For the API tests, Playwright is configured to automatically start the backend using: npm run start:test
The test server runs locally on port 5000. 

Start tests: 
```bash
npx playwright test
```
#### Failure Diagnostics
The config is configured to deliver failure diagnostics with: 
```bash
use: { 
screenshot: 'only-on-failure', 
video: 'retain-on-failure', 
trace: 'retain-on-failure', }
```
Failed UI tests can therefore produce:

- A screenshot showing the page at the time of failure
- A .webm video recording of the test
- A Playwright trace for detailed debugging
- Error context containing information about the failure

Playwright traces can be opened with:
```bash
npx playwright show-trace path/to/trace.zip
```
The HTML test report can be opened with:
```bash
npx playwright show-report
```
---
