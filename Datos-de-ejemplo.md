# Script para agregar datos de prueba

Los datos se prueba se agregan solo en las tablas Reunionvideoconferencia, Ocurrrencia, Grabacion y Archivo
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