Welcome to the PowerBI wiki!


## Paso 1: Crear tu proyecto Power BI local

- Abre Power BI Desktop.
- Crea un nuevo reporte o proyecto.
- Guarda el proyecto en una carpeta local, por ejemplo:  
  `C:/Users/tuusuario/Documents/PowerBI`

---

## Paso 2: Inicializar Git en la carpeta del proyecto

1. Abre la terminal o consola (cmd, PowerShell o Git Bash).
2. Navega a la carpeta del proyecto:

   ```bash
   cd C:/Users/tuusuario/Documents/PowerBI
````

3. Inicializa Git:

   ```bash
   git init
   ```

4. Mensaje esperado:

   ```
   Initialized empty Git repository in C:/Users/tuusuario/Documents/PowerBI/.git/
   ```

   > **Nota:** Este mensaje no es un error, solo indica que Git se ha inicializado correctamente.

---

## Paso 3: Verificar el estado de los archivos

Ejecuta:

```bash
git status
```

Mensaje típico:

```
On branch master
No commits yet
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        archivo1.pbix
        carpeta_datos/
```

> Esto significa que Git detecta archivos que aún no están siendo versionados.

---

## Paso 4: Agregar archivos para seguimiento

Para agregar todos los archivos:

```bash
git add .
```

O agregar archivos específicos:

```bash
git add archivo1.pbix
```

---

## Paso 5: Crear el primer commit

```bash
git commit -m "Primer commit: agrego proyecto Power BI y archivos relacionados"
```

Mensaje esperado:

```
[master (root-commit) abc1234] Primer commit: agrego proyecto Power BI y archivos relacionados
 5 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 archivo1.pbix
```

---

## Paso 6: Crear un repositorio remoto en GitHub

* Ve a [https://github.com/](https://github.com) y crea un nuevo repositorio con el nombre `PowerBI`.
* No agregues README ni `.gitignore` ni licencia, para evitar conflictos.

---

## Paso 7: Conectar tu repositorio local con GitHub

Ejecuta:

```bash
git remote add origin https://github.com/tuusuario/PowerBI.git
```

> **Error común:** Si ya ejecutaste este comando antes, te puede salir:
> `fatal: remote origin already exists.`
> En ese caso, usa:
> `git remote set-url origin https://github.com/tuusuario/PowerBI.git`

---

## Paso 8: Subir tus cambios a GitHub

```bash
git push -u origin master
```

### Error común: Autenticación fallida

Si ves:

```
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/tuusuario/PowerBI.git/'
```

Esto pasa porque GitHub ya no acepta contraseñas normales para autenticación desde la consola.

---

## Paso 9: Solución para la autenticación con Token Personal de Acceso (PAT)

1. Entra a [https://github.com/settings/tokens](https://github.com/settings/tokens)
2. Crea un nuevo token con permisos `repo`.
3. Cuando hagas `git push`, usa tu usuario GitHub y en lugar de la contraseña pega el token generado.
4. Para que Git recuerde el token y no lo pida cada vez, ejecuta:

   ```bash
   git config --global credential.helper manager-core
   ```

---

## Paso 10: Verificar que todo está en GitHub

* Entra a tu repositorio en GitHub.
* Deberías ver todos tus archivos subidos.

---

## Paso 11: (Opcional) Crear un archivo README.md

Puedes crear un archivo `README.md` para documentar tu proyecto:

```markdown
# Proyecto Power BI

Este repositorio contiene un mini proyecto realizado en Power BI Desktop y versionado con Git.

## Contenido

- Archivos .pbix
- Datos
- Reportes

## Pasos realizados

1. Creación del proyecto en local.
2. Inicialización de Git.
3. Primer commit.
4. Creación y conexión a repositorio remoto.
5. Push al repositorio remoto en GitHub.
```

Luego:

```bash
git add README.md
git commit -m "Agrego README"
git push
```

