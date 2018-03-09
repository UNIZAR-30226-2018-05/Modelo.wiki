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

_[...]_

## cierzo.modelo.interfaces.user
**Extiende cierzo.modelo.interfaces.person**

Clase del objeto User. Objeto con la información de un usuario.

### User(id: String, name: String, bio: String, username: String, mail: String, friends: List<String>)
_[...]_