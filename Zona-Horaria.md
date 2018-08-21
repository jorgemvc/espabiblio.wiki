## Zona Horaria

Esta distribución está parametrizada para la zona horario correspondiente a México, por cuanto es necesario actualizar dicho parámetro en el archivo [/shared/global_constants.php](../../blob/master/shared/global_constants.php) en la línea 53, cambiar:

`date_default_timezone_set('America/Mexico_City');//jalg`

Por

`date_default_timezone_set('America/Costa_Rica');//jalg`  Por ejemplo

En esta dirección se pueden encontrar los posibles valores a utilizar en la zona horaria

[Listado de zonas horarias admitidas en PHP](http://php.net/manual/es/timezones.php)
