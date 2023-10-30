Para desplegar una aplicación web Java que utiliza Maven y es monolítica como lo es PetClinic (nuestra aplicación) en Microsoft Azure y ponerla en producción hay varios servicios y opciones que se pueden considerar teniendo en cuenta que se debe tener disponible la aplicación 24 horas al día los 365 días del año, que cuenta con 10000 usuarios concurrentes y que cuenta con un enfoque a Alemania. A continuación, proporcionaremos una estimación financiera de los servicios que definimos usar y el funcionamiento de cada uno: 
Antes de la estimación, todos los precios y servicios serán proporcionados por el servidor de Germany West Central

**Azure Virtual Machines(VM):**
Lo primero que debemos tener en cuenta es que debemos tener un lugar para poder alojar la aplicación, al ser una aplicación “sencilla” y robusta, estimamos que con 5 máquinas virtuales A2 v2 de 2 núcleos, 4 GB de ram y almacenamiento de 20 gigas, cubriría todas las necesidades diarias que supone el mantenimiento de la aplicación.

**Azure Container Registry: **
Para hacer la gestión de las imágens para subirlas a las máquinas virtuales, tenemos pensado el uso de 1 registro por mes y con un nivel estándar.

**Azure Monitor: **
Esta se usará para monitorear y solucionar problemas en tiempo real.

Para el manejo de la aplicación con un despliegue continuo usando los servicios web de Azure, se tendría que invertir mensualmente unos $474.50 por parte de las máquinas virtuales, $548.49 de la base de datos, $20 del container Registry y $47.53 al monitoreo de Azure, todo esto para un total de **090.52** dólares.
