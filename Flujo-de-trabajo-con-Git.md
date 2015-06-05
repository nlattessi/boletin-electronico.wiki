1. Volver al master de donde estes:
    * `git checkout master`

2. Actualizar por si el resto toco algo:
    * `git pull origin master`

3. Crear el branch nuevo:
    * `git checkout -b nombreDelBranch`

4. [Opcional] Parar chequear las diferencias meintras vamos agregandolas:
    * `git diff ruta/del/file/nombreArchivo.php`

5. Agregar lo que hay q subir:
    * `git add ruta/del/file/nombreArchivo.php`

6. Commitear con un mensaje los cambios:
    * `git commit -m "mensaje de lo q voy a subir"`

7. Subirlo a GitHub:
    * `git push origin nombreDelBranch`

8. Entrar a GitHub y crear el pull request:
    * Ir a: [https://github.com/nlattessi/boletin-electronico/pulls](https://github.com/nlattessi/boletin-electronico/pulls)
    * Darle a: `New pull request`
    * De la lista q sale, elegir el branch correspondiente.
    * Darle a `Create pull request`

9. Esperas que alguien del resto del equipo lo revise y lo mergee. O si es urgente hacerlo uno mismo.