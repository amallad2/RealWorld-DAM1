# Requisits funcionals de Conduit 
https://realworld.app.is/

## 1. Perfils d'usuari

3 Rols d'usuari
- Visitant
- Registrat
- Autor


### Pas 1 · Explora Conduit amb tres perfils

Llista per perfil amb tot el que has pogut (i no pogut) fer, amb una captura de pantalla de cada perfil a docs/img/

#### Rol Visitant
Com entro: sense compte

- Puc llegir articles  [captura](img/article.png)
- No puc posar Like a articles, hem redirigeix a la pàgina de Login  [captura](img/like.png)
- Puc cercar pels Tags
- Puc veure comentaris dels articles 
- No puc comentar articles 

#### Rol Registrat
Com entro: Faig el registre i inicio sessió

- Puc crear un article [captura](img/creararticle.png)

#### Rol Autor

## 2. Històries d'usuari

### Rol Visitant

**Acció**: Puc llegir articles\
**Història d'Usuari**: Com a usuari visitant vull llegir articles que hagin escrit altres usuaris registrats

**Acció**: No puc posar Like a articles, hem redirigeix a la pàgina de Login\
**Història d'Usuari**: Com a usuari visitant vull que és puguin veure el nº de likes d'un article però que no pugui posar like i m'envïi a la pàgina d'iniciar sessió.

### Rol Registrat

**Acció**: Puc crear articles\
**Història d'Usuari**: Com a usuari registrat vull crear articles per a que tots tots els rols d'usuari puguin llegir-los\
**Història d'Usuari**: Com a usuari registrat vull crear articles per a que els usuaris registrats puguin comentar-los


## 3. Criteris d'acceptació

Per a cada història escriu un criteri del camí correcte i un d'error (què passa si alguna cosa falla):

**Història d'Usuari**: Com a usuari visitant vull llegir articles que hagin escrit altres usuaris registrats
- Camí correcte: puc llegir qualsevol article clicant a sobre de la pantalla principal https://realworld.app.is/article/why-python-is-overrated
- Camí error: si modifico la URL https://realworld.app.is/article/why-python-is-overratedAAAAAAAAA dona un error Page Not Foung i puc clicar a la capçalera per tornar a l'inici o Home.

**Història d'Usuari**: Com a usuari visitant vull que és puguin veure el nº de likes d'un article però que no pugui posar like i m'envïi a la pàgina d'iniciar sessió.
- Cami correcte: puc veure el nº de likes d'un article només des de la plana principal
- Camí error: si clico al like em redirigeix a la plana d'iniciar sessió

**Història d'Usuari**: Com a usuari registrat vull crear articles per a que tots tots els rols d'usuari puguin llegir-los
- Cami correcte: puc crear articles des del formulari escrivint: Title, About i Content
- Camí error: Si no omplo un d'aquests camps (Title, About o Content) em dona un alert indicant que falta un camp concret


## 4. Requisits Funcionals ( Numera i prioritza )

### Prioritat

**Obligatori**: Sense això l'aplicació no té sentit\
Registre, iniciar sessió, crear i llegir articles

**Desitjable**:  Millora molt l'experiència\
Comentaris, favorits, etiquetes

**Opcional**: Es pot deixar per al final\
Seguir autors i feed personal, paginació

Modificar articles o perfil d'usuari podria estar entre Obligatori i desitjable, pot ser una mica subjectiu on les posem, decidiu entre vosaltres.\
- Obligatori: Els autors han de poder modificar articles per solucionar possibles errades.
- Desitjable: L'usuari seria desitjable que pogues canviar informació del seu perfil

### Requisits Funcionals (RF)

Enumerem tots els requisits funcionals RF

|Codi | Història |Perfil |Prioritat|
| -------- | ------- | -------- | ------- | 
|RF1.1 | Registrar-se a l'aplicació | Visitant |Obligatori |
|RF1.1 | Iniciar sessió | Visitant |Obligatori |
|RF1.2 | Iniciar sessió | Visitant |Obligatori |
|RF1.3 | Llegir articles | Visitant |Obligatori |
|RF1.4 | Llegir comentaris | Visitant |Obligatori |
|RF1.5 | Cercar articles per tags | Visitant |Desitjable |
|RF1.6 | Crear articles | Registrat |Obligatori |
|RF1.7 | Modificar articles | Registrat |Obligatori |
|RF1.8 | Modificar perfil d'usuari | Registrat |Desitjable |


## 5. Contrast amb l'especificació oficial

**Ho farem a classe junt amb el professor**



