
# Test summary report

## Project information

**Project:** REST API testing with Postman

**API under test:** JSONPlaceholder REST API

**Testing type:** API testing (manual + automated validation)

**Tool:** Postman 

## Test environment

**Tool:** Postman

**Platform:** Windows 11

**API:** JSONPlaceholder REST API

## Scope

API operations:

- GET
- POST
- PUT
- DELETE

Testing included:

- Positive testing
- Negative testing
- Response validation
- Automated Postman tests

## Observations

During testing, the following observations were made:

### OBS-001 - missing input validation during user creation

The API accepts invalid user data, such as an empty name and incorrect email format.

JSONPlaceholder is a mock API designed for testing and does not represent a production environment.

### OBS-002 - data persistence limitations

Changes made using POST, PUT, and DELETE requests are not saved.

JSONPlaceholder is a mock API designed for testing and does not represent a production environment.

## Conclusion

All planned test cases were executed, no critical bugs were identified.

The project demonstrated practical skills in:

- REST API testing
- HTTP methods
- CRUD operations
- Postman
- API response validation
- Test case design


