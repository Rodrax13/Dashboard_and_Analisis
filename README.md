# Dashboard_and_Analisis

 	README – Proyecto 1. Dashboard & Análisis de Datos


********Dashboard & Análisis de Datos********

Este Dashboard y análisis esta realizado con un conjunto de datos que refleja los incidentes en la ciudad de Los Ángeles desde 2020 hasta un periodo reciente. Estos datos han sido transcritos de informes delictivos originales.


********Descripción del Proyecto********

•	Extracción del informe en bruto desde Crime Data from 2020 to Present .csv No me permite adjuntar el archivo original de la fuente de datos por el peso, pero esla indicada en el link https://catalog.data.gov/dataset/crime-data-from-2020-to-present

•	Importación a Excel desde consultas y cargado en tabla

•	Debido a que la base de datos contiene 1.004.991 registros y es demasiado grande y no podía subirlo al repositorio de GitHub, he decidido para el ejercicio quedarme con los incidentes ocurridos en el segundo semestre de 2024.


********Interpretación y evaluación de los campos del informe********

•	“DR_NO”  es el campo Id (sin duplicados) comprobado mediante un CONTAR.SI en columna “Duplicados” sin obtener valores mayores que 1
=CONTAR.SI(A:A;[@[DR_NO]])

•	“Date Rptd” es la fecha en la que se reportó el crimen, aparentemente con formato de fecha pero se trata de un string mm/dd/yyyy hh:mm:ss “AM” con la parte de hora siempre con un 12:00:00 debido a un posible batch que utilicen (por lo que no es una hora útil), además la parte que si es fecha del string tiene formato americano, por lo que he descartado un =entero() y he optado por extraer el día, mes y año concatenándolos delimitados por “/” y aplicando un =fechanumero para convertir su formato. 

=FECHANUMERO(CONCATENAR(EXTRAE([@[Date Rptd]];4;2);"/";EXTRAE([@[Date Rptd]];1;2);"/";EXTRAE([@[Date Rptd]];7;4)))

•	“DATE OCC” es la fecha en la que ocurrió el suceso, he seguido el mismo proceso que con la columna anterior.

•	“TIME OCC” es la hora en la que ocurrió el suceso, al tratarse de un int que puede variar de 1 a 4 cifras que determinan, por ejemplo: 845 =8:45 o 1240=12:40, he optado por anidar un =si + largo para concatenar según su longitud “0” a la izquierda hasta completar el formato “nnnn” y “:” para que con un =horanumero de hh:mm convertirlo en una hora con formato valido.

=HORANUMERO(CONCATENAR(IZQUIERDA(SI(LARGO([@[TIME OCC]])=3;CONCATENAR(0;[@[TIME OCC]]);SI(LARGO([@[TIME OCC]])=2;CONCATENAR(0;[@[TIME OCC]]);SI(LARGO([@[TIME OCC]])=1;CONCATENAR(0;[@[TIME OCC]]);[@[TIME OCC]])));2);":";DERECHA(SI(LARGO([@[TIME OCC]])=3;CONCATENAR(0;[@[TIME OCC]]);SI(LARGO([@[TIME OCC]])=2;CONCATENAR(0;[@[TIME OCC]]);SI(LARGO([@[TIME OCC]])=1;CONCATENAR(0;[@[TIME OCC]]);[@[TIME OCC]])));2)))

•	Adicional a lo anterior se me ha ocurrido generar otra columna, con el tramo horario utilizando un =hora sobre el campo anterior transformado, para simplificar más adelante el análisis de posibles patrones.
=HORA([@[Hora_Ocurrido]])

•	Además de otra columna que nos permita categorizar si es un crimen “Diurno” o “Nocturno”, con un =si + y() para acotar los intervalos definidos como día y noche.

=SI(Y([@[Tramo_Horario]]<21;[@[Tramo_Horario]]>7);"Diurno";"Nocturno")

•	Las siguientes columnas plantean una relación entre un código de “AREA” y el “AREA NAME”, lo mismo sucede para el código del delito “Crm Cd” y “Crm Cd Desc” (description).

•	“Mocodes” no va a tener especial relevancia ya que es un código de modus operandi del criminal que no se describe en el propio informe.

•	“Vict Age” es la edad de la víctima, he encontrado datos incoherentes como “0, -1. -2 -3 y -4” que he reemplazado por “” .

=SI([@[Vict Age]]="";"Desconocido";SI([@[Vict Age]]>=18;"Mayor de edad";"Menor de edad"))

