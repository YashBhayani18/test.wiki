<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the SQL statement to create a <code inline="">UserType</code> table that includes the fields you requested, suitable for managing different types of users such as Students, Staff, Admins, and Event Management Department.</p>
<pre><code class="language-sql">CREATE TABLE UserType (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    Code VARCHAR(50) NOT NULL,
    Name VARCHAR(100) NOT NULL,
    IsDeleted BOOLEAN DEFAULT FALSE,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
</code></pre>
<h3>🔍 Field Descriptions:</h3>

Column | Type | Description
-- | -- | --
ID | INT | Unique identifier, auto-incremented.
Code | VARCHAR(50) | A short code for the user type (e.g., STU, STAFF, ADMIN, EVT).
Name | VARCHAR(100) | Full name of the user type.
IsDeleted | BOOLEAN | Logical delete flag (default is FALSE).
CreatedByDate | DATETIME | Date and time when the record was created.
UpdatedByDate | DATETIME | Date and time when the record was last updated. Auto-updates on change.


<hr>
<p>Let me know if you want to add foreign keys, auditing fields like <code inline="">CreatedBy</code>, <code inline="">UpdatedBy</code>, or integrate it into a larger schema.</p></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is the SQL statement to create the <code inline="">User</code> table based on your specifications, including a foreign key reference to <code inline="">UserType</code> (using <code inline="">UTID</code>):</p>
<pre><code class="language-sql">CREATE TABLE User (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    UTID INT NOT NULL, -- UserType ID (foreign key)
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100),
    SurName VARCHAR(100),
    MobileNumber VARCHAR(20),
    Email VARCHAR(100) UNIQUE,
    Password VARCHAR(255) NOT NULL,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT FK_User_UserType FOREIGN KEY (UTID) REFERENCES UserType(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions:</h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key, auto-incremented
UTID | INT | Foreign key to UserType(ID)
FirstName | VARCHAR(100) | Required
LastName | VARCHAR(100) | Optional
SurName | VARCHAR(100) | Optional
MobileNumber | VARCHAR(20) | Optional
Email | VARCHAR(100) | Optional but unique
Password | VARCHAR(255) | Required (should be hashed in production)
CreatedByDate | DATETIME | Auto-filled on insert
UpdatedByDate | DATETIME | Auto-updated on any update


<hr>
<p>Let me know if you want:</p>
<ul>
<li>
<p>Soft delete (<code inline="">IsDeleted</code>)</p>
</li>
<li>
<p>Audit fields like <code inline="">CreatedBy</code>, <code inline="">UpdatedBy</code></p>
</li>
<li>
<p>Indexes for performance</p>
</li>
<li>
<p>Email/Mobile uniqueness enforcement across system</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the SQL to create a <code inline="">StatusType</code> table with the fields you specified, including references for <code inline="">CreatedByID</code> and <code inline="">UpdatedByID</code> to the <code inline="">User</code> table.</p>
<pre><code class="language-sql">CREATE TABLE StatusType (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    Code VARCHAR(50) NOT NULL,
    Name VARCHAR(100) NOT NULL,
    IsDeleted BOOLEAN DEFAULT FALSE,
    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    CONSTRAINT FK_StatusType_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_StatusType_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions:</h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
Code | VARCHAR(50) | Short identifier for the status (e.g., ACT, INACT)
Name | VARCHAR(100) | Full name of the status (e.g., Active, Inactive)
IsDeleted | BOOLEAN | Logical delete flag
CreatedByID | INT | FK to User(ID) who created the record
UpdatedByID | INT | FK to User(ID) who last updated the record
CreatedByDate | DATETIME | Auto-filled on insert
UpdatedByDate | DATETIME | Auto-updated on change


<hr>
<p>Let me know if:</p>
<ul>
<li>
<p>You want to seed this table with default status values (like Active, Inactive, Pending, etc.)</p>
</li>
<li>
<p>You need cascading rules (<code inline="">ON DELETE</code>, <code inline="">ON UPDATE</code>) for the foreign keys</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>


Here's the SQL to create the `Status` table with the structure you specified, including the foreign key (`STID`) to the `StatusType` table and creator/updater references to the `User` table.

---

### ✅ SQL: Create `Status` Table

```sql
CREATE TABLE Status (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    STID INT NOT NULL,  -- FK to StatusType
    Code VARCHAR(50) NOT NULL,
    Name VARCHAR(100) NOT NULL,
    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Key Constraints
    CONSTRAINT FK_Status_StatusType FOREIGN KEY (STID) REFERENCES StatusType(ID),
    CONSTRAINT FK_Status_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Status_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
```

---

### 🔍 Field Descriptions

| Column          | Type           | Description |
|-----------------|----------------|-------------|
| `ID`            | `INT`          | Primary key |
| `STID`          | `INT`          | FK to `StatusType(ID)` |
| `Code`          | `VARCHAR(50)`  | Unique status code (e.g., `ACT`, `PND`) |
| `Name`          | `VARCHAR(100)` | Status name (e.g., `Active`, `Pending`) |
| `CreatedByID`   | `INT`          | FK to `User(ID)` |
| `UpdatedByID`   | `INT`          | FK to `User(ID)` |
| `CreatedByDate` | `DATETIME`     | Auto-generated on insert |
| `UpdatedByDate` | `DATETIME`     | Auto-updated on update |
| `IsDeleted`     | `BOOLEAN`      | Logical delete flag (default `FALSE`) |

---

Let me know if you’d like:
- Unique constraint on `Code`
- Default values for specific status types
- Cascading behavior on delete/update for the foreign keys


Got it! You're asking to:

1. **Add these common fields** to **each table**:

   ```sql
   CreatedByID INT,
   UpdatedByID INT,
   CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
   UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
   IsDeleted BOOLEAN DEFAULT FALSE
   ```
2. Ensure that **`Code` is unique** in each table.
3. Add appropriate **foreign key constraints** for `CreatedByID` and `UpdatedByID` referencing the `User` table.

---

### ✅ Updated Table Definitions

#### 1. `UserType` Table

```sql
CREATE TABLE UserType (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    Code VARCHAR(50) NOT NULL UNIQUE,
    Name VARCHAR(100) NOT NULL,

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    CONSTRAINT FK_UserType_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_UserType_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
```

---

#### 2. `User` Table

```sql
CREATE TABLE User (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    UTID INT NOT NULL,  -- FK to UserType
    FirstName VARCHAR(100) NOT NULL,
    LastName VARCHAR(100),
    SurName VARCHAR(100),
    MobileNumber VARCHAR(20),
    Email VARCHAR(100) UNIQUE,
    Password VARCHAR(255) NOT NULL,

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    CONSTRAINT FK_User_UserType FOREIGN KEY (UTID) REFERENCES UserType(ID),
    CONSTRAINT FK_User_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_User_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
```

---

#### 3. `StatusType` Table

```sql
CREATE TABLE StatusType (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    Code VARCHAR(50) NOT NULL UNIQUE,
    Name VARCHAR(100) NOT NULL,

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    CONSTRAINT FK_StatusType_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_StatusType_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
```

---

#### 4. `Status` Table

```sql
CREATE TABLE Status (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    STID INT NOT NULL,  -- FK to StatusType
    Code VARCHAR(50) NOT NULL UNIQUE,
    Name VARCHAR(100) NOT NULL,

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    CONSTRAINT FK_Status_StatusType FOREIGN KEY (STID) REFERENCES StatusType(ID),
    CONSTRAINT FK_Status_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Status_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
```

---

### ✅ Summary of Changes:

* `Code` is now `UNIQUE` in all applicable tables.
* Added: `CreatedByID`, `UpdatedByID`, `CreatedByDate`, `UpdatedByDate`, `IsDeleted`
* Set up foreign key relationships to `User(ID)` for auditing fields.

Let me know if you want:

* Cascade rules (`ON DELETE SET NULL`, etc.)
* Separate audit table instead
* Triggers for soft deletes or versioning



<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the SQL to create the <code inline="">UserInfo</code> table with the structure and foreign key relationships you specified:</p>
<hr>
<h3>✅ <code inline="">UserInfo</code> Table</h3>
<pre><code class="language-sql">CREATE TABLE UserInfo (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    UID INT NOT NULL,                        -- FK to User
    BIO TEXT,                                -- Optional user bio
    StudentType INT,                         -- FK to StatusType (e.g., Full-Time, Part-Time)
    Majors INT,                              -- FK to Status (e.g., Computer Science, Business)
    Gender VARCHAR(20),                      -- e.g., Male, Female, Non-Binary, etc.

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Key Constraints
    CONSTRAINT FK_UserInfo_User FOREIGN KEY (UID) REFERENCES User(ID),
    CONSTRAINT FK_UserInfo_StudentType FOREIGN KEY (StudentType) REFERENCES StatusType(ID),
    CONSTRAINT FK_UserInfo_Majors FOREIGN KEY (Majors) REFERENCES Status(ID),
    CONSTRAINT FK_UserInfo_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_UserInfo_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions</h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
UID | INT | Foreign key to User(ID)
BIO | TEXT | Optional bio or profile description
StudentType | INT | FK to StatusType(ID) (e.g., Full-Time, Part-Time)
Majors | INT | FK to Status(ID) (e.g., Computer Science)
Gender | VARCHAR(20) | e.g., Male, Female, Other
CreatedByID | INT | FK to User(ID)
UpdatedByID | INT | FK to User(ID)
CreatedByDate | DATETIME | Auto-generated on insert
UpdatedByDate | DATETIME | Auto-updated on change
IsDeleted | BOOLEAN | Logical deletion flag


<hr>
<p>Let me know if you want to:</p>
<ul>
<li>
<p>Restrict values in <code inline="">Gender</code> to a specific set using <code inline="">ENUM</code></p>
</li>
<li>
<p>Add uniqueness constraints (e.g., one <code inline="">UserInfo</code> per <code inline="">User</code>)</p>
</li>
<li>
<p>Add fields like Date of Birth, Address, etc.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Thanks for clarifying! Since <code inline="">StudentType</code> refers to values like <strong>"MS"</strong> or <strong>"Bachelors"</strong>, here's how to handle that cleanly and consistently:</p>
<hr>
<h3>✅ Recommendation:</h3>
<p>Store <code inline="">StudentType</code> values in the <strong><code inline="">StatusType</code></strong> table and reference them via a foreign key in <code inline="">UserInfo.StudentType</code>.</p>
<p>This means your <code inline="">StatusType</code> table will include rows like:</p>

ID | Code | Name
-- | -- | --
1 | MS | Master's
2 | BACH | Bachelor's


<p>These rows define the types of students. Then, <code inline="">UserInfo.StudentType</code> will reference one of these.</p>
<hr>
<h3>✅ Updated <code inline="">UserInfo</code> Table</h3>
<pre><code class="language-sql">CREATE TABLE UserInfo (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    UID INT NOT NULL,                        -- FK to User
    BIO TEXT,
    StudentType INT,                         -- FK to StatusType (e.g., MS, Bachelors)
    Majors INT,                              -- FK to Status (e.g., CS, Business)
    Gender VARCHAR(20),

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Key Constraints
    CONSTRAINT FK_UserInfo_User FOREIGN KEY (UID) REFERENCES User(ID),
    CONSTRAINT FK_UserInfo_StudentType FOREIGN KEY (StudentType) REFERENCES StatusType(ID),
    CONSTRAINT FK_UserInfo_Majors FOREIGN KEY (Majors) REFERENCES Status(ID),
    CONSTRAINT FK_UserInfo_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_UserInfo_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>Optional: Seed <code inline="">StatusType</code> Table with Student Types</h3>
<pre><code class="language-sql">INSERT INTO StatusType (Code, Name, CreatedByID)
VALUES 
  ('BACH', 'Bachelors', 1),
  ('MS', 'Masters', 1);
</code></pre>
<blockquote>
<p>Replace <code inline="">1</code> in <code inline="">CreatedByID</code> with the ID of the user creating the record.</p>
</blockquote>
<hr>
<p>Let me know if you want to:</p>
<ul>
<li>
<p>Replace <code inline="">VARCHAR</code> for <code inline="">Gender</code> with <code inline="">ENUM</code></p>
</li>
<li>
<p>Use a separate <code inline="">StudentType</code> table instead of <code inline="">StatusType</code></p>
</li>
<li>
<p>Add constraints to prevent duplicate <code inline="">UserInfo</code> per user</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here is the SQL statement to create the <code inline="">Organization</code> table with the structure and constraints you specified:</p>
<hr>
<h3>✅ <code inline="">Organization</code> Table Definition</h3>
<pre><code class="language-sql">CREATE TABLE Organization (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    Name VARCHAR(100) NOT NULL,
    Code VARCHAR(50) NOT NULL UNIQUE,
    OrganizationUserName VARCHAR(100) NOT NULL UNIQUE,
    OrganizationName VARCHAR(150) NOT NULL,
    IsApproved BOOLEAN DEFAULT FALSE,
    IsDeleted BOOLEAN DEFAULT FALSE,
    AddproverByID INT,               -- FK to User who approved
    OrganizationType INT,            -- FK to Status (e.g., NGO, University, Company)

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

    -- Foreign Keys
    CONSTRAINT FK_Organization_Approver FOREIGN KEY (AddproverByID) REFERENCES User(ID),
    CONSTRAINT FK_Organization_Type FOREIGN KEY (OrganizationType) REFERENCES Status(ID),
    CONSTRAINT FK_Organization_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Organization_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Breakdown</h3>

Field | Type | Notes
-- | -- | --
ID | INT | Primary Key
Name | VARCHAR(100) | General name or alias
Code | VARCHAR(50) | Must be unique (short code)
OrganizationUserName | VARCHAR(100) | Unique identifier or username
OrganizationName | VARCHAR(150) | Full name of the organization
IsApproved | BOOLEAN | Indicates if approved
IsDeleted | BOOLEAN | Soft-delete flag
AddproverByID | INT | FK to User(ID) who approved
OrganizationType | INT | FK to Status(ID) (e.g., NGO, Corp)
CreatedByID | INT | FK to User(ID) who created it
UpdatedByID | INT | FK to User(ID) who last updated it
CreatedByDate | DATETIME | Auto-filled on insert
UpdatedByDate | DATETIME | Auto-updated on update


<hr>
<p>Let me know if you'd like:</p>
<ul>
<li>
<p>To seed default organization types (e.g., University, Government, NGO)</p>
</li>
<li>
<p>To add approval date field</p>
</li>
<li>
<p>To enforce approval before access (via a status system)</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the SQL statement to create the <strong><code inline="">OrganizationInfo</code></strong> table with the fields and foreign key relationships you specified:</p>
<hr>
<h3>✅ <code inline="">OrganizationInfo</code> Table Definition</h3>
<pre><code class="language-sql">CREATE TABLE OrganizationInfo (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    OID INT NOT NULL,        -- FK to Organization(ID)
    UID INT NOT NULL,        -- FK to User(ID)
    Role INT NOT NULL,       -- FK to Status(ID), e.g., Admin, Member, Coordinator

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_OrgInfo_Organization FOREIGN KEY (OID) REFERENCES Organization(ID),
    CONSTRAINT FK_OrgInfo_User FOREIGN KEY (UID) REFERENCES User(ID),
    CONSTRAINT FK_OrgInfo_Role FOREIGN KEY (Role) REFERENCES Status(ID),
    CONSTRAINT FK_OrgInfo_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_OrgInfo_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions</h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
OID | INT | Organization ID (FK to Organization)
UID | INT | User ID (FK to User)
Role | INT | Role/status (FK to Status, e.g., ORG_ADMIN, ORG_MEMBER)
CreatedByID | INT | Who created this mapping
UpdatedByID | INT | Who last updated this mapping
CreatedByDate | DATETIME | Created timestamp
UpdatedByDate | DATETIME | Updated timestamp
IsDeleted | BOOLEAN | Soft delete flag


<hr>
<h3>Optional Enhancements</h3>
<ul>
<li>
<p>Add <strong>UNIQUE(OID, UID)</strong> to prevent duplicate org-user mappings.</p>
</li>
<li>
<p>Seed <code inline="">Status</code> table with roles like:</p>
<pre><code class="language-sql">INSERT INTO Status (STID, Code, Name, CreatedByID)
VALUES 
  (1, 'ORG_ADMIN', 'Organization Admin', 1),
  (1, 'ORG_MEMBER', 'Organization Member', 1);
</code></pre>
</li>
</ul>
<p>Let me know if you want to enforce only one admin per organization, or add approval logic.</p></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the SQL to create the <strong><code inline="">Building</code></strong> table with the fields you specified:</p>
<hr>
<h3>✅ <code inline="">Building</code> Table Definition</h3>
<pre><code class="language-sql">CREATE TABLE Building (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    Code VARCHAR(50) NOT NULL UNIQUE,
    BuildingName VARCHAR(100) NOT NULL,
    Location VARCHAR(255),

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_Building_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Building_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions</h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
Code | VARCHAR(50) | Unique identifier for the building (e.g., BLD-A)
BuildingName | VARCHAR(100) | Full name of the building
Location | VARCHAR(255) | Address or area description
CreatedByID | INT | FK to User(ID)
UpdatedByID | INT | FK to User(ID)
CreatedByDate | DATETIME | Timestamp of creation
UpdatedByDate | DATETIME | Timestamp of last update
IsDeleted | BOOLEAN | Soft-delete flag


<hr>
<p>Let me know if:</p>
<ul>
<li>
<p>You want to relate this to <code inline="">Organization</code> (e.g. each building belongs to an org)</p>
</li>
<li>
<p>Add floor/room-level structure later</p>
</li>
<li>
<p>Enforce unique <code inline="">BuildingName</code> as well</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the SQL to create the <strong><code inline="">Rooms</code></strong> table with all the fields and foreign key constraints you requested:</p>
<hr>
<h3>✅ <code inline="">Rooms</code> Table Definition</h3>
<pre><code class="language-sql">CREATE TABLE Rooms (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    BID INT NOT NULL,                     -- FK to Building(ID)
    Code VARCHAR(50) NOT NULL UNIQUE,     -- Unique room code (e.g., RM101)
    RoomName VARCHAR(100) NOT NULL,       -- Name or label of the room
    Capacity INT,                         -- Number of people the room can hold
    Image VARCHAR(255),                   -- Path or URL to image of the room

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_Rooms_Building FOREIGN KEY (BID) REFERENCES Building(ID),
    CONSTRAINT FK_Rooms_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Rooms_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions</h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
BID | INT | Foreign key to Building(ID)
Code | VARCHAR(50) | Unique code for the room (e.g., RM-101)
RoomName | VARCHAR(100) | Room's name or number
Capacity | INT | Seating/occupancy capacity
Image | VARCHAR(255) | URL or file path to room image
CreatedByID | INT | FK to user who created the entry
UpdatedByID | INT | FK to user who updated the entry
CreatedByDate | DATETIME | Timestamp of creation
UpdatedByDate | DATETIME | Timestamp of last update
IsDeleted | BOOLEAN | Soft delete flag


<hr>
<p>Let me know if you’d like to:</p>
<ul>
<li>
<p>Add booking availability status or schedule table</p>
</li>
<li>
<p>Link this to room types (e.g., Lab, Lecture Hall, Office)</p>
</li>
<li>
<p>Store multiple images using a separate <code inline="">RoomImages</code> table</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the SQL definition for the <strong><code inline="">EventsAndActivities</code></strong> table, including all the fields and foreign key relationships you requested:</p>
<hr>
<h3>✅ <code inline="">EventsAndActivities</code> Table Definition</h3>
<pre><code class="language-sql">CREATE TABLE EventsAndActivities (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    EventActivityName VARCHAR(150) NOT NULL,     -- Name of the event/activity
    BuildingID INT NOT NULL,                     -- FK to Building(ID)
    RoomID INT NOT NULL,                         -- FK to Rooms(ID)
    StartingTime DATETIME NOT NULL,              -- Event start time
    EndingTime DATETIME NOT NULL,                -- Event end time
    Capacity INT,                                -- Max number of participants
    AddproverByID INT,                           -- FK to User(ID)
    UploadDocument VARCHAR(255),                 -- Path or URL to uploaded document (PDF, DOCX)
    Overview TEXT,                               -- Description or summary
    EstimatedCostAverage DECIMAL(10, 2),         -- Estimated cost

    EventActivityStatusType INT,                 -- FK to Status (e.g., Public, Private)
    EventActivityType INT,                       -- FK to Status (e.g., Sport, Coding)

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_EAA_Building FOREIGN KEY (BuildingID) REFERENCES Building(ID),
    CONSTRAINT FK_EAA_Room FOREIGN KEY (RoomID) REFERENCES Rooms(ID),
    CONSTRAINT FK_EAA_Approver FOREIGN KEY (AddproverByID) REFERENCES User(ID),
    CONSTRAINT FK_EAA_StatusType FOREIGN KEY (EventActivityStatusType) REFERENCES Status(ID),
    CONSTRAINT FK_EAA_Type FOREIGN KEY (EventActivityType) REFERENCES Status(ID),
    CONSTRAINT FK_EAA_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_EAA_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions</h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
EventActivityName | VARCHAR(150) | Name/title of the event or activity
BuildingID | INT | Location: FK to Building(ID)
RoomID | INT | Specific room: FK to Rooms(ID)
StartingTime | DATETIME | Event start
EndingTime | DATETIME | Event end
Capacity | INT | Number of allowed attendees
AddproverByID | INT | FK to User(ID) who approved
UploadDocument | VARCHAR(255) | File path or URL to uploaded doc (PDF/DOCX)
Overview | TEXT | Description/summary
EstimatedCostAverage | DECIMAL(10,2) | Estimated cost (optional)
EventActivityStatusType | INT | FK to Status(ID) (e.g., Public/Private)
EventActivityType | INT | FK to Status(ID) (e.g., Sport, Coding)
CreatedByID | INT | FK to creator
UpdatedByID | INT | FK to last updater
CreatedByDate | DATETIME | Auto timestamp
UpdatedByDate | DATETIME | Auto update timestamp
IsDeleted | BOOLEAN | Soft delete flag


<hr>
<h3>✅ Example Status Values (to seed <code inline="">Status</code> table)</h3>
<p>You might define the following <code inline="">Status</code> records for event types and statuses:</p>
<pre><code class="language-sql">-- StatusType: Event Activity Type (e.g., Coding, Sports)
INSERT INTO Status (STID, Code, Name, CreatedByID)
VALUES
  (1, 'SPORT', 'Sport', 1),
  (1, 'CODE', 'Coding', 1);

-- StatusType: Event Activity Status (e.g., Public, Private)
INSERT INTO Status (STID, Code, Name, CreatedByID)
VALUES
  (2, 'PUBLIC', 'Public', 1),
  (2, 'PRIVATE', 'Private', 1);
</code></pre>
<hr>
<p>Let me know if you want:</p>
<ul>
<li>
<p>A separate table for uploaded documents</p>
</li>
<li>
<p>Recurring events support (e.g., weekly)</p>
</li>
<li>
<p>Booking limits or registration features</p>
</li>
</ul>
<p>Ready for the next table if you are!</p></body></html><!--EndFragment-->
</body>
</html>

Thanks! Based on your clarified structure, here is the updated SQL for the **`OrganizationInfo`** table.

You want:

* `ID`
* `UID` – FK to `User`
* `StatusID` – FK to `Status`, representing roles like Admin, Member, Coordinator, Student

---

### ✅ `OrganizationInfo` Table Definition (Updated)

```sql
CREATE TABLE OrganizationInfo (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    UID INT NOT NULL,            -- FK to User(ID)
    StatusID INT NOT NULL,       -- FK to Status(ID) - Role within the organization

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_OrgInfo_User FOREIGN KEY (UID) REFERENCES User(ID),
    CONSTRAINT FK_OrgInfo_Status FOREIGN KEY (StatusID) REFERENCES Status(ID),
    CONSTRAINT FK_OrgInfo_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_OrgInfo_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
```

---

### ✅ Notes:

* You can define roles in the `Status` table like:

```sql
INSERT INTO Status (STID, Code, Name, CreatedByID)
VALUES
  (3, 'ADMIN', 'Admin', 1),
  (3, 'MEMBER', 'Member', 1),
  (3, 'COORDINATOR', 'Coordinator', 1),
  (3, 'STUDENT', 'Student', 1);
```

> Where `STID = 3` refers to a `StatusType` like **"Organization Role"**.

---

Let me know if:

* You want to also link this to the `Organization` table (via `OID`)
* You want to ensure a user only has one role per organization
* You want to rename `StatusID` to something like `RoleID` for clarity


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely! Here's the <strong>🔍 Field Descriptions</strong> for your updated <strong><code inline="">OrganizationInfo</code></strong> table, as requested:</p>
<hr>
<h3>🔍 Field Descriptions — <code inline="">OrganizationInfo</code></h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key (auto-incremented unique identifier for each organization info record)
UID | INT | Foreign Key to User(ID) — the user this record is linked to
StatusID | INT | Foreign Key to Status(ID) — defines the user's role within the organization (e.g., Admin, Member, Coordinator, Student)
CreatedByID | INT | Foreign Key to User(ID) — who created this record
UpdatedByID | INT | Foreign Key to User(ID) — who last updated this record
CreatedByDate | DATETIME | Timestamp of when the record was created (default is current time)
UpdatedByDate | DATETIME | Timestamp of the last update (auto-updates on change)
IsDeleted | BOOLEAN | Logical delete flag — set to TRUE if the record is soft-deleted


<hr>
<p>Let me know if you'd like to:</p>
<ul>
<li>
<p>Add <code inline="">OID</code> (Organization ID) to link a user to a specific organization</p>
</li>
<li>
<p>Enforce uniqueness on (<code inline="">UID</code>, <code inline="">StatusID</code>) combo</p>
</li>
<li>
<p>Include date ranges for role validity (e.g., <code inline="">StartDate</code>, <code inline="">EndDate</code>)</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Sure! Here's a clean and professional design for a <strong><code inline="">Followers</code></strong> table to represent a "user following another user" relationship (similar to social platforms).</p>
<hr>
<h3>✅ <code inline="">Followers</code> Table Definition</h3>
<pre><code class="language-sql">CREATE TABLE Followers (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    FollowerID INT NOT NULL,         -- The user who is following
    FollowingID INT NOT NULL,        -- The user being followed

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Constraints
    CONSTRAINT FK_Followers_Follower FOREIGN KEY (FollowerID) REFERENCES User(ID),
    CONSTRAINT FK_Followers_Following FOREIGN KEY (FollowingID) REFERENCES User(ID),
    CONSTRAINT FK_Followers_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Followers_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID),

    -- Optional: Prevent duplicate follows
    CONSTRAINT UQ_Followers UNIQUE (FollowerID, FollowingID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions — <code inline="">Followers</code></h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
FollowerID | INT | User who follows another (FK to User.ID)
FollowingID | INT | User being followed (FK to User.ID)
CreatedByID | INT | Who created the follow entry (optional, often same as FollowerID)
UpdatedByID | INT | Who last updated the record
CreatedByDate | DATETIME | Follow timestamp
UpdatedByDate | DATETIME | Last update timestamp
IsDeleted | BOOLEAN | Soft-delete flag — TRUE means the follow was removed
UQ_Followers | UNIQUE | Prevents duplicate (FollowerID + FollowingID) pairs


<hr>
<h3>✅ Example</h3>
<p>If <strong>User A</strong> (ID: 5) follows <strong>User B</strong> (ID: 10), you'd have:</p>
<pre><code class="language-sql">INSERT INTO Followers (FollowerID, FollowingID, CreatedByID)
VALUES (5, 10, 5);
</code></pre>
<hr>
<p>Let me know if you also want:</p>
<ul>
<li>
<p>Notification support when someone is followed</p>
</li>
<li>
<p>A status field (e.g., Pending, Accepted for private follows)</p>
</li>
<li>
<p>To extend this for org/org follows or events</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Great! You're describing a common pattern used in social platforms where:</p>
<ol>
<li>
<p><strong>Hashtags</strong> are stored uniquely in a central <code inline="">Hashtags</code> table.</p>
</li>
<li>
<p>A <strong>Management or Linking table</strong> (e.g., <code inline="">ManageHashtags</code>) connects hashtags to posts, events, activities, etc.</p>
</li>
<li>
<p>When a hashtag is used:</p>
<ul>
<li>
<p>If it <strong>exists</strong>, retrieve and use the <code inline="">Hashtags.ID</code>.</p>
</li>
<li>
<p>If it <strong>doesn’t exist</strong>, insert it into <code inline="">Hashtags</code> and then use the new <code inline="">ID</code>.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>✅ Tables Overview</h2>
<p>We'll create two tables:</p>
<h3>1. <code inline="">Hashtags</code> – stores all unique hashtags</h3>
<h3>2. <code inline="">ManageHashtags</code> – links hashtags to items (e.g., events, activities, posts, etc.)</h3>
<hr>
<h3>✅ 1. <code inline="">Hashtags</code> Table</h3>
<pre><code class="language-sql">CREATE TABLE Hashtags (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    Tag VARCHAR(100) NOT NULL UNIQUE,          -- e.g., 'Coding', 'TechFest2025'

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    CONSTRAINT FK_Hashtags_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Hashtags_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>✅ 2. <code inline="">ManageHashtags</code> Table</h3>
<p>This table maps hashtags to a specific item (e.g., event, post, etc.). You can either:</p>
<ul>
<li>
<p>Use one table for all types (using a general-purpose <code inline="">EntityID</code> and <code inline="">EntityType</code>)</p>
</li>
<li>
<p>Or create multiple specific link tables (e.g., <code inline="">EventHashtags</code>, <code inline="">PostHashtags</code>)</p>
</li>
</ul>
<p>Here's a <strong>general-purpose approach</strong> using <code inline="">EntityType</code> (e.g., 'Event', 'Post'):</p>
<pre><code class="language-sql">CREATE TABLE ManageHashtags (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    HashtagID INT NOT NULL,             -- FK to Hashtags(ID)
    EntityID INT NOT NULL,              -- ID of the related entity (e.g., Event ID, Post ID)
    EntityType VARCHAR(50) NOT NULL,    -- Type of entity (e.g., 'Event', 'Activity', 'Post')

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    CONSTRAINT FK_ManageHashtags_Hashtag FOREIGN KEY (HashtagID) REFERENCES Hashtags(ID),
    CONSTRAINT FK_ManageHashtags_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_ManageHashtags_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h3>🔍 Field Descriptions — <code inline="">Hashtags</code></h3>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
Tag | VARCHAR(100) | The hashtag text (e.g., Tech2025) — must be unique
CreatedByID | INT | FK to user who created the tag
UpdatedByID | INT | FK to user who last updated it
CreatedByDate | DATETIME | Timestamp of creation
UpdatedByDate | DATETIME | Timestamp of last update
IsDeleted | BOOLEAN | Logical delete flag


<hr>
<h3>🛠 Logic Flow for Inserting Hashtags</h3>
<p>When saving hashtags:</p>
<ol>
<li>
<p><strong>Check if tag exists</strong> in <code inline="">Hashtags</code>:</p>
<pre><code class="language-sql">SELECT ID FROM Hashtags WHERE Tag = 'TechFest2025';
</code></pre>
</li>
<li>
<p><strong>If not exists</strong>, insert it:</p>
<pre><code class="language-sql">INSERT INTO Hashtags (Tag, CreatedByID) VALUES ('TechFest2025', 1);
</code></pre>
</li>
<li>
<p><strong>Use the ID</strong> to insert into <code inline="">ManageHashtags</code>:</p>
<pre><code class="language-sql">INSERT INTO ManageHashtags (HashtagID, EntityID, EntityType, CreatedByID)
VALUES (retrieved_or_new_id, 1001, 'Event', 1);
</code></pre>
</li>
</ol>
<hr>
<p>Let me know if you'd prefer:</p>
<ul>
<li>
<p>Specific linking tables per entity (e.g., <code inline="">EventHashtags</code>)</p>
</li>
<li>
<p>Support for hashtag popularity tracking</p>
</li>
<li>
<p>Indexing for faster tag lookup</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Certainly! Here's a clean and flexible SQL design for a <strong><code inline="">Likes</code></strong> table that allows users to like various types of content (such as Events, Posts, Comments, etc.).</p>
<hr>
<h2>✅ <code inline="">Likes</code> Table Definition</h2>
<pre><code class="language-sql">CREATE TABLE Likes (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    UID INT NOT NULL,                  -- User who liked the item
    EntityID INT NOT NULL,             -- ID of the liked item
    EntityType VARCHAR(50) NOT NULL,   -- Type of entity (e.g., 'Event', 'Post', 'Comment')

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_Likes_User FOREIGN KEY (UID) REFERENCES User(ID),
    CONSTRAINT FK_Likes_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Likes_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID),

    -- Prevent duplicate likes
    CONSTRAINT UQ_Likes UNIQUE (UID, EntityID, EntityType)
);
</code></pre>
<hr>
<h2>🔍 Field Descriptions — <code inline="">Likes</code></h2>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
UID | INT | User who liked the content (FK to User.ID)
EntityID | INT | ID of the content being liked (e.g., Event ID, Post ID)
EntityType | VARCHAR(50) | Type of the content being liked (e.g., 'Event', 'Post', 'Comment')
CreatedByID | INT | FK to user who recorded the like (usually same as UID)
UpdatedByID | INT | FK to user who last updated the record
CreatedByDate | DATETIME | Timestamp of when the like was created
UpdatedByDate | DATETIME | Timestamp of last update
IsDeleted | BOOLEAN | Logical delete flag (to unlike without deleting the row)
UQ_Likes | UNIQUE | Ensures a user can only like a specific item once


<hr>
<h2>✅ Example Use Case</h2>
<p>If <strong>User 12</strong> likes an <strong>Event with ID 205</strong>:</p>
<pre><code class="language-sql">INSERT INTO Likes (UID, EntityID, EntityType, CreatedByID)
VALUES (12, 205, 'Event', 12);
</code></pre>
<hr>
<h3>✅ Benefits of Using <code inline="">EntityType</code></h3>
<ul>
<li>
<p>One table supports likes for <strong>multiple entities</strong> (events, posts, comments).</p>
</li>
<li>
<p>Easily filter:</p>
<pre><code class="language-sql">SELECT COUNT(*) FROM Likes WHERE EntityID = 205 AND EntityType = 'Event';
</code></pre>
</li>
</ul>
<hr>
<p>Let me know if you'd like:</p>
<ul>
<li>
<p>A separate table just for event likes</p>
</li>
<li>
<p>A dislike table or a like/dislike toggle system</p>
</li>
<li>
<p>Tracking number of likes per user or per entity automatically</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>



<html>
<body>
<!--StartFragment--><html><head></head><body><p>Thanks for the clarification!</p>
<p>You're now asking for a simpler <strong><code inline="">Likes</code></strong> table specifically tied to the <strong><code inline="">EventsAndActivities</code></strong> table.</p>
<hr>
<h2>✅ <code inline="">Likes</code> Table Definition (Specific to EventsAndActivities)</h2>
<pre><code class="language-sql">CREATE TABLE Likes (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    EAAID INT NOT NULL,              -- FK to EventsAndActivities(ID)
    UID INT NOT NULL,                -- FK to User(ID) - user who liked the event

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_Likes_Event FOREIGN KEY (EAAID) REFERENCES EventsAndActivities(ID),
    CONSTRAINT FK_Likes_User FOREIGN KEY (UID) REFERENCES User(ID),
    CONSTRAINT FK_Likes_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Likes_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID),

    -- Prevent duplicate likes per user per event
    CONSTRAINT UQ_Likes_EventUser UNIQUE (EAAID, UID)
);
</code></pre>
<hr>
<h2>🔍 Field Descriptions — <code inline="">Likes</code></h2>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
EAAID | INT | Foreign Key to EventsAndActivities(ID) — the liked event
UID | INT | Foreign Key to User(ID) — user who liked the event
CreatedByID | INT | Who created the like (typically same as UID)
UpdatedByID | INT | Who last updated the record
CreatedByDate | DATETIME | Timestamp of when the like was created
UpdatedByDate | DATETIME | Timestamp of last update
IsDeleted | BOOLEAN | Soft delete flag (to "unlike" without removing the row)
UQ_Likes_EventUser | UNIQUE | Ensures each user can like an event only once


<hr>
<p>Let me know if you want:</p>
<ul>
<li>
<p>A toggle system for Like/Dislike</p>
</li>
<li>
<p>Tracking of total likes per event</p>
</li>
<li>
<p>Activity logs for user engagement</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's the complete and well-structured SQL definition for your <strong><code inline="">Feedback</code></strong> table, based on the fields you specified:</p>
<hr>
<h2>✅ <code inline="">Feedback</code> Table Definition</h2>
<pre><code class="language-sql">CREATE TABLE Feedback (
    ID INT PRIMARY KEY AUTO_INCREMENT,
    EAAID INT NOT NULL,              -- FK to EventsAndActivities(ID)
    UID INT NOT NULL,                -- FK to User(ID)
    Response INT NOT NULL,           -- FK to Status(ID) e.g., Good, Bad
    Feedback TEXT,                   -- User's written feedback or comment

    CreatedByID INT,
    UpdatedByID INT,
    CreatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP,
    UpdatedByDate DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    IsDeleted BOOLEAN DEFAULT FALSE,

    -- Foreign Keys
    CONSTRAINT FK_Feedback_Event FOREIGN KEY (EAAID) REFERENCES EventsAndActivities(ID),
    CONSTRAINT FK_Feedback_User FOREIGN KEY (UID) REFERENCES User(ID),
    CONSTRAINT FK_Feedback_Response FOREIGN KEY (Response) REFERENCES Status(ID),
    CONSTRAINT FK_Feedback_CreatedBy FOREIGN KEY (CreatedByID) REFERENCES User(ID),
    CONSTRAINT FK_Feedback_UpdatedBy FOREIGN KEY (UpdatedByID) REFERENCES User(ID)
);
</code></pre>
<hr>
<h2>🔍 Field Descriptions — <code inline="">Feedback</code></h2>

Column | Type | Description
-- | -- | --
ID | INT | Primary key
EAAID | INT | FK to EventsAndActivities(ID) — the event being reviewed
UID | INT | FK to User(ID) — the user providing feedback
Response | INT | FK to Status(ID) — predefined feedback response (e.g., GOOD, BAD)
Feedback | TEXT | Optional written comment
CreatedByID | INT | Who created the feedback (typically same as UID)
UpdatedByID | INT | Who last updated the feedback
CreatedByDate | DATETIME | Timestamp of when feedback was submitted
UpdatedByDate | DATETIME | Timestamp of last update
IsDeleted | BOOLEAN | Soft delete flag


<hr>
<h2>✅ Example Status Entries for Feedback Responses</h2>
<p>To seed <code inline="">Status</code> for feedback types:</p>
<pre><code class="language-sql">-- STID = 4 refers to 'Feedback Response Type'
INSERT INTO Status (STID, Code, Name, CreatedByID)
VALUES
  (4, 'GOOD', 'Good', 1),
  (4, 'BAD', 'Bad', 1),
  (4, 'AVERAGE', 'Average', 1);
</code></pre>
<hr>
<p>Let me know if you'd like to:</p>
<ul>
<li>
<p>Limit one feedback per user per event</p>
</li>
<li>
<p>Add rating (e.g., 1 to 5 stars)</p>
</li>
<li>
<p>Track anonymous feedback</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>