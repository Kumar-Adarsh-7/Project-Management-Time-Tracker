# Time Tracker API Reference

## Authentication

### Login
**Endpoint:** `POST /login`

**Request:**
```html
<form method="POST" action="/login">
    <input name="username" value="admin">
    <input name="password" value="admin123">
</form>
```

**Response:**
- **Success (302)**: Redirect to dashboard based on role
- **Failure (200)**: Login page with error message

### Logout
**Endpoint:** `GET /logout`

**Response:**
- **Success (302)**: Redirect to login page, session invalidated

---

## Admin Endpoints

### User Management

#### List All Users
**Endpoint:** `GET /admin/user-management?action=list`

**Response:**
- **200**: Displays `admin/user-list.jsp` with all users

#### Get User Edit Form
**Endpoint:** `GET /admin/user-management?action=edit&userId=[ID]`

**Response:**
- **200**: Displays `admin/user-edit.jsp`
- **404**: User not found

#### Create User
**Endpoint:** `POST /admin/user-management`

**Parameters:**
```
action=create
username=new_user
email=user@example.com
password=password123
firstName=John
lastName=Doe
```

**Response:**
- **302**: Redirect to user-list on success
- **200**: Display form with error on failure

#### Update User
**Endpoint:** `POST /admin/user-management`

**Parameters:**
```
action=update
userId=5
email=updated@example.com
firstName=Jane
lastName=Smith
```

**Response:**
- **302**: Redirect to user-list on success
- **200**: Display form with error on failure

#### Delete User
**Endpoint:** `POST /admin/user-management`

**Parameters:**
```
action=delete
userId=5
```

**Response:**
- **302**: Redirect to user-list on success
- **500**: Error page on failure

#### Assign Role
**Endpoint:** `POST /admin/user-management`

**Parameters:**
```
action=assign-role
userId=5
roleId=2
```

**Response:**
- **302**: Redirect to user edit page

#### Remove Role
**Endpoint:** `POST /admin/user-management`

**Parameters:**
```
action=remove-role
userId=5
roleId=2
```

**Response:**
- **302**: Redirect to user edit page

---

### Project Management

#### List All Projects
**Endpoint:** `GET /admin/project-management?action=list`

**Response:**
- **200**: Displays `admin/project-list.jsp` with all projects

#### Get Project Edit Form
**Endpoint:** `GET /admin/project-management?action=edit&projectId=[ID]`

**Response:**
- **200**: Displays `admin/project-edit.jsp`
- **404**: Project not found

#### Create Project
**Endpoint:** `POST /admin/project-management`

**Parameters:**
```
action=create
projectName=New Project
description=Project description
startDate=2024-01-01
endDate=2024-12-31
```

**Response:**
- **302**: Redirect to project-list on success
- **200**: Display form with error on failure

#### Update Project
**Endpoint:** `POST /admin/project-management`

**Parameters:**
```
action=update
projectId=1
projectName=Updated Project
description=Updated description
startDate=2024-01-01
endDate=2024-12-31
status=ACTIVE
```

**Status Options:** `ACTIVE`, `COMPLETED`, `ON_HOLD`, `CANCELLED`

**Response:**
- **302**: Redirect to project-list on success

#### Delete Project
**Endpoint:** `POST /admin/project-management`

**Parameters:**
```
action=delete
projectId=1
```

**Response:**
- **302**: Redirect to project-list on success

---

### Reports

#### View Reports Home
**Endpoint:** `GET /admin/reports`

**Response:**
- **200**: Displays report options

#### Project Time Report
**Endpoint:** `GET /admin/reports?type=project-time&projectId=[ID]`

**Response:**
- **200**: Displays `admin/report-project-time.jsp`

#### Task Time Report
**Endpoint:** `GET /admin/reports?type=task-time&taskId=[ID]`

**Response:**
- **200**: Displays `admin/report-task-time.jsp`

#### User Time Report
**Endpoint:** `GET /admin/reports?type=user-time&userId=[ID]`

**Response:**
- **200**: Displays `admin/report-user-time.jsp`

#### Date Range Report
**Endpoint:** `GET /admin/reports?type=date-range&startDate=YYYY-MM-DD&endDate=YYYY-MM-DD`

**Response:**
- **200**: Displays `admin/report-date-range.jsp`

---

## Project Manager Endpoints

### Task Management

#### List All Tasks
**Endpoint:** `GET /project-manager/task-management?action=list`

**Query Parameters (Optional):**
```
projectId=1  # Filter by project
```

**Response:**
- **200**: Displays `project-manager/task-list.jsp`

#### Get Task Edit Form
**Endpoint:** `GET /project-manager/task-management?action=edit&taskId=[ID]`

**Response:**
- **200**: Displays `project-manager/task-edit.jsp`

#### Create Task
**Endpoint:** `POST /project-manager/task-management`

**Parameters:**
```
action=create
projectId=1
taskTitle=Task Title
description=Task description
deadline=2024-03-31
priority=HIGH
estimatedHours=16
```

**Priority Options:** `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`

**Response:**
- **302**: Redirect to task-list on success

#### Update Task
**Endpoint:** `POST /project-manager/task-management`

**Parameters:**
```
action=update
taskId=1
taskTitle=Updated Title
description=Updated description
deadline=2024-03-31
priority=HIGH
estimatedHours=20
status=IN_PROGRESS
```

**Status Options:** `TODO`, `IN_PROGRESS`, `COMPLETED`, `BLOCKED`

