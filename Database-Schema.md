```
CREATE TABLE mercer.members (
    recID                INT                NOT NULL AUTO_INCREMENT,
    loginName            VARCHAR(40)        NOT NULL,
    passwordHash        CHAR(40)        NOT NULL,
    displayName        VARCHAR(60)        NOT NULL,
    birthdate            DATE            NULL DEFAULT NULL,
    gender                VARCHAR(1)        NULL DEFAULT NULL,
    phone1                VARCHAR(20)        NULL DEFAULT NULL,
    phone2                VARCHAR(20)        NULL DEFAULT NULL,
    email                VARCHAR(40)        NULL DEFAULT NULL,
    isStudent            TINYINT(1)        NOT NULL DEFAULT 0,
    isInstructor        TINYINT(1)        NOT NULL DEFAULT 0,
    isAdmin            TINYINT(1)        NOT NULL DEFAULT 0,
    PRIMARY KEY (recId)
);

CREATE TABLE `appointments` (
  `recID` int NOT NULL AUTO_INCREMENT,
  `studentID` int DEFAULT NULL,
  `instructorID` int DEFAULT NULL,
  `startTime` timestamp NULL DEFAULT NULL,
  `endTime` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`recID`),
  UNIQUE KEY `recID_UNIQUE` (`recID`)
)

CREATE TABLE `openings` (
  `recID` int NOT NULL AUTO_INCREMENT,
  `instructorID` int DEFAULT NULL,
  `startTime` timestamp NULL DEFAULT NULL,
  `endTime` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`recID`),
  UNIQUE KEY `recID_UNIQUE` (`recID`)
)
```