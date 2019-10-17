### Cambio a unixtime y cambio de nombre a _createdate_
Para corregir el error [#72](https://github.com/udearroba/cohortes-admin/issues/72) fue necesario hacer cambios en la base de datos, en la [API con LoobBack](https://github.com/udearroba/cohortes-api) y en este proyecto.
El siguiente es el script para hacer la modificación en la base de datos:

```
ALTER TABLE reunionvideoconferencia
ADD createdate INT(10) UNSIGNED;
ALTER TABLE ocurrencia
ADD createdate INT(10) UNSIGNED;

SET SQL_SAFE_UPDATES = 0;

UPDATE reunionvideoconferencia
SET createdate  = UNIX_TIMESTAMP(createdat);
UPDATE ocurrencia
SET createdate  = UNIX_TIMESTAMP(starttime);

SET SQL_SAFE_UPDATES = 0;
ALTER TABLE reunionvideoconferencia DROP createdat;

ALTER TABLE ocurrencia DROP starttime;
ALTER TABLE ocurrencia RENAME COLUMN createdate TO starttime;
```
**Nota:** Si no puede correr la última linea del script anterior, intente reemplazándola por la siguiente línea:
``ALTER TABLE ocurrencia CHANGE COLUMN createdate starttime INT(10) UNSIGNED NOT NULL;``

Lo que hace el anterior script es permitir guardar las fechas en _Tiempo Unix_, reemplazando los campos que eran `datetime` por campos tipo `int unsigned`, cuyo valor máximo es 4294967295. Es decir, se pueden guardar fechas desde 1970 hasta el año 2106. También se renombra la columna `createdat` de la tabla `reunionvideoconferencia` por `createdate`.

### Adición de índices y cambio en longitud de campos URL
```
ALTER TABLE `Reunionvideoconferencia` ADD UNIQUE INDEX `uuid` (`uuid`);
ALTER TABLE `Reunionvideoconferencia` ADD UNIQUE INDEX `idsistemaexterno` (`idsistemaexterno`);

ALTER TABLE `Ocurrencia` ADD UNIQUE INDEX `idexterno` (`idexterno`);
ALTER TABLE `Grabacion` ADD UNIQUE INDEX `idexterno` (`idexterno`);
ALTER TABLE `Archivo` ADD UNIQUE INDEX `idexterno` (`idexterno`);


ALTER TABLE `Reunionvideoconferencia` CHANGE COLUMN `urljoin` `urljoin` VARCHAR(1024) NOT NULL AFTER `idsistemaexterno`;
ALTER TABLE `Reunionvideoconferencia` CHANGE COLUMN `urlstart` `urlstart` VARCHAR(1024) NOT NULL AFTER `urljoin`;
ALTER TABLE `Grabacion` CHANGE COLUMN `playurl` `playurl` VARCHAR(1024) NOT NULL AFTER `idexterno`;
ALTER TABLE `Archivo` CHANGE COLUMN `url` `url` VARCHAR(1024) NOT NULL AFTER `grabacionId`;
```
