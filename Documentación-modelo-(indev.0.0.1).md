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
* limit: Número máximo de canciones que tiene cada página.


### fetchPlaylistByOwner(owner: User, pag: Int, limit: Int) : List<SongList>

Consigue de la API las Playlist de un usuario concreto y crea con ellas un objeto List<SongList>.
* owner: Propietario de las playlist a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de canciones que tiene cada página.


### fetchPlaylistById(id: String, pag: Int, limit: Int) : SongList
Consigue de la API las Playlist con un Id concreto y crea con ellas un objeto SongList.
* id: Id de la playlist a buscar.
* pag: Página de la lista a conseguir.
* limit: Número máximo de canciones que tiene cada página.


### createPlaylist(name: String, description: String)
Añade a la BD una playlist nueva
* name: Nombre de la playlist a crear.
* description: Descripción de la playlist a crear.
_[...]_

## cierzo.modelo.interfaces.user
**Extiende cierzo.modelo.interfaces.person**

Clase del objeto User. Objeto con la información de un usuario.

### User(id: String, name: String, bio: String, username: String, mail: String, friends: List<String>)
_[...]_