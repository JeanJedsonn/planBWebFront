Consultas Juegos

- Resumen (juegos.html)
  - get juegos (10, 25,50,100)
  - get juegos where (buscar)
  - delete juegos where (id)

- Crear (form_juego.html)
  - post (titulo, img)

- Editar (form_juego.html)
  - get juegos where (id)
  - put (titulo,img)
  - delete juegos where (id)

Consultas Opciones

- Get opciones (todas)
- delete Opciones where (id)
- post (categoria,valor)
- put (categoria,valor)

Consultas Clientes

- Resumen (clientes.html)
  - Get para mostrar la tabla con los primeros 10,25,50 o 100 clientes
    {
    [
    "id": 1,
    "red": "instagram"
    "nombre": "usuario1",
    "telefono": "0424-000-0000,
    "correo": "algo@mail.com",
    "notas": "un texto largo"
    ],
    }
  - Get para filrar y mostrar en la tabla los resultados de la busqueda
    [
    {
    "id": 1,
    "red": "instagram",
    "nombre": "usuario1",
    "telefono": "0424-000-0000",
    "correo": "algo@mail.com",
    "notas": "un texto largo"
    },
    {
    "id": 2,
    "red": "facebook",
    "nombre": "usuario2",
    "telefono": "0412-111-1111",
    "correo": "otro@mail.com",
    "notas": "cliente frecuente"
    }
    ]
- Crear (form_clientes.html)
  - Get para mostrar la lista de redes sociales disponibles
    {

    }

  - Post (nombre,telefono,correo,notas,redSocial[el string, no el id] )
    - Get redesSociales (todas)

- Editar (form_clientes.html)
  - Get clientes where (buscar)
  - Get redesSociales (todas)
  - Put (nombre,telefono,correo,notas,redSocial[el string, no el id] )
  - Delete clientes where id