•	“Victim Sex” nos aporta datos cualitativos sobre el género y etnia de la víctima, se han reemplazado los valores “ ” por “Desconocido”, haciendo un filtrado de las columnas por (vacías) y utilizando el comando Selección de celdas visibles para con cntrl+enter reemplazar los null.  Y reemplazo de “M” por “Hombre”, “F” por “Mujer” y “X” / “H” por “Desconocido”

•	“Vict Descent” es la raza o etnia de la víctima, he generado una tabla identificativa del código:
 
Código	Significado
A	Otro asiático
B	Persona negra / afrodescendiente
C	Chino
D	Camboyano
F	Filipino
G	De Guam
H	Hispano / Latino / Mexicano
I	Nativo americano / Nativo de Alaska
J	Japonés
K	Coreano
L	Laosiano
O	Otro
P	Isleño del Pacífico
S	Samoano
U	Hawaiano
V	Vietnamita
W	Blanco
X	Desconocido
Z	Indio asiático (de India)

Y utilizando la formula índice + coincidir para buscar el relacionado y en caso de error por valor en “ “ que ponga “Desconocido”

=SI.ERROR(INDICE(Analisis!$D$1:$E$20;COINCIDIR([@[Vict Descent]];Analisis!$D$1:$D$20;0);2);"Desconocido")

•	“Premis Cd” Código numérico que identifica el tipo de lugar donde ocurrió el incidente.

•	“Premis Desc” Descripción textual del lugar asociado al código.

•	“Weapon Used Cd” Código numérico que identifica el arma involucrada. Puede ser interesante analizar el tipo de arma, al tener una amplia referencia de códigos y descripciones, he identificado que se utilizan por centenas distintas categorías de arma, he agrupado por categorías desde el campo de Weapon Used Cd, utilizando una tabla de referencias:

Weapon Used Cd	Categoría de arma
1	Armas de fuego
2	Armas cortantes o punzantes
3	Objetos contundentes
4	Armas personales / Fuerza
5	Objetos peligrosos / improvisados

Utilizando la siguiente formula que como alternativa al común BUSCARV para intentar ganar eficiencia a través de las fórmulas índice y coincidir para fila y columna sobre el rango de la tabla, extrayendo con izquierda el primer carácter del código y convirtiéndolo a numero para localizar la referencia correcta de “Categoría de arma”.

=SI.ERROR(INDICE(Analisis!$A$1:$B$6;COINCIDIR(VALOR.NUMERO(IZQUIERDA([@[Weapon Used Cd]];1));Analisis!$A$1:$A$6;0);COINCIDIR("Categoría de arma";Analisis!$A$1:$B$1;0));"Desconocido")

•	“Weapon Desc” Descripción textual del arma.

•	“Status” Código Describe el estado del caso.

•	“Status Desc” Descripción en texto del estado del caso. A través otra tabla de referencias para convertir el valor inicial de la base de datos a texto en español que se identifique mejor con la situación del caso, “LAPD” es Departamento de Policía de Los Ángeles, tabla:

Status Desc	Estado del Caso
Adult Arrest	Adulto Arrestado LAPD
Adult Other	Adulto Arrestado Otra Agencia
Invest Cont	Investigación en curso
Juv Arrest	Joven Arrestado LAPD
Juv Other	Joven Arrestado Otra Agencia
UNK	Desconocido

Utilizando formula similar a las anteriores para la búsqueda de la referencia en la tabla.

=INDICE(Analisis!$A$14:$B$20;COINCIDIR([@[Status Desc]];Analisis!$A$14:$A$20;0);2)

•	“Crm Cd 1, Crm Cd 2, Crm Cd 3, Crm Cd 4” Códigos que representan los delitos asociados al incidente (principal y adicionales).

•	“LOCATION”  Dirección o ubicación textual donde ocurrió el crimen.

•	“Cross Street” Calle transversal o intersección más cercana.

•	“LAT” Coordenada geográfica de latitud del incidente.

•	“LON” Coordenada geográfica de longitud del incidente.

Se ha realizado en la hoja “Analisis” una pizarra que contiene las tablas de referencias y todas las tablas dinámicas de los gráficos del DB. 

Se han ordenado valores en las tablas para permitir que en la visualización tengamos mas a la vista los puntos de mayor volumen, orden de horas según transcurso del día o fechas según la línea temporal.

En el caso de las segmentaciones de datos se ha cuidado que cada una filtre todos los datos visibles salvo su propia tabla/grafico para evitar que el uso de los filtros deje una visualización poco estética del DB.

También por ejemplo en las áreas se ha configurado la segmentación y grafico para evitar que los datos se muevan de posición y se mantengan alineados con su respectiva zona, que muestre siempre todos los nombres y queden en el mismo orden alfabético.

Las macros se han grabado con referencias que permiten el uso sin problema por como estemos situados dentro del libro y que preserven un formato numérico con separador de miles y sin decimales, mientras que en el caso de los porcentajes se visualicen con un formato porcentual entero.


  ********Estructura del Proyecto********

•	ETL de dataset mencionado anteriormente
•	EDA y reconociendo campos clave para el análisis
•	Resumen de la información mediante tablas dinámicas
•	Desarrollo de plantillas para el Dashboard
•	Generar Dashboard interactivo y dinámico
•	Conexiones con las segmentaciones de datos
•	Grabación de macro para aplicar vista en valores numéricos o en porcentajes.
•	Resultados y conclusiones


 ********Instalación y Requisitos********

•	Excel


********Resultados y Conclusiones********

•	Se ha planteado el Dashboard de forma que permita al Departamento de Policía de Los Ángeles elaborar un seguimiento diario/mensual de los incidentes ocurridos en toda su jurisdicción o hacer zoom en las distintas áreas.
El grafico/segmentación de dato por área permite identificar rápidamente las que mayor numero de incidentes han trabajado, pudiendo profundizar en los datos de estas para tomar decisiones que permitan mejorar los resultados en las investigaciones, prevención de incidentes, control de procedimientos establecidos por distintas cuestiones.

-	La zona Central, Pacific y Southwest, requieren mayor numero de recursos que otras, Foothill y West Valley son las que menos recursos requieren. Se podría estudiar la posibilidad de bascular recursos entre estas zonas tal vez por proximidad en los horarios de mayor necesidad.

Se puede ver en el grafico principal una evolución temporal de incidentes y como Big numbers los distintos estados de los casos.

-	Durante el final del año 2024 se han conseguido reducir el numero de incidentes, por lo que las campañas de prevención y control de eventos, ya que es una época de incremento de estos por festividades, han tenido éxito y se deben mantener las acciones llevadas a cabo que han impactado en la mejora de estos resultados. 

A continuación, evaluar los tramos horarios en los que se producen mayor numero de incidentes, esto ayudara a dimensionar los equipos de gestión en función a los datos.

-	Se puede analizar que desde las 12:00 a 23:00 requieren más efectivos que otros horarios, con especial atención en los tramos pico como las 12am y en el turno de tarde.
El grafico de Armas utilizadas en los incidentes permite ver si nos encontramos en niveles habituales o si detectamos un incremento alarmarte en determinado valor, como en armas de fuego o punzantes/cortantes, que requieran ampliar la investigación para ver a que se debe y como mitigarlo. Puede haber en alguna zona concreta un repunte de bandas que se caracterice por el uso de estas categorías de arma y haya que implementar planes de acción que controlen el crecimiento de estos incidentes.

La parte del grafico mas amplia que muestra datos de Género, Edad y Etnia, permite establecer un perfil de la victima e identificar patrones concretos, como hombre de entre 20-29 años de etnia China y por lo que haya que vigilar con atención barrios residenciales donde haya mayor población de este tipo de perfil.

Podemos evaluar los distintos datos a través de volumen (utilizando el botón de Valores porcentuales) respecto al total de lo filtrado o por número (botón de Valores numéricos). 

El filtrado y versatilidad del informe permitirá identificar estas áreas de trabajo, cumplimiento de objetivos, y puntos a mejorar a distintas secciones de este departamento de policía.


********Próximos Pasos********

•	Se puede utilizar en un supuesto de querer ampliar la información cargando otros periodos de datos con el mismo formato, las columnas formuladas están en la primera parte del informe, por lo que se pueden pegar los datos de otra extracción en la parte “Blanca” para actualizar todo y visualizar otros periodos.

•	La columna de “Victim Sex” se puede transformar como hice anteriormente en cada cambio de fuente de datos o se podría añadir una columna condicional que nos devuelva el valor deseado para mayor comodidad en la carga. (Solo se hizo así para emplear otras formas de transformación de valores.)


********Contribuciones********

•	Las contribuciones son bienvenidas. Si deseas mejorar el proyecto, por favor abre un pull request o una issue.


********Autores y Agradecimientos********

Rodrigo Higuera Brito | ThePower student | Data analyst | Team leader of reporting
•	GitHub - https://github.com/Rodrax13
•	LinkedIn - https://www.linkedin.com/in/rodrigo-higuera-brito/


¡Muchas gracias!
