```
-- Default Admin Account (be sure to change the password):
CREATE USER 'teachersFirst'@'%' IDENTIFIED BY 'teachersFirst';
GRANT ALL PRIVILEGES ON *.* to 'teachersFirst'@'%' WITH GRANT OPTION;

CREATE TABLE mercer.members (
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
    UNIQUE INDEX `loginName_UNIQUE` (`loginName` ASC) VISIBLE
);

CREATE TABLE `appointments` (
  `recID`               INT               NOT NULL AUTO_INCREMENT,
  `studentID`           INT               NOT NULL,
  `instructorID`        INT               NOT NULL,
  `startTime`           DATETIME          NULL NOT NULL,
  `endTime`             DATETIME          NULL NOT NULL,
  PRIMARY KEY (`recID`)
);

CREATE TABLE `openings` (
  `recID`               INT               NOT NULL AUTO_INCREMENT,
  `instructorID`        INT               DEFAULT NULL,
  `startTime`           DATETIME          NULL DEFAULT NULL,
  `endTime`             DATETIME          NULL DEFAULT NULL,
  PRIMARY KEY (`recID`)
);
```