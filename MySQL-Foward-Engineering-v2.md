```
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
USE `mydb` ;

-- -----------------------------------------------------
-- Table `mydb`.`milestones`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`milestones` (
  `idmilestones` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `description` VARCHAR(45) NULL DEFAULT NULL,
  `due_date` DATE NULL DEFAULT NULL,
  `status_open_closed` TINYINT(4) NOT NULL,
  PRIMARY KEY (`idmilestones`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `mydb`.`user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`user` (
  `iduser` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `profile_url` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`iduser`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `mydb`.`issues`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`issues` (
  `idissues` INT(11) NOT NULL AUTO_INCREMENT,
  `labels` INT(11) NULL DEFAULT NULL,
  `user_iduser` INT(11) NOT NULL,
  `milestones_idmilestones` INT(11) NOT NULL,
  `date` DATE NOT NULL,
  `title` VARCHAR(45) NOT NULL,
  `status_open_closed` TINYINT(4) NOT NULL,
  `content` LONGTEXT NULL DEFAULT NULL,
  PRIMARY KEY (`idissues`, `user_iduser`, `milestones_idmilestones`),
  INDEX `fk_issues_user1_idx` (`user_iduser` ASC),
  INDEX `fk_issues_milestones1_idx` (`milestones_idmilestones` ASC),
  CONSTRAINT `fk_issues_milestones1`
    FOREIGN KEY (`milestones_idmilestones`)
    REFERENCES `mydb`.`milestones` (`idmilestones`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issues_user1`
    FOREIGN KEY (`user_iduser`)
    REFERENCES `mydb`.`user` (`iduser`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `mydb`.`comments`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`comments` (
  `idcomments` INT(11) NOT NULL AUTO_INCREMENT,
  `comment` VARCHAR(45) NULL DEFAULT NULL,
  `date` DATE NULL DEFAULT NULL,
  `user_iduser` INT(11) NOT NULL,
  `issues_idissues` INT(11) NOT NULL,
  PRIMARY KEY (`idcomments`, `user_iduser`, `issues_idissues`),
  INDEX `fk_comments_user1_idx` (`user_iduser` ASC),
  INDEX `fk_comments_issues1_idx` (`issues_idissues` ASC),
  CONSTRAINT `fk_comments_issues1`
    FOREIGN KEY (`issues_idissues`)
    REFERENCES `mydb`.`issues` (`idissues`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comments_user1`
    FOREIGN KEY (`user_iduser`)
    REFERENCES `mydb`.`user` (`iduser`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `mydb`.`labels`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`labels` (
  `idlabels` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(45) NOT NULL,
  `color` VARCHAR(45) NOT NULL,
  `description` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`idlabels`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `mydb`.`issues_has_labels`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`issues_has_labels` (
  `issues_idissues` INT(11) NOT NULL,
  `labels_idlabels` INT(11) NOT NULL,
  PRIMARY KEY (`issues_idissues`, `labels_idlabels`),
  INDEX `fk_issues_has_labels_labels1_idx` (`labels_idlabels` ASC),
  INDEX `fk_issues_has_labels_issues_idx` (`issues_idissues` ASC),
  CONSTRAINT `fk_issues_has_labels_issues`
    FOREIGN KEY (`issues_idissues`)
    REFERENCES `mydb`.`issues` (`idissues`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_issues_has_labels_labels1`
    FOREIGN KEY (`labels_idlabels`)
    REFERENCES `mydb`.`labels` (`idlabels`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `mydb`.`assignee`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `mydb`.`assignee` (
  `user_iduser` INT(11) NOT NULL,
  `issues_idissues` INT(11) NOT NULL,
  PRIMARY KEY (`user_iduser`, `issues_idissues`),
  INDEX `fk_user_has_issues_issues1_idx` (`issues_idissues` ASC),
  INDEX `fk_user_has_issues_user1_idx` (`user_iduser` ASC),
  CONSTRAINT `fk_user_has_issues_user1`
    FOREIGN KEY (`user_iduser`)
    REFERENCES `mydb`.`user` (`iduser`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_user_has_issues_issues1`
    FOREIGN KEY (`issues_idissues`)
    REFERENCES `mydb`.`issues` (`idissues`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```
