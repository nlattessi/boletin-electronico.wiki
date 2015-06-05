Jugando un poco con los comandos de creación de entidades desde la base.

1. Para crear el Bundle primero:
    * Ir a la carpeta: `{donde_se_instalo_wamp}\www\boletin-electronico`
    * Ejecutar: `php app/console generate:bundle --Namespace=Acme/boletinesBundle --format=yml`

2. Después la introspección de la base:
    * `php app/console doctrine:mapping:import --force boletinesBundle xml`

3. Después estos dos para generar las entidades:
    * `php app/console doctrine:mapping:convert annotation ./src`
    * `php app/console doctrine:generate:entities BoletinesBundle`

***

Opcional:
- Para generar los controllers entidad a entidad: `php app/console doctrine:generate:crud`
