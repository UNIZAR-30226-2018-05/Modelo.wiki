# Documentación indev.0.0.1
***

A continuación aparece la documentación de las interfaces de modelo de acuerdo al contenido de la release [indev.0.0.1](https://github.com/UNIZAR-30226-2018-05/Modelo/tree/indev.0.0.1)

**IMPORTANTE: Versión preliminar de la interfaz. Susceptible a cambios importantes.**

***

## cierzo.modelo.interfaces.facade

Clase con los métodos a llamar por las vistas para conseguir la información del servidor.

### fetchArtistSongs(artist: Artist, pag: Int, limit: Int): SongList

Consigue de la API las canciones de un Artista concreto y crea con ellas un objeto SongList.
* artist: Objeto con los datos del artista del que se quieren conseguir las canciones.
* pag: Página de la lista a conseguir.
* limit: Número máximo de canciones que tiene cada página.


### fetchGenresSongs(genre: String, pag: Int, limit: Int) : SongList

Consigue de la API las canciones de un Genero concreto y crea con ellas un objeto SongList.
* genre: Objeto con los datos del genero del que se quieren conseguir las canciones.
* pag: Página de la lista a conseguir.
* limit: Número máximo de canciones que tiene cada página.


### fetchSongsByName(name: String, pag: Int, limit: Int) : SongList

Consigue de la API las canciones que se titulan name y crea con ellas un objeto SongList.
* name: Nombre de la cancion/ canciones a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de canciones que tiene cada página.


### fetchSongById(id: String) : Song

Consigue de la API la cancion con el id y crea con ellas un objeto Song.
* id: Id de la cancion a buscar.


### fethSongFile(id: String): File

Consigue de la API el fichero de la cancion con el id y crea con ellas un objeto File.
* id: Id de la cancion a conseguir.


### fetchPlaylistByName(name: String, pag: Int, limit: Int) : List<SongList>

Consigue de la API las Playlist con un nombre concreto y crea con ellas un objeto List<SongList>.
* name: Nombre de las playlist a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de playlists que tiene cada página.


### fetchPlaylistByOwner(owner: User, pag: Int, limit: Int) : List<SongList>

Consigue de la API las Playlist de un usuario concreto y crea con ellas un objeto List<SongList>.
* owner: Propietario de las playlist a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de playlists que tiene cada página.


### fetchPlaylistById(id: String, pag: Int, limit: Int) : SongList
Consigue de la API las Playlist con un Id concreto y crea con ellas un objeto SongList.
* id: Id de la playlist a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de playlists que tiene cada página.


### createPlaylist(name: String, description: String)
Añade a la BD una playlist nueva
* name: Nombre de la playlist a crear.
* description: Descripción de la playlist a crear.


### updatePlaylist(id: String, songList: SongList, name: String, description: String)
Actualiza en la BD la playlist que posee el ID 
* id: Id de la playlist que se quiere actualizar.
* songList: El nuevo conjunto de canciones que se quiere enviar.
* name: Nombre de la playlist a actualizar.
* description: Descripción de la playlist a crear.


### deletePlaylist(id: String): Int
Elimina en la BD la playlist que posee el ID y devuelve un Entero
* id: Id de la playlist que se quiere eliminar.


### addSongToPlaylist(idList: String, idSong: String)
Añade una canción a una playlist
* idList: Id de la playlist a la que se quiere añadir la canción.
* idSong: Id de la cancion que se quiere añadir a la playlist.


### deleteSongFromPlaylist(idList: String, idSong: String)
Elimina una canción de una playlist
* idList: Id de la playlist a la que se quiere quitar la canción.
* idSong: Id de la canción que se quiere quitar de la playlist.


### fetchProfileByName(name: String, pag: Int, limit: Int) : List<User>
Consigue de la API los usuarios con un nombre concreto y crea con ellos un objeto List<User>.
* name: Nombre del usuario o los usuarios a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de usuarios que tiene cada página.


### fetchProfileByUsername(username: String, pag: Int, limit: Int) : User
Consigue de la API el usuario con un username concreto y crea con el un objeto User.
* username: Username del usuario a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de usuarios que tiene cada página.


### fetchProfileById(id: String, pag: Int, limit: Int) : User
Consigue de la API el usuario con un id concreto y crea con el un objeto User.
* id: ID del usuario a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de usuarios que tiene cada página.


### signupUser(user: User)
Registra un nuevo usuario en la BD
* user: Usuario a registrar.


### loginUser(user: User)
Login un usuario en la BD
* user: Usuario a hacer login.


### logoutUser(user: User)
Logout un usuario en la BD
* user: Usuario a hacer logout.


### followUser(idUser: String)
Seguir un usuario en la BD
* idUser: Usuario a seguir.


### unfollowUser(idUser: String)
Dejar de Seguir un usuario en la BD
* idUser: Usuario a dejar de seguir.


### myAccountInfo(idUser: String): User
Obtiene de la API la informacion de un usuario y la mete en un objeto del tipo User
* idUser: Usuario a obtener información.


### updateAccountInfo(idUser: String, user: User)
Actualiza la información de un usuario
* idUser: Usuario a actualizar información.
* user: Nueva información del usuario.


### deleteAccount(idUser: String)
Elimina un usuario del sistema
* idUser: Usuario a eliminar.


### updateCredentialsAccount(idUser: String, user: User)
Actualiza las credenciales de un usuario
* idUser: Usuario a modificar las credenciales.
* user: Nuevas credenciales del usuario.


### fetchSongMoment(): Song
Obtiene de la API a ultima cancion escuchada y el momento en el que se ha quedado y lo mete en un objeto de la clase Song

### saveSongMoment(idUser: String, playList: SongList, song: Song, time: Int)
Almacena en la BD la cancion que estas escuchando y en que momento de esta se encuentra
* idUser: ID del usuario que esta escuchando.
* playList: Playlist en la que esta escuchando la canción.
* song: Canción que esta escuchando.
* time: Tiempo en el que esta escuchando.
_[...]_

## cierzo.modelo.interfaces.Album
**Extiende cierzo.modelo.interfaces.SongListWithImage**

Intefaz del objeto Album. Objeto con la información de un álbum representado como una lista de canciones con una imagen de portada y artista.

_Cada parámetro tiene su método get._

### Album(name: String, songs: List<Song>, image: String, creationDate: Date, artist: Artist)
* name: Nombre del álbum.
* songs: Lista de canciones en el álbum.
* image: ¿URL? de la caratula del álbum.
* creationDate: Fecha de publicación del álbum.
* artist: Artista que publica el álbum (solo 1).

## cierzo.modelo.interfaces.Artist
** Extiende cierzo.modelo.interfaces.Person**

Interfaz del objeto Artist. Objeto con la información de un artista. Los grupos son considerados como un artista.

_Cada parámetro tiene su método get_

### Artist(id: String, name: String, bio: String, albums: List<Album>, songs: List<Song>, image: String)
* id: ID del artista.
* name: Nombre del artista.
* bio: Información biográfica del artista.
* albums: Lista de álbumes publicados por el artista.
* songs: Lista de canciones publicadas por el artista.
* image: Imagen del artista.

## cierzo.modelo.interfaces.Person

Interfaz Person. Interfaz que agrupa los elementos comunes de personas como usuarios y artistas. Se recomienda su uso para tratar de igual manera listas de canciones y álbumes.

_Cada parámetro tiene su método get_

### Person(id: String, name: String, bio: String)
* id: ID.
* name: Nombre.
* bio: Información biográfica.

## cierzo.modelo.interfaces.Song

Interfaz del objeto Song. Objeto con la información de una canción.

_Cada parámetro tiene su método get_

### Song(id: String, name: String, length: Int, author: List<Artist>, genre: String, album: Album, image: String)
* id: ID de la canción.
* name: Título de la canción.
* length: Longitud en segundos de la canción.
* author: Lista de autores de la canción.
* genre: Género al que pertenece la canción.
* album: Álbum al que pertenece la canción.
* image: ¿URL? de la caratula de la canción.

## cierzo.modelo.interfaces.SongList

Interfaz SongList. Interfaz que agrupa el funcionamiento de las listas de canciones.

_Cada parámetro tiene su método get_

### SongList(name: String, songs: List<Song>, creationDate: Date, description: String, owner: User?)
* name: Nombre de la lista.
* songs: Canciones en la lista.
* creationDate: Fecha de creación de la lista.
* description: Descripción de la lista.
* owner: Creador de la lista. **Puede ser null**.

## cierzo.modelo.interfaces.SongListWithImage
** Extiende cierzo.modelo.interfaces.SongList

Interfaz SongListWithImage. Interfaz que agrupa las listas de canciones con imagen/carátula/portada.

_Cada parámetro tiene su método get_

### SongListWithImage(name : String, songs : List<Song>, creationDate : Date, image : String)
* name: Nombre de la lista.
* songs: Canciones en la lista.
* creationDate: Fecha de creación de la lista.
* description: Descripción de la lista.

## cierzo.modelo.interfaces.User
** Extiende cierzo.modelo.interfaces.Person

Interfaz del objeto User. Objeto con la información de usuario.

_Cada parámetro tiene su método get_

### User(id: String, name: String, bio: String, username: String, mail: String, friends: List<User>)
* id: ID.
* name: Nombre.
* bio: Información biográfica.
* username: nickname del usuario.
* mail: Correo electrónico del usuario.
* friends: Lista de amigos del usuario.

***
***

Cambios previstos para la próxima versión:
- Song: Cambiar lenght por length.
- SongList, SongWithImage: Estudiar el manejo de las imágenes y owners de las listas. Posible nueva clase SongListWithOwner o eliminación de SongWithImage para añadirlo como parámetro nullable.
- SongListWithImage: El constructor dice SongList en vez de SongListWithImage. Falta owner y description.
- Revisar: Objetos con listas de objetos. Puede dar a objetos muy pesados.
***
