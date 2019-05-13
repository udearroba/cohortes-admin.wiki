![MySQL database](https://cdn-images-1.medium.com/max/1600/0*AhVo_3sCq-ft64ki.jpg)
# Script para la base de datos
```
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema cohortes
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Table `reunionvideoconferencia`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `reunionvideoconferencia` ;

CREATE TABLE IF NOT EXISTS `reunionvideoconferencia` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `uuid` VARCHAR(45) NOT NULL,
  `idsistemaexterno` VARCHAR(45) NOT NULL,
  `urljoin` VARCHAR(100) NOT NULL,
  `urlstart` VARCHAR(100) NOT NULL,
  `hostid` VARCHAR(45) NOT NULL,
  `createdat` VARCHAR(45) NULL DEFAULT NULL,
  `nombre` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 11
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `ocurrencia`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `ocurrencia` ;

CREATE TABLE IF NOT EXISTS `ocurrencia` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `idexterno` VARCHAR(45) NOT NULL,
  `starttime` VARCHAR(45) NOT NULL,
  `duracion` INT(11) NOT NULL,
  `status` VARCHAR(45) NOT NULL,
  `reunionvideoconferenciaId` INT(11) NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_ocurrencia_reunionvideoconferencia1`
    FOREIGN KEY (`reunionvideoconferenciaId`)
    REFERENCES `reunionvideoconferencia` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 16
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `grabacion`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `grabacion` ;

CREATE TABLE IF NOT EXISTS `grabacion` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `ocurrenciaId` INT(11) NOT NULL,
  `idexterno` VARCHAR(45) NOT NULL,
  `playurl` VARCHAR(45) NOT NULL,
  `duracion` INT(11) NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_grabacion_ocurrencia1`
    FOREIGN KEY (`ocurrenciaId`)
    REFERENCES `ocurrencia` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 7
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `archivo`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `archivo` ;

CREATE TABLE IF NOT EXISTS `archivo` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `idexterno` VARCHAR(45) NOT NULL,
  `formato` VARCHAR(45) NOT NULL,
  `grabacionId` INT(11) NOT NULL,
  `url` VARCHAR(45) NOT NULL,
  `pesobyte` BIGINT UNSIGNED NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_archivo_grabacion1`
    FOREIGN KEY (`grabacionId`)
    REFERENCES `grabacion` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 5
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `contacto`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `contacto` ;

CREATE TABLE IF NOT EXISTS `contacto` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `email1` VARCHAR(45) NOT NULL,
  `email2` VARCHAR(45) NULL DEFAULT NULL,
  `nombre` VARCHAR(45) NOT NULL,
  `telefono` VARCHAR(45) NULL DEFAULT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;

CREATE UNIQUE INDEX `email` ON `contacto` (`email1` ASC) VISIBLE;


-- -----------------------------------------------------
-- Table `cohorte`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `cohorte` ;

CREATE TABLE IF NOT EXISTS `cohorte` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(45) NOT NULL COMMENT 'Un nombre para la cohorte, ejemplos\\nPregrados Virtuales Ingeniera\\nArchivistica\\n',
  `codigo` VARCHAR(10) NOT NULL COMMENT 'Un identificador corto, sin espacios para identificar la cohorte.\\nEjemplo\\n20191',
  `descripcion` VARCHAR(45) NOT NULL COMMENT 'Una breve explicación de la cohorte',
  `fechainicio` DATE NOT NULL,
  `fechafinal` DATE NOT NULL,
  `coordinadoracademicoId` INT(11) NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_cohorte_contactos`
    FOREIGN KEY (`coordinadoracademicoId`)
    REFERENCES `contacto` (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `cursocohorte`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `cursocohorte` ;

CREATE TABLE IF NOT EXISTS `cursocohorte` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(45) NOT NULL,
  `cohorteId` INT(11) NOT NULL,
  `isprogramadoenreuniones` TINYINT(4) NOT NULL,
  `idlms` VARCHAR(15) NULL DEFAULT NULL,
  `urllms` VARCHAR(100) NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_cursoscohorte_cohorte1`
    FOREIGN KEY (`cohorteId`)
    REFERENCES `cohorte` (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8
COMMENT = 'cursos que pertenecen a la cohorte, esta tabla relaciona las materias y los cursos incluidos para esa cohorte. Además relaciona el id en un sistema externo virtual';


-- -----------------------------------------------------
-- Table `materia`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `materia` ;

CREATE TABLE IF NOT EXISTS `materia` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `idexterno` VARCHAR(45) NOT NULL COMMENT 'Id del sistema externo es el codigo de la materia en el sistema externo',
  `nombre` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;

CREATE UNIQUE INDEX `index_idexterno` ON `materia` (`idexterno` ASC) VISIBLE;


-- -----------------------------------------------------
-- Table `cursoprogramado`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `cursoprogramado` ;

CREATE TABLE IF NOT EXISTS `cursoprogramado` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `materiaId` INT(11) NOT NULL,
  `grupo` INT(11) NOT NULL,
  `cohorteId` INT(11) NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_Cursoprogramado_Cohorte1`
    FOREIGN KEY (`cohorteId`)
    REFERENCES `cohorte` (`id`),
  CONSTRAINT `fk_cursoprogramado_Materia1`
    FOREIGN KEY (`materiaId`)
    REFERENCES `materia` (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `recurrencia`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `recurrencia` ;

CREATE TABLE IF NOT EXISTS `recurrencia` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `horariocurso`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `horariocurso` ;

CREATE TABLE IF NOT EXISTS `horariocurso` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `cursocohorteId` INT(11) NOT NULL,
  `cohorteId` INT(11) NOT NULL,
  `fechainicial` DATE NOT NULL COMMENT 'Incluye el día y la hora de inicio',
  `fechafinal` DATE NOT NULL COMMENT 'Solo se tiene en cuenta para el final de la recurrencia',
  `lunes` TINYINT(4) NULL DEFAULT NULL,
  `martes` TINYINT(4) NULL DEFAULT NULL,
  `miercoles` TINYINT(4) NULL DEFAULT NULL,
  `jueves` TINYINT(4) NULL DEFAULT NULL,
  `viernes` TINYINT(4) NULL DEFAULT NULL,
  `sabado` TINYINT(4) NULL DEFAULT NULL,
  `domingo` TINYINT(4) NULL DEFAULT NULL,
  `duracion` INT(11) NOT NULL COMMENT 'En minutos',
  `profesor1Id` INT(11) NOT NULL COMMENT 'Con este profesor es que se programa la clase en zoom',
  `necesitavideoconferencia` TINYINT(4) NOT NULL,
  `recurrenciaId` INT(11) NOT NULL COMMENT 'Recurrencia 0 y periodo 0 significa que la fecha inicial y fecha fina debe ser la misma or que es un evento unico. \\nEjemplo: encuentros sincronicos de pifle',
  `periodo` INT(11) NOT NULL,
  `reunionvideoconferenciaId` INT(11) NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_horariocurso_recurrencia1`
    FOREIGN KEY (`recurrenciaId`)
    REFERENCES `recurrencia` (`id`),
  CONSTRAINT `fk_horariocurso_reunionvideoconferencia1`
    FOREIGN KEY (`reunionvideoconferenciaId`)
    REFERENCES `reunionvideoconferencia` (`id`),
  CONSTRAINT `fk_horarioscurso_cohorte1`
    FOREIGN KEY (`cohorteId`)
    REFERENCES `cohorte` (`id`),
  CONSTRAINT `fk_horarioscurso_contactos1`
    FOREIGN KEY (`profesor1Id`)
    REFERENCES `contacto` (`id`),
  CONSTRAINT `fk_horarioscurso_cursoscohorte1`
    FOREIGN KEY (`cursocohorteId`)
    REFERENCES `cursocohorte` (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


-- -----------------------------------------------------
-- Table `metacurso`
-- -----------------------------------------------------
DROP TABLE IF EXISTS `metacurso` ;

CREATE TABLE IF NOT EXISTS `metacurso` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `cursoscohorteId` INT(11) NOT NULL,
  `cursoprogramadoId` INT(11) NOT NULL,
  PRIMARY KEY (`id`),
  CONSTRAINT `fk_Metacurso_cursoprogramado1`
    FOREIGN KEY (`cursoprogramadoId`)
    REFERENCES `cursoprogramado` (`id`),
  CONSTRAINT `fk_metacurso_cursoscohorte1`
    FOREIGN KEY (`cursoscohorteId`)
    REFERENCES `cursocohorte` (`id`))
ENGINE = InnoDB
DEFAULT CHARACTER SET = utf8;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```

# Datos de prueba
```
SET FOREIGN_KEY_CHECKS = 0;
TRUNCATE TABLE `archivo`;
TRUNCATE TABLE `grabacion`;
TRUNCATE TABLE `ocurrencia`;
TRUNCATE TABLE `reunionvideoconferencia`;
SET FOREIGN_KEY_CHECKS = 1;

INSERT INTO `cohortes`.`reunionvideoconferencia` (`uuid`, `idsistemaexterno`, `urljoin`, `urlstart`, `hostid`, `createdat`, `nombre`)
VALUES
('uuid1', 'idsistemaexterno1', 'urljoin1', 'urlstart1', 'hostid1', 'createdat1', 'nombre1'),
('uuid2', 'idsistemaexterno2', 'urljoin2', 'urlstart2', 'hostid2', 'createdat2', 'nombre2'),
('uuid3', 'idsistemaexterno3', 'urljoin3', 'urlstart3', 'hostid3', 'createdat3', 'nombre3');


INSERT INTO `cohortes`.`ocurrencia` (`idexterno`, `starttime`, `duracion`, `status`, `reunionvideoconferenciaId`)
VALUES
('idexterno1', 'starttime1', '1', 'status1',
	(SELECT id FROM reunionvideoconferencia WHERE uuid = 'uuid1')),
('idexterno2', 'starttime2', '2', 'status2',
	(SELECT id FROM reunionvideoconferencia WHERE uuid = 'uuid1')),
('idexterno3', 'starttime3', '3', 'status3',
	(SELECT id FROM reunionvideoconferencia WHERE uuid = 'uuid2'));


INSERT INTO `cohortes`.`grabacion` (`idexterno`, `ocurrenciaId`, `playurl`, `duracion`)
VALUES
('idexterno1',
	(SELECT id FROM ocurrencia WHERE idexterno = 'idexterno1'),
	'playurl1','1'),
('idexterno2',
	(SELECT id FROM ocurrencia WHERE idexterno = 'idexterno1'),
	'playurl2','2'),
('idexterno3',
	(SELECT id FROM ocurrencia WHERE idexterno = 'idexterno3'),
	'playurl3','3');


INSERT INTO `cohortes`.`archivo` (`idexterno`, `formato`, `grabacionId`, `url`, `pesobyte`)
VALUES
('idexterno1', 'formato1',
	(SELECT id FROM grabacion WHERE idexterno = 'idexterno1'),
'url1','100000001'),
('idexterno2', 'formato2',
	(SELECT id FROM grabacion WHERE idexterno = 'idexterno1'),
'url2','100000002'),
('idexterno3', 'formato3',
	(SELECT id FROM grabacion WHERE idexterno = 'idexterno3'),
'url3','100000003');
```
