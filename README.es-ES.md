

Este trabajo se basa en:

PlexRedirect : https://github.com/ITRav4/PlexRedirect

PLPP - Plex Library Presenter https://forums.plex.tv/discussion/218740/beta-release-php-library-presenter-for-plex-plpp-v0-8-beta

PlexPY (principalmente la API): https://github.com/drzoidberg33/plexpy

PlexFeed v1.4 forums.plex.tv/discussion/221995/rel-plexfeed-whats-most-recent-php-script-v1-4#latest

Características:

- Interfaz atractiva

- Personalización sencilla

- Instalación fácil

Requisitos:

- Servidor web para ejecutar php

- plexpy - https://github.com/drzoidberg33/plexpy

- php gd y curl habilitados en tu PHP.ini

Instalación:

Descarga PlexPY e instálalo (enlace anterior)

chmod 777 /inc

chmod 777 /plex_db/config

chmod 777 /plex_db/cache

obtén una API de plexpy. Ve a Settings > Access Control > marca "enable API" y haz clic en "Generate". Copia la API en el portapapeles.

obtén una API de tvdb

abre lo siguiente:

inc/config.php y proporciona la información
$apikey = "YOUR_PLEXPY_API_KEY";

$plexpy_url = "YOUR_PLEX_PY_URL"; //puedes usar puertos también, ej: 192.168.1.33:8181 o el puerto en que lo estés ejecutando

$section_id_movies = ""; //id de sección. abre una película en plex>obtener info>ver xml y busca librarySectionID

$section_id_shows = "2"; //id de sección de plex para series de tv, puede ser 1.2.3.4.5.6 etc

$tvdb_api = "TV DB API";

inc/dash_config.php y proporciona la información

$servername = "[SERVERNAME]"; // título del servidor

$home_www_addr = "http:/SERVER.COM"; //tu nombre de dominio sin la "/"

$server_address = "http://plex.SERVERNAME.COM/"; //dirección del servidor plex

$plex_requests_addr = "http://pr.SERVERNAME.COM"; // dirección de plex requests, también puedes usar puertos

$plex_recently_addr_movies = "$home_www_addr/plex_dash/plex_db/index.php?item=1&type=library&filter=recentlyAdded";

$plex_recently_addr_music = "$home_www_addr/plex_dash/plex_db/index.php?item=3&type=library&filter=recentlyAdded";

$plexpy_addr = "http://plexpy.servername.com"; //dirección de plexpy, también puedes usar puertos

$plexdb_addr = "$home_www_addr/plex_dash/plex_db/"; //no cambies esto

$plex_description = "Más de 500 películas, 20 series de TV y mucha música (147 artistas).";

$user_mail = "mail@gmail.com"; //tu correo electrónico

$server_ip = "'192.168.1.58'"; //ejemplo: "'plex.servername.com'" o "'192.168.2.554'" 

//si plex está mapeado a un dominio específico, usa el puerto 80

//de lo contrario, simplemente especifica el puerto configurado para acceso externo

$server_port = "32400"; //puerto predeterminado de plex: 32400

//¿habilitar películas recientes? - 5 Películas Recientes

//ESTABLECER EN TRUE O FALSE

$enable_movies = TRUE;

//¿habilitar series de TV recientes? - 5 Series de TV Recientes

//ESTABLECER EN TRUE O FALSE

$enable_tvshows = TRUE;

//¿habilitar recientemente agregados? - Contenido Más Reciente

//ESTABLECER EN TRUE O FALSE

$enable_added = TRUE;

plex_db/config/usersettings.json y proporciona la información

"title": "[servername] - Media Library", //reemplaza [servernname] con el nombre de tu servidor

"admin_password": "yourpasswordhere", //simplemente elige una contraseña o déjala así. en caso de que decidas editar la contraseña, será requerida por plex_db/settings_deny.php. por si acaso eres demasiado vago para editar la configuración manualmente

plex_db/config/plexserver.json y proporciona la información

"useSSL": 0,

"server": "SERVERIP", //IP del servidor plex

"scheme": "http",

"domain": "SERVERIP",// ip o dominio del servidor plex

"port": 32400, //puerto del servidor plex

"username": "plexuser", //nombre de usuario de plex.tv

"password": "plexpass" //contraseña de plex.tv

plex_db/config/general.json y proporciona la información

"script_name": "[SERVERNAME] - Media Library", //reemplaza [] con el nombre de tu servidor
