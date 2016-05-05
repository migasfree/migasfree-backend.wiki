1. Utilizaremos **apt-mirror** o similar para hacer un mirror de los repositorios de las distribuciones. Esto nos garantiza la congelación de los paquetes a una fecha. A éste mirror lo llamaremos **repositorio estático**. De esta manera, nos aseguramos el control de las actualizaciones de los paquetes.

2. A los repositorios generados por migasfree los llamaremos **dinámicos**, ya que se configuran de forma dinámica en los cliente en función de la fecha actual y de sus atributos. El cliente de migasfree es el encargado de configurar estos repositorios dinámicos. 

3. Hasta ahora para configurar los repositorios externos a migasfree se realizaba mediante instalación de un paquete. Esto puede ser mejorado si añadimos una tabla en la BD para estos repositorios estáticos, y que sea el propio cliente de migasfree quien los configure. 

4.- Se puede utilizar **apt-cache-ng** o similar  para cachear los paquetes y minimizar el tráfico de red de los clientes. 