**Response:**
- **302**: Redirect to task-list on success

#### Delete Task
**Endpoint:** `POST /project-manager/task-management`

**Parameters:**
```
action=delete
taskId=1
```

**Response:**
- **302**: Redirect to task-list on success

#### Assign Task
**Endpoint:** `POST /project-manager/task-management`

**Parameters:**
```
action=assign
taskId=1
userId=3
```

**Response:**
- **302**: Redirect to task-list on success

---

### Time Logging

#### View Log Time Form
**Endpoint:** `GET /project-manager/log-time`

**Response:**
- **200**: Displays `project-manager/log-time.jsp`

#### Log Time
**Endpoint:** `POST /project-manager/log-time`

**Parameters:**
```
action=log
taskId=1
hoursSpent=4.5
logDate=2024-01-15
description=Work description
```

**Response:**
- **302**: Redirect to my-logs on success
- **200**: Display form with error on failure

#### View My Logs
**Endpoint:** `GET /project-manager/log-time?action=my-logs`

**Response:**
- **200**: Displays `project-manager/time-logs.jsp`

#### Edit Time Log
**Endpoint:** `GET /project-manager/log-time?action=edit&timeLogId=[ID]`

**Response:**
- **200**: Displays `project-manager/time-log-edit.jsp`

#### Update Time Log
**Endpoint:** `POST /project-manager/log-time`

**Parameters:**
```
action=update
timeLogId=1
hoursSpent=5
description=Updated description
```

**Response:**
- **302**: Redirect to my-logs on success

#### Delete Time Log
**Endpoint:** `POST /project-manager/log-time`

**Parameters:**
```
action=delete
timeLogId=1
```

**Response:**
- **302**: Redirect to my-logs on success

---

## Team Member Endpoints

### Time Logging

#### View Log Time Form
**Endpoint:** `GET /team-member/log-time`

**Response:**
- **200**: Displays `team-member/log-time.jsp` with assigned tasks

#### Log Time
**Endpoint:** `POST /team-member/log-time`

**Parameters:**
```
action=log
taskId=1
hoursSpent=3
logDate=2024-01-15
description=Worked on feature X
```

**Response:**
- **302**: Redirect to my-logs on success
- **200**: Display form with error on failure

#### View My Logs
**Endpoint:** `GET /team-member/log-time?action=my-logs`

**Response:**
- **200**: Displays `team-member/time-logs.jsp`

#### Edit Time Log
**Endpoint:** `GET /team-member/log-time?action=edit&timeLogId=[ID]`

**Response:**
- **200**: Displays `team-member/time-log-edit.jsp`

#### Update Time Log
**Endpoint:** `POST /team-member/log-time`

**Parameters:**
```
action=update
timeLogId=1
hoursSpent=4
description=Corrected hours
```

**Response:**
- **302**: Redirect to my-logs on success

#### Delete Time Log
**Endpoint:** `POST /team-member/log-time`

**Parameters:**
```
action=delete
timeLogId=1
```

**Response:**
- **302**: Redirect to my-logs on success

---

## Dashboards

### Admin Dashboard
**Endpoint:** `GET /admin/dashboard.jsp`

**Displays:**
- User management quick link
- Project setup quick link
- Reports quick link
- System settings quick link

### Project Manager Dashboard
**Endpoint:** `GET /project-manager/dashboard.jsp`

**Displays:**
- Task management quick link
- Time logging quick link
- Reports quick link
- Progress tracking quick link

### Team Member Dashboard
**Endpoint:** `GET /team-member/dashboard.jsp`

**Displays:**
- Log time quick link
- My time logs quick link
- My tasks quick link
- Assigned tasks list

---

## HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK - Request successful |
| 302 | Found - Redirect after successful action |
| 400 | Bad Request - Invalid parameters |
| 404 | Not Found - Resource not found |
| 500 | Server Error - Internal error |

---

## Response Types

### HTML Response
- Renders JSP template with data
- Includes header navigation
- Uses POST for state-changing operations
- Uses GET for data retrieval

### Redirect Response (302)
- After successful POST operation
- Prevents form resubmission
- Redirects to appropriate page

---

## Data Model

### User
```java
userId: int
username: String
email: String
passwordHash: String
firstName: String
lastName: String
isActive: boolean
createdAt: LocalDateTime
updatedAt: LocalDateTime
```

### Project
```java
projectId: int
projectName: String
description: String
startDate: LocalDate
endDate: LocalDate
status: String (ACTIVE|COMPLETED|ON_HOLD|CANCELLED)
createdBy: int
createdAt: LocalDateTime
updatedAt: LocalDateTime
```

### Task
```java
taskId: int
projectId: int
milestoneId: int
taskTitle: String
description: String
assignedTo: int
status: String (TODO|IN_PROGRESS|COMPLETED|BLOCKED)
priority: String (LOW|MEDIUM|HIGH|CRITICAL)
estimatedHours: Double
deadline: LocalDate
createdBy: int
createdAt: LocalDateTime
updatedAt: LocalDateTime
```

### TimeLog
```java
timeLogId: int
taskId: int
userId: int
hoursSpent: Double
logDate: LocalDate
description: String
createdAt: LocalDateTime
updatedAt: LocalDateTime
```

---

## Error Handling

All endpoints return appropriate error messages:

```html
<div class="error-message">
    Failed to create user
</div>
```

Check `logs/timetracker.log` for detailed error information.

---

**Last Updated:** December 2024
**Version:** 1.0

