```
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema IssueTracker
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema IssueTracker
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `IssueTracker` DEFAULT CHARACTER SET utf8 COLLATE utf8_bin ;
USE `IssueTracker` ;

-- -----------------------------------------------------
-- Table `IssueTracker`.`milestones`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `IssueTracker`.`milestones` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(45) NOT NULL,
  `description` VARCHAR(45) NULL DEFAULT NULL,
  `due_date` DATE NULL DEFAULT NULL,
  `status_open_closed` TINYINT(4) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `IssueTracker`.`users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `IssueTracker`.`users` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `profile_url` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `IssueTracker`.`issues`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `IssueTracker`.`issues` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `user_id` INT(11) NOT NULL,
  `milestone_id` INT(11) NOT NULL,
  `date` DATE NOT NULL,
  `title` VARCHAR(45) NOT NULL,
  `status_open_closed` TINYINT(4) NOT NULL,
  `content` LONGTEXT NULL DEFAULT NULL,
  PRIMARY KEY (`id`, `user_id`, `milestone_id`),
  INDEX `fk_issues_user1_idx` (`user_id` ASC),
  INDEX `fk_issues_milestones1_idx` (`milestone_id` ASC),
  CONSTRAINT `fk_issues_milestones1`
    FOREIGN KEY (`milestone_id`)
    REFERENCES `IssueTracker`.`milestones` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issues_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `IssueTracker`.`users` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `IssueTracker`.`comments`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `IssueTracker`.`comments` (
  `id` INT(11) NOT NULL,
  `comment` VARCHAR(45) NULL DEFAULT NULL,
  `date` DATE NULL DEFAULT NULL,
  `user_id` INT(11) NOT NULL,
  `issue_id` INT(11) NOT NULL,
  PRIMARY KEY (`id`, `user_id`, `issue_id`),
  INDEX `fk_comments_user1_idx` (`user_id` ASC),
  INDEX `fk_comments_issues1_idx` (`issue_id` ASC),
  CONSTRAINT `fk_comments_issues1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `IssueTracker`.`issues` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comments_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `IssueTracker`.`users` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `IssueTracker`.`labels`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `IssueTracker`.`labels` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `color` VARCHAR(45) NOT NULL,
  `description` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `IssueTracker`.`issues_has_labels`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `IssueTracker`.`issues_has_labels` (
  `issue_id` INT(11) NOT NULL,
  `label_id` INT(11) NOT NULL,
  PRIMARY KEY (`issue_id`, `label_id`),
  INDEX `fk_issues_has_labels_labels1_idx` (`label_id` ASC),
  INDEX `fk_issues_has_labels_issues_idx` (`issue_id` ASC),
  CONSTRAINT `fk_issues_has_labels_issues`
    FOREIGN KEY (`issue_id`)
    REFERENCES `IssueTracker`.`issues` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issues_has_labels_labels1`
    FOREIGN KEY (`label_id`)
    REFERENCES `IssueTracker`.`labels` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `IssueTracker`.`assignees`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `IssueTracker`.`assignees` (
  `issue_id` INT(11) NOT NULL,
  `user_id` INT(11) NOT NULL,
  PRIMARY KEY (`issue_id`, `user_id`),
  INDEX `fk_issues_has_user_user1_idx` (`user_id` ASC),
  INDEX `fk_issues_has_user_issues1_idx` (`issue_id` ASC),
  CONSTRAINT `fk_issues_has_user_issues1`
    FOREIGN KEY (`issue_id`)
    REFERENCES `IssueTracker`.`issues` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issues_has_user_user1`
    FOREIGN KEY (`user_id`)
    REFERENCES `IssueTracker`.`users` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```