[mybatis dynamic-sql](https://mybatis.org/mybatis-3/ko/dynamic-sql.html)

```properties
# mybatis
mybatis.mapper-locations=classpath:com/sc/web/dao/mybatis/mapper/*.xml
```

```sql
 -- Role
 -- MemberRole
 -- Member
 -- Notice
 -- Comment
 
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
-- -----------------------------------------------------
-- Schema sc
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema sc
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `sc` DEFAULT CHARACTER SET utf8 ;
USE `sc` ;

-- -----------------------------------------------------
-- Table `sc`.`member`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sc`.`member` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `pwd` VARCHAR(45) NOT NULL,
  `email` VARCHAR(100) NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sc`.`notice`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sc`.`notice` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NOT NULL,
  `content` TEXT NULL DEFAULT NULL,
  `regdate` DATETIME NULL DEFAULT CURRENT_TIMESTAMP,
  `hit` INT NULL DEFAULT '0',
  `pub` BIT(1) NULL DEFAULT b'0',
  `memberId` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_notice_member1_idx` (`memberId` ASC) VISIBLE,
  CONSTRAINT `fk_notice_member1`
    FOREIGN KEY (`memberId`)
    REFERENCES `sc`.`member` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `sc`.`seq_mysql`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sc`.`seq_mysql` (
  `id` INT NOT NULL,
  `seq_name` VARCHAR(50) NOT NULL)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8mb3;


-- -----------------------------------------------------
-- Table `sc`.`comment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sc`.`comment` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `content` VARCHAR(1000) NOT NULL,
  `regdate` DATETIME NULL DEFAULT current_timestamp,
  `noticeId` INT NOT NULL,
  `memberId` INT NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_comment_notice_idx` (`noticeId` ASC) VISIBLE,
  INDEX `fk_comment_member1_idx` (`memberId` ASC) VISIBLE,
  CONSTRAINT `fk_comment_notice`
    FOREIGN KEY (`noticeId`)
    REFERENCES `sc`.`notice` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comment_member1`
    FOREIGN KEY (`memberId`)
    REFERENCES `sc`.`member` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sc`.`role`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sc`.`role` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `sc`.`memberRole`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `sc`.`memberRole` (
  `roleId` INT NOT NULL,
  `memberId` INT NOT NULL,
  PRIMARY KEY (`roleId`, `memberId`),
  INDEX `fk_role_has_member_member1_idx` (`memberId` ASC) VISIBLE,
  INDEX `fk_role_has_member_role1_idx` (`roleId` ASC) VISIBLE,
  CONSTRAINT `fk_role_has_member_role1`
    FOREIGN KEY (`roleId`)
    REFERENCES `sc`.`role` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_role_has_member_member1`
    FOREIGN KEY (`memberId`)
    REFERENCES `sc`.`member` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;

USE `sc` ;

-- -----------------------------------------------------
-- function get_seq
-- -----------------------------------------------------

DELIMITER $$
USE `sc`$$
CREATE DEFINER=`sc`@`localhost` FUNCTION `get_seq`(p_seq_name VARCHAR(45)) RETURNS int
    READS SQL DATA
BEGIN
DECLARE RESULT_ID INT;
UPDATE seq_mysql SET id = LAST_INSERT_ID(id+1)
WHERE seq_name = p_seq_name;
SET RESULT_ID = (SELECT LAST_INSERT_ID());
RETURN RESULT_ID;
END$$

DELIMITER ;

SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;

-- -----------------------------------------------------
-- view NoticeView 
-- -----------------------------------------------------
create view NoticeView as
select n.*, m.name memberName
  from notice n, member m
 where n.memberId = m.id;

-- -----------------------------------------------------
-- insert notice
-- -----------------------------------------------------
insert into notice (title, content, memberId) values ('제목1', '내용1', 1);
insert into notice (title, content, memberId) values ('제목2', '내용2', 1);
insert into notice (title, content, memberId) values ('제목3', '내용3', 1);
insert into notice (title, content, memberId) values ('제목4', '내용4', 1);
insert into notice (title, content, memberId) values ('제목5', '내용5', 1);
insert into notice (title, content, memberId) values ('제목6', '내용6', 1);
insert into notice (title, content, memberId) values ('제목7', '내용7', 1);
insert into notice (title, content, memberId) values ('제목8', '내용8', 1);
insert into notice (title, content, memberId) values ('제목9', '내용9', 1);
insert into notice (title, content, memberId) values ('제목10', '내용10', 1);
insert into notice (title, content, memberId) values ('제목11', '내용11', 1);
insert into notice (title, content, memberId) values ('제목12', '내용12', 1);
insert into notice (title, content, memberId) values ('제목13', '내용13', 1);
insert into notice (title, content, memberId) values ('제목14', '내용14', 1);
commit;

```