```
-- Default Admin Account (be sure to change the password):
CREATE USER 'teachersFirst'@'%' IDENTIFIED BY 'teachersFirst';
GRANT ALL PRIVILEGES ON *.* to 'teachersFirst'@'%' WITH GRANT OPTION;

CREATE TABLE members (
    recID               INT               NOT NULL AUTO_INCREMENT,
    loginName           VARCHAR(40)       NOT NULL,
    passwordHash        CHAR(40)          NOT NULL,
    displayName         VARCHAR(60)       NOT NULL,
    birthdate           DATE              NULL DEFAULT NULL,
    gender              VARCHAR(1)        NULL DEFAULT NULL,
    instructorNotes     VARCHAR(800)      NULL DEFAULT NULL,
    phone1              VARCHAR(20)       NULL DEFAULT NULL,
    phone2              VARCHAR(20)       NULL DEFAULT NULL,
    email               VARCHAR(40)       NULL DEFAULT NULL,
    isStudent           TINYINT(1)        NOT NULL DEFAULT 0,
    isInstructor        TINYINT(1)        NOT NULL DEFAULT 0,
    isAdmin             TINYINT(1)        NOT NULL DEFAULT 0,
    PRIMARY KEY (recId),
    CONSTRAINT loginName_UNIQUE UNIQUE (loginName)
);

--MySql:     UNIQUE INDEX loginName_UNIQUE (loginName ASC) VISIBLE

-- Create new user (Note: last three number 1-0-0 are student/instructor/admin):
INSERT INTO members (loginName, passwordHash, displayName, birthdate, gender, instructorNotes, phone1, email, isStudent, isInstructor, isAdmin) VALUES ('studentLogin', 'password', 'Student Name', '1995-05-25', 'm', 'Notes about student.', '444-444-4444', 'abc@xyz.com', '1', '0', '0');
INSERT INTO members (loginName, passwordHash, displayName, birthdate, gender, instructorNotes, phone1, email, isStudent, isInstructor, isAdmin) VALUES ('instructorLogin', 'password', 'Instructor Name', '1995-05-25', 'm', 'Instructor introduction.', '444-444-4444', 'abc@xyz.com', '0', '1', '0');
INSERT INTO members (loginName, passwordHash, displayName, birthdate, gender, instructorNotes, phone1, email, isStudent, isInstructor, isAdmin) VALUES ('adminLogin', 'password', 'Admin Name', '1995-05-25', 'm', 'No description needed.', '444-444-4444', 'abc@xyz.com', '0', '0', '1');

-- Change user password:
UPDATE members SET passwordHash = SHA1('password') WHERE (id = 1);

CREATE TABLE appointments (
    recID               INT               NOT NULL AUTO_INCREMENT,
    studentID           INT               NOT NULL,
    instructorID        INT               NOT NULL,
    startTime           DATETIME          NULL NOT NULL,
    endTime             DATETIME          NULL NOT NULL,
    PRIMARY KEY (recID)
);

CREATE TABLE openings (
    recID               INT               NOT NULL AUTO_INCREMENT,
    instructorID        INT               DEFAULT NULL,
    startTime           DATETIME          NULL DEFAULT NULL,
    endTime             DATETIME          NULL DEFAULT NULL,
    PRIMARY KEY (recID)
);
```