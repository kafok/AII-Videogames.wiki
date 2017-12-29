# Requisitos de información
* **Juego:** El sistema debe almacenar un juego, el cual se desea guardar su título, descripción, lista de imágenes o vídeos. Además este tendrá una lista de **categorías** a las que pertenece y una lista de **plataformas** que venden el juego.
* **Categoría:** El sistema debe almacenar una categoría la cual tendrá un nombre y una lista de **juegos** que pertenecen a ella.
* **Plataforma:** Una plataforma es una página de donde se obtuvieron los juegos, esta debe tener un nombre y una imagen.
* **Usuario:** Los usuarios tendrán su nombre y contraseña además de poder realizar valoraciones positivas o negativas a los juegos.
* El sistema deberá dejar constancia para cada plataforma a la que pertenezca un juego almacenando su link en dicha plataforma y su precio en la misma.

Para popular la base de datos se hará scraping de varias plataformas obteniendo los juegos de la misma y las valoraciones de los usuarios a cada juego. Para almacenar usuarios se tomará de contraseña su mismo nombre, esto es necesario para realizar correctamente el sistema de recomendaciones.

# Requisitos funcionales
* En la página de inicio debe salir un listados con los juegos mejor valorados de la página, una barra de navegación con las categorías y en caso de estar logueado un listado al principio de juegos recomendados a dicho usuario.
* El sistema debe ser capaz de mostrar resultados de búsquedas por texto en el título y descripción de los juegos, además de filtrarlos por precios, plataformas y categorías.
* En la página de visualización de un juego debe mostrarse sus imágenes y vídeos, titulo, descripción, listado de precios ordenados por plataformas y link a cada plataforma. Además debe mostrarse un listado de los usuarios que han valorado el juego y otro listado de juegos parecidos.
* Un usuario puede registrarse en el sistema y loguearse, aparte que puede dar una valoración positiva o negativa a cada juego.