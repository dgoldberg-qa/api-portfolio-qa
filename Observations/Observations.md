## OBS-001

**Observarion:**

API accepts invalid email format during user creation.

**Expected result**:

API validates email format and rejects invalid input.

**Actual result:**

API returns 201 Created and creates a user object.

**Notes:**

JSONPlaceholder is a testing API and does not behave like a real API.


## OBS-002

**Observarion:**

Data changes are not saved.

**Expected result**:

Deleted resource is no longer available.

**Actual result:**

The user remains accessible after deletion.

**Notes:**

JSONPlaceholder is a testing API and does not behave like a real API.


