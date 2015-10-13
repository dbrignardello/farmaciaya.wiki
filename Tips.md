## Bug de JPA al importar el proyecto
Al importar el proyecto puede no cargar correctamente y no reconocer el módulo de JPA. Si se intenta desactivar y reactivar ocurre un error _null descript_ y es imposible volver a activar el componente. Solución:

1. Desde el Eclipse: Help > Install New Software
2. Agregar y trabajar con el sitio http://download.jboss.org/jbosstools/updates/stable/
3. Buscar "Hibernate" e instalar todo
4. Re-importar el proyecto

## Tabla de usuario
Para rápidamente crear y poblar la tabla usuario utilizar la siguiente sentencia SQL:
`CREATE TABLE 'usuario' (
  'idusuario' int(11) NOT NULL,
  'celular' varchar(255) DEFAULT NULL,
  'direccion' varchar(255) DEFAULT NULL,
  'email' varchar(255) DEFAULT NULL,
  'nombreCompleto' varchar(255) DEFAULT NULL,
  'password' varchar(255) DEFAULT NULL,
  'username' varchar(255) DEFAULT NULL,
  PRIMARY KEY ('idusuario')
);
INSERT INTO 'farmaciaya'.'usuario' (
'idusuario', 
'celular', 
'direccion', 
'email',
'nombreCompleto', 
'password', 
'username'
)VALUES (
'1', 
'1', 
'1', 
'1', 
'1', 
'1234', 
'juan'
);`

## Plugins de Eclipse
Para instalar las herramientas utilizadas como plugins de Eclipse, seguir estos pasos:
* [Checkstyle](http://eclipse-cs.sourceforge.net/#!/install)
* [PMD](http://sourceforge.net/projects/pmd/files/pmd-eclipse/update-site/)
* [EclEmma](http://eclemma.org/installation.html)

## PowerMock + EclEmma
La utilización de la librería de PowerMock ocasiona un resultado (erróneo) de 0% de code coverage en las clases donde se aplique. Un [http://www.notonlyanecmplace.com/make-eclemma-test-coverage-work-with-powermock/](post) en un blog reciente indica como solucionar esto.