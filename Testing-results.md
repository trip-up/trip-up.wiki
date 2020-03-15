```markdown
 PASS  __test__/app.test.js
  app
    ✓  responds with 404 on an invalid route (29ms)
    routes
      /signup
        ✓ successfully signs up a new user (33ms)
      /trips
        ✓ creates a new trip with a POST request (7ms)
        ✓ lists all trips with a GET request (13ms)
        ✓ lists one trip when given a trip id at GET request (12ms)
        ✓ allows the trip organizer to delete their trips (4ms)
      /events
        ✓ creates a new event with a post request (7ms)
        ✓ gets events based on a trip_id (5ms)
        ✓ gets a single event based on the event id (7ms)
        ✓ allows the trip organizer to delete an event (16ms)
      /trip_signups
        ✓ allows a user to signup for a specific trip (11ms)
        ✓ allows the organizer of the trip to authorize a user to join their trip (8ms)
      /users
        ✓ Successful updates if requestor is admin (2ms)
        ✓ Successful updates if requestor is user whos record is being updated (2ms)
        /users
          ✓ successfully denies request to get all all users in the database if not an admin (4ms)
          ✓ successfully gets all users from database if the requested is an admin (8ms)
          ✓ Denies request to get one user unless requestor is admin (3ms)
          ✓ Successfuly returns one users if requestor is admin (3ms)
        update /users/:id
          ✓ Denies update if requestor is not an admin or user whos record is being updated (3ms)
        delete /users/:id
          ✓ Denies delete if requestor is not admin or users who's record is being deleted (1ms)
          ✓ Successfully deletes user record if requestor is an admin (2ms)
          ✓ Successfully deletes user record if requestor is the user whos record is being delete (2ms)

Test Suites: 1 passed, 1 total
Tests:       22 passed, 22 total
Snapshots:   0 total
Time:        2.972s, estimated 3s
Ran all test suites.
```