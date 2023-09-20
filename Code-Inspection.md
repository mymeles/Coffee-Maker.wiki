## Files to check
* Frontend 
  * createUser.html
  * loginUser.html
* Backend 
  * User.java
  * APIUserController.java
  * APIUserTest.java

## Frontend Review

## loginUser.html

1. Is the code Javadoced with meaningful comments that help the reader understand the method?
   - The code has a few comments, but it is not Javadoced. More comments could be added to improve the readability and understanding of the code.

2. Are the comments up to date with the current implementation of the method?
   - The comments are minimal, but they are up to date with the current implementation.

3. Are there ways to simplify the implementation or reduce redundancy?
   - Custom CSS classes are a bit clunky, you should create new files for them.

4. Is the functionality at the right location in the architecture or should it be moved to a different layer?
   - The functionality is appropriate for a frontend login form.

5. Is there appropriate input validation? (Just b/c the front end has a check for invalid inputs, doesn’t mean there isn’t a way to get invalid input to the backend.)
   - The input validation on the frontend is minimal.

6. Does the implementation meet the requirements?
   - The implementation meets the requirements of a basic login form.

7. Is there missing functionality?
   - No missing functionality is apparent.

8. Are there error paths that aren’t handled?
   - The code handles some error paths, but could be improved by handling specific error cases and providing more detailed error messages.

9. Are the variable names meaningful?
   - Yes, the variables names are meaningful. 

## createUser.html

1. Is the code Javadoced with meaningful comments that help the reader understand the method?
   - The code has a few comments, but it is not Javadoced. 

2. Are the comments up to date with the current implementation of the method?
   - The comments are minimal

3. Are there ways to simplify the implementation or reduce redundancy?
   - See loginUser.html feedback

4. Is the functionality at the right location in the architecture or should it be moved to a different layer?
   - The functionality seems appropriate for a frontend user creation form.

5. Is there appropriate input validation? (Just b/c the front end has a check for invalid inputs, doesn’t mean there isn’t a way to get invalid input to the backend.)
   - The input validation on the frontend is minimal.

6. Does the implementation meet the requirements?
   - The implementation meets the requirements of a basic user creation form.

7. Is there missing functionality?
   - No missing functionality is apparent.

8. Are there error paths that aren’t handled?
   - The code handles some error paths, but could be improved by handling specific error cases and providing more detailed error messages.

9. Are the variable names meaningful?
   - The variable names are mostly meaningful, although some could be more descriptive.


## Backend Review

## Code Review for APIUserController.java

### Is the code Javadoced with meaningful comments that help the reader understand the method?

Yes, the code is well-documented with Javadoc comments for each method. The comments provide a clear and concise explanation of the method's purpose and functionality.

### Are the comments up to date with the current implementation of the method?

Yes, the comments appear to be up to date with the current implementation of each method.

### Are there ways to simplify the implementation or reduce redundancy?

Yes, there are a few ways to simplify the implementation and reduce redundancy:
1. Error handling and response creation can be moved to separate methods to reduce code repetition.
2. The `/users/{username}/{password}/{role}` endpoint should be refactored into a more appropriate endpoint (e.g., `/login`), using a POST request instead of GET, and passing sensitive data like passwords in the request body instead of the URL.

### Is the functionality at the right location in the architecture or should it be moved to a different layer?

The functionality seems to be correctly located in the controller layer.

### Is there appropriate input validation?

The code is missing input validation in several places, which should be added:
1. Validate user input for `createUser`, such as checking for empty fields, password strength, and username constraints.
2. Validate input for `updatePassword`, ensuring the new password meets security requirements.
3. Validate input for the `login` method, like ensuring non-empty username and password fields.

### Does the implementation meet the requirements?

The implementation appears to meet the requirements for the described functionality, but improvements can be made to input validation and error handling.

### Is there missing functionality?

There doesn't seem to be any missing functionality based on the provided code.

### Are there error paths that aren’t handled?

All error paths are handled. 

### Are the variable names meaningful?

Yes, the variable names in the code are meaningful and descriptive.

### APIUserTest.java Review

1. Are the test ids or test methods unique?

Yes, the test methods in the APIUserTest class are unique.

2. Are descriptions, repeatable, specific, and unambiguous?

The test methods are descriptive and specific, but there are no comments explaining the purpose of each test.

3. Are expected results clearly stated?

The expected results are implicitly stated through the use of assertions in each test.

4. Are preconditions defined for each test?

Preconditions are defined for each test through the use of `BeforeEach` annotation and the `setUp()` method.

5. Is the test behavior tied to a requirement?

The test behavior is tied to the functionality of the APIUserController.

6. Does each test accurately verify a specific requirement?

Yes, each test verifies a specific functionality of the APIUserController.

7. Does the test evaluate the right results to know that it passed?

Yes, the tests evaluate the right results through the use of assertions and response status code checks.

8. Do the tests sufficiently cover the requirements? Are more tests needed?

The tests cover the requirements but should probably also look at edge cases. 
