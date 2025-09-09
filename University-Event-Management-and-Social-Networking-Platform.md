Great project idea! You're building a **University Event Management and Social Networking Platform**, where **students and organizations** can:

* Create & manage **events**
* Share **blogs**, **videos**, and **photos**
* **Follow each other** (students/orgs)
* **Create/join organizations**
* Manage **organization permissions with departments**
* Book **rooms/buildings** with capacities

---

### ✅ Key Functional Modules to Include

Here's a list of **functionalities** you should support:

---

#### 🔸 **Authentication and User Profiles**

* Login/Register for:

  * Students
  * Organization Admins
  * Department Officers (optional)
* Profile types: `Student`, `Organization`, `Department`
* Profile info: name, email, profile pic, bio, etc.

---

#### 🔸 **Event Management**

* Create/update/delete events
* Event info: title, description, date/time, location (building/room), organizer, tags
* RSVP/Join events
* Event comments/likes

---

#### 🔸 **Blog, Video & Photo Sharing**

* Post:

  * Blog (title, content)
  * Video (title, video file/link)
  * Photo (caption, image)
* Like, comment, share functionality
* Filter by tags/categories

---

#### 🔸 **Followers/Following System**

* Students follow:

  * Other students
  * Organizations
* Organizations follow:

  * Students
  * Other organizations
* Each profile shows:

  * Followers / Following count
  * Posts, Events

---

#### 🔸 **Organization Management**

* Any user can **create an organization**
* Organization needs **approval from a department**
* Organization data:

  * Name, description, logo
  * Members & Officers
  * Posts (blogs/videos/photos)
  * Events
  * Followers

---

#### 🔸 **Departmental Approval**

* Departments manage org requests
* Departmental officer approves/declines new orgs
* Optional notifications system

---

#### 🔸 **Building/Room Booking**

* Manage list of buildings and rooms
* Each room: `room_no`, `capacity`, `building_id`
* Events can be assigned to rooms (check availability)
* Booking validation (no overlap, capacity ok)

---

### 🧩 MySQL Database Schema (Starter Template)

Here’s a normalized schema for your backend in **MySQL**:

---

#### 📌 `users` table

```sql
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    password_hash VARCHAR(255),
    role ENUM('student', 'organization_admin', 'department_officer'),
    profile_picture VARCHAR(255),
    bio TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

#### 📌 `students` table

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    FOREIGN KEY (student_id) REFERENCES users(user_id)
);
```

#### 📌 `departments` table

```sql
CREATE TABLE departments (
    department_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    description TEXT
);
```

#### 📌 `organizations` table

```sql
CREATE TABLE organizations (
    organization_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    description TEXT,
    logo VARCHAR(255),
    created_by INT,
    department_id INT,
    approved BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (created_by) REFERENCES users(user_id),
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```

#### 📌 `organization_members` table

```sql
CREATE TABLE organization_members (
    org_id INT,
    user_id INT,
    role ENUM('member', 'officer') DEFAULT 'member',
    PRIMARY KEY (org_id, user_id),
    FOREIGN KEY (org_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

---

#### 📌 `posts` table

```sql
CREATE TABLE posts (
    post_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    organization_id INT,
    post_type ENUM('blog', 'video', 'photo'),
    content TEXT,
    media_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id)
);
```

---

#### 📌 `followers` table

```sql
CREATE TABLE followers (
    follower_id INT,
    following_id INT,
    PRIMARY KEY (follower_id, following_id),
    FOREIGN KEY (follower_id) REFERENCES users(user_id),
    FOREIGN KEY (following_id) REFERENCES users(user_id)
);
```

---

#### 📌 `events` table

```sql
CREATE TABLE events (
    event_id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(100),
    description TEXT,
    date DATETIME,
    created_by_user INT,
    organization_id INT,
    room_id INT,
    FOREIGN KEY (created_by_user) REFERENCES users(user_id),
    FOREIGN KEY (organization_id) REFERENCES organizations(organization_id),
    FOREIGN KEY (room_id) REFERENCES rooms(room_id)
);
```

---

#### 📌 `event_attendees` table

```sql
CREATE TABLE event_attendees (
    event_id INT,
    user_id INT,
    PRIMARY KEY (event_id, user_id),
    FOREIGN KEY (event_id) REFERENCES events(event_id),
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

---

#### 📌 `buildings` table

```sql
CREATE TABLE buildings (
    building_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);
```

#### 📌 `rooms` table

```sql
CREATE TABLE rooms (
    room_id INT AUTO_INCREMENT PRIMARY KEY,
    building_id INT,
    room_no VARCHAR(50),
    capacity INT,
    FOREIGN KEY (building_id) REFERENCES buildings(building_id)
);
```

---

### ✅ Optional: Comments, Likes, Notifications Tables

Let me know if you'd like help designing:

* `comments`
* `likes`
* `notifications`
* `media library`
* `tags/categories`

---

### 🔧 Tech Stack Suggestions

* **Frontend**: React / Next.js
* **Backend**: Node.js (Express) or Django
* **Database**: MySQL
* **Storage**: AWS S3 or Cloudinary (for images/videos)
* **Authentication**: JWT or Firebase Auth

---

Would you like this schema in a **visual ERD diagram** or **SQL file** to download? Also, I can help you build REST APIs or set up this in Laravel / Django / Express—just tell me your preferred stack.
