### Authentication Service 🔑

| | HTTP Method        | Endpoint       |
|---| ------------- |:-------------:| 
|To generate token| POST      | `/api/auth/login` |
|To register a user| POST     | `/api/auth/register/user`   |
|To register an admin| POST | `/api/auth/register/admin`     |
|To change password| PUT| `/api/auth/password`     |

### Enrollment Service 📝

<b>Student</b>

| | HTTP Method        | Endpoint       | Authorization Roles |
|---| ------------- |:-------------:| -------------------|
|Get all list of students| GET      | `/api/students` | Admin |
|Get student by id| GET     | `/api/students/id/{id}`   | All |
|Get student by username| GET | `/api/students/username/{username}`     | All |
|Insert student| POST | `/api/students`     | Admin |
|Update student| PUT | `/api/students/{id}`     | All |
|Delete student| DELETE | `/api/students/{id}`     | Admin |

<b>Course</b>

| | HTTP Method        | Endpoint       | Authorization Roles |
|---| ------------- |:-------------:| -------------------|
|Get all list of courses| GET      | `/api/courses` | All |
|Get course by id| GET     | `/api/courses/{id}`   | All |
|Insert course| POST | `/api/courses`     | Admin |
|Update course| PUT | `/api/courses/{id}`     | Admin |
|Delete course| DELETE | `/api/courses/{id}`     | Admin |

<b>Enrollment</b>

| | HTTP Method        | Endpoint       | Authorization Roles |
|---| ------------- |:-------------:| -------------------|
|Get all list of enrollments| GET      | `/api/enrollments` | Admin |
|Get enrollment by id| GET     | `/api/enrollments/{id}`   | All |
|Insert enrollment| POST | `/api/enrollments`     | All |
|Update enrollment| PUT | `/api/enrollments/{id}`     | Admin |
|Delete enrollment| DELETE | `/api/enrollments/{id}`     | All |

### API Rate Limiting 💯

```
"RateLimitOptions": {
        "EnableRateLimiting": true,
        "Period": "60m",
        "PeriodTimespan": 300,
        "Limit": 100
      }
```
This API is limited to only make `100` request in period time of `60 minutes`, after the limit exceeded user must wait `5 minutes` before make another request. Also, the access token is only valid to an hour, after that user have to generate another access token since I don't provide refresh token function 🐵.

### Example of Request Body 🐕‍🦺

Login or register using `Authentication service`:

```
{
  "username": "yourusername",
  "password": "yOurP@ssword12345"
}
```

By default, ASP Identity requires that passwords contain an uppercase character, lowercase character, a digit, and a non-alphanumeric character. Passwords must be at least six characters long.

---

Insert student using `Enrollment service`:
```
{
  "userName": "preferredanemail@gmail.com",
  "firstName": "Steve",
  "middleName": " ",
  "lastName": "Garrigan",
  "phoneNumber": "12345678910",
  "dob": "1988-08-23"
}
```

Enrollment date will return `thisDate` if you ain't fill one.

---

Insert course using `Enrollment service`:

```
{
  "title": "nameofthecourse",
  "credits": 3
}
```
---

Insert enrollment using `Enrollment service`:

```
{
  "courseId": 2,
  "studentId": 3,
  "grade": "B+"
}
```

Both of `courseId` and `studentId` are foreign key so you can't update both of that values, you can delete that row instead. The only thing you can update from that table is `grade` and HTTP method update authorization roles for this table is set only to `admin`, so student can't change their own grade.

---

Change password using `Authentication service`:

```
{
  "username": "yourusername",
  "currentPassword": "oldPasswordG0eshere",
  "newPassword": "NEWPasswordG0eshere"
}
```

New password has the same rules with the old password: uppercase character, lowercase character, a digit, a non-alphanumeric character, and must be at least six characters long. ✌