<!-- es: Archivos zip -->
# Zip Archives

Create, extract and inspect zip archives, plus the everyday `tar` commands for comparison. Replace `ARCHIVE`, `DIR`, `FILE` and `DEST` with real names.

`zip` creates and edits archives; `unzip` extracts and lists them. They are separate packages, so a machine can have one without the other. Main `zip` flags: `r` recurse into folders (needed for any folder), `e` encrypt, `x` exclude, `u` update, `d` delete, `s` split. Main `unzip` flags: `d` destination, `l` list, `p` print to stdout, `t` test, `o` overwrite, `n` never overwrite.

Zip or tar:

| Need | Use |
|------|-----|
| Send files to Windows or macOS users | `zip`: opens with a double click |
| Pull one file out of a big archive quickly | `zip`: each file is compressed on its own |
| Edit an archive (add, update or delete files) | `zip` |
| Back up a Linux system keeping owners and permissions | `tar` |
| Smallest size, many similar files | `tar.xz` or `tar.zst` |

The full tar manual is in `tar.md`.

<!-- list: Install zip and unzip | Instalar zip y unzip -->
<!-- es: Instalar zip y unzip en Debian o Ubuntu -->
## Install zip and unzip on Debian or Ubuntu
`sudo apt install zip unzip`

On Fedora use `sudo dnf install zip unzip`; on Arch, `sudo pacman -S zip unzip`.

<!-- list: Zip a folder | Comprimir una carpeta en zip -->
<!-- es: Comprimir una carpeta completa en un zip -->
## Compress a folder into a zip
`zip -r ARCHIVE.zip DIR`

`-r` includes everything inside the folder, hidden files too. Without it the zip only contains an empty folder. If `ARCHIVE.zip` already exists, the files are added to it instead of starting over; delete it first for a clean archive.

<!-- list: Zip several files | Comprimir varios archivos en zip -->
<!-- es: Comprimir varios archivos sueltos en un zip -->
## Compress several files into a zip
`zip ARCHIVE.zip FILE1 FILE2`

Wildcards work too: `zip ARCHIVE.zip *.pdf`. Add `-j` to store only the file names and drop their folder paths.

<!-- list: Zip without the top folder | Zip sin la carpeta superior -->
<!-- es: Comprimir solo el contenido de una carpeta, sin la carpeta superior -->
## Compress only the contents of a folder, without the folder itself
`(cd DIR && zip -r "$OLDPWD/ARCHIVE.zip" .)`

The files land at the root of the zip. Some uploads require this layout, such as AWS Lambda packages and browser extensions. The zip is created in the directory where you run the command.

<!-- list: Zip excluding files | Crear un zip excluyendo archivos -->
<!-- es: Comprimir una carpeta excluyendo archivos o carpetas (logs, node_modules, .git) -->
## Compress a folder excluding files or folders (logs, node_modules, .git)
`zip -r ARCHIVE.zip DIR -x '*.log' '*/node_modules/*' '*/.git/*'`

Keep `-x` after `DIR`, and keep the quotes so the shell does not expand the patterns. In zip patterns `*` also matches `/`, so `*.log` excludes logs at every level.

<!-- list: Zip with maximum compression | Zip con compresión máxima -->
<!-- es: Comprimir una carpeta con el nivel máximo de compresión -->
## Compress a folder with maximum compression
`zip -r -9 ARCHIVE.zip DIR`

Levels go from `-0` (store only, instant) to `-9` (slowest, smallest); the default is `-6`. Use `-0` for photos, videos and files that are already compressed.

<!-- list: Zip keeping symlinks | Zip conservando enlaces -->
<!-- es: Comprimir una carpeta conservando los enlaces simbólicos -->
## Compress a folder keeping symbolic links as links
`zip -r -y ARCHIVE.zip DIR`

Without `-y`, zip follows each link and stores a copy of the file it points to.

<!-- list: Zip with password | Crear un zip con contraseña -->
<!-- es: Comprimir una carpeta con contraseña (cifrado básico, compatible con todo) -->
## Compress a folder with a password (basic encryption, opens everywhere)
`zip -er ARCHIVE.zip DIR`

Asks for the password twice. This is the old ZipCrypto encryption, which can be broken: use it only for casual protection. File names stay visible. Avoid `-P PASSWORD`, which leaves the password in the shell history and process list.

<!-- list: Zip with AES-256 password | Crear un zip cifrado con AES-256 -->
<!-- es: Comprimir una carpeta con contraseña y cifrado AES-256 mediante 7z -->
## Compress a folder with a password and AES-256 (needs 7z)
`7z a -tzip -mem=AES256 -p ARCHIVE.zip DIR`

Strong encryption; install it with `sudo apt install 7zip`. File names stay visible. `unzip` cannot open AES zips: extract them with `7z x ARCHIVE.zip`. The other person may also need 7-Zip or a similar program.

<!-- list: Split a zip into parts | Dividir un zip en partes -->
<!-- es: Comprimir una carpeta en partes de 100 MB -->
## Compress a folder into 100 MB parts
`zip -r -s 100m ARCHIVE.zip DIR`

Creates `ARCHIVE.z01`, `ARCHIVE.z02`... and `ARCHIVE.zip` as the last part. All the parts are needed to extract. Sizes accept `k`, `m`, `g` and `t`.

<!-- list: Join split zip parts | Unir un zip dividido en partes -->
<!-- es: Unir las partes de un zip dividido para poder extraerlo -->
## Join the parts of a split zip so it can be extracted
`zip -s 0 ARCHIVE.zip --out JOINED.zip`

Run it with all the parts in the same folder, then extract with `unzip JOINED.zip`. `unzip` cannot read split archives directly.

<!-- list: Update an existing zip | Actualizar un zip existente -->
<!-- es: Añadir al zip los archivos nuevos y los modificados -->
## Update a zip with new and modified files
`zip -ur ARCHIVE.zip DIR`

Files deleted from `DIR` stay in the zip. To remove them as well and leave an exact mirror, use `zip -r -FS ARCHIVE.zip DIR`.

<!-- list: Delete a file from a zip | Eliminar un archivo del zip -->
<!-- es: Eliminar un archivo de dentro del zip -->
## Delete a file from inside a zip
`zip -d ARCHIVE.zip path/inside/FILE`

Changes the zip itself, not the files on disk. Use the exact path shown by `unzip -l`. To delete a whole folder: `zip -d ARCHIVE.zip 'path/inside/*'`.

<!-- list: Unzip here | Descomprimir un zip aquí -->
<!-- es: Descomprimir un zip en la carpeta actual -->
## Extract a zip here
`unzip ARCHIVE.zip`

Asks before overwriting files. If the zip has a password, it prompts for it. Check the layout first with `unzip -l`, since some zips drop all their files straight into the current folder.

<!-- list: Unzip to another folder | Descomprimir zip en otra carpeta -->
<!-- es: Descomprimir un zip en otra carpeta -->
## Extract a zip into another folder
`unzip ARCHIVE.zip -d DEST`

Creates `DEST` if it does not exist.

<!-- list: Unzip one file | Extraer un solo archivo del zip -->
<!-- es: Extraer un solo archivo del zip -->
## Extract only one file from a zip
`unzip ARCHIVE.zip path/inside/FILE -d DEST`

Keeps the internal folders under `DEST`; add `-j` to drop them. Patterns need quotes: `unzip ARCHIVE.zip '*.conf' -d DEST`.

<!-- list: Unzip overwriting files | Descomprimir sobrescribiendo -->
<!-- es: Descomprimir un zip sobrescribiendo los archivos sin preguntar -->
## Extract a zip overwriting existing files without asking
`unzip -o ARCHIVE.zip -d DEST`

Handy in scripts. Existing files with the same name are lost. Use `-n` instead of `-o` to keep the existing files and extract only the missing ones.

<!-- list: Unzip every zip here | Descomprimir todos los zip -->
<!-- es: Descomprimir todos los zip de la carpeta, cada uno en su propia carpeta -->
## Extract every zip in this folder, each into its own folder
`for z in *.zip; do unzip "$z" -d "${z%.zip}"; done`

`photos.zip` goes into `photos/`, and so on. `unzip *.zip` does not work because the shell expands the names; use `unzip '*.zip'` to extract them all into the current folder.

<!-- list: List zip contents | Listar el contenido del zip -->
<!-- es: Listar el contenido del zip sin descomprimirlo -->
## List zip contents without extracting
`unzip -l ARCHIVE.zip`

Shows size, date and path. For names only: `unzip -Z1 ARCHIVE.zip`. For permissions and compression details: `unzip -Z ARCHIVE.zip`.

<!-- list: Find a file in a zip | Buscar un archivo en el zip -->
<!-- es: Buscar un archivo dentro del zip -->
## Search for a file inside a zip
`unzip -l ARCHIVE.zip | grep FILE`

Gives the exact path needed to extract, read or delete that file.

<!-- list: Read a file without unzipping | Leer un archivo del zip -->
<!-- es: Leer un archivo del zip sin extraerlo al disco -->
## Read a file inside a zip without extracting it
`unzip -p ARCHIVE.zip path/inside/FILE`

Pipe it to `less` or `grep`, or redirect it to a file.

<!-- list: Verify zip integrity | Verificar un zip -->
<!-- es: Comprobar que un zip no esté dañado -->
## Check that a zip is not corrupted
`unzip -t ARCHIVE.zip`

Reads every file and verifies its checksum without writing anything to disk.

<!-- list: Tar: create a tar.gz | Tar: crear un tar.gz -->
<!-- es: Tar: comprimir una carpeta en tar.gz -->
## Tar: compress a folder as tar.gz
`tar -czvf ARCHIVE.tar.gz DIR`

The Linux equivalent of `zip -r`. Keeps permissions, owners and symbolic links.

<!-- list: Tar: create a tar.xz | Tar: crear un tar.xz -->
<!-- es: Tar: comprimir una carpeta en tar.xz (más pequeño, más lento) -->
## Tar: compress a folder as tar.xz (smaller, slower)
`tar -cJvf ARCHIVE.tar.xz DIR`

For files you create once and download or store many times.

<!-- list: Tar: create a tar.zst | Tar: crear un tar.zst -->
<!-- es: Tar: comprimir una carpeta en tar.zst (rápido y compacto, requiere zstd) -->
## Tar: compress a folder as tar.zst (fast and small, needs zstd)
`tar --zstd -cvf ARCHIVE.tar.zst DIR`

Best for large backups when both machines have `zstd`.

<!-- list: Tar: exclude files | Tar: excluir archivos y carpetas -->
<!-- es: Tar: comprimir una carpeta excluyendo archivos o carpetas -->
## Tar: compress a folder excluding files or folders
`tar -czvf ARCHIVE.tar.gz --exclude='*.log' --exclude='node_modules' DIR`

Unlike zip's `-x`, `--exclude` goes before `DIR` and is repeated once per pattern.

<!-- list: Tar: encrypt with password | Tar: cifrar con contraseña -->
<!-- es: Tar: comprimir una carpeta con contraseña mediante GPG y AES-256 -->
## Tar: compress a folder with a password using gpg (AES-256)
`tar -czf - DIR | gpg -c --cipher-algo AES256 -o ARCHIVE.tar.gz.gpg`

Hides the file names too, unlike an encrypted zip. Extract with `gpg -d ARCHIVE.tar.gz.gpg | tar -xzvf -`.

<!-- list: Tar: extract here | Tar: extraer aquí -->
<!-- es: Tar: extraer aquí cualquier formato (gz, bz2, xz, zst) -->
## Tar: extract any format here (gz, bz2, xz, zst)
`tar -xvf ARCHIVE.tar.gz`

Detects the compression by itself. Unlike `unzip`, it overwrites existing files without asking.

<!-- list: Tar: extract to another folder | Tar: extraer en otra carpeta -->
<!-- es: Tar: extraer en otra carpeta -->
## Tar: extract into another folder
`tar -xvf ARCHIVE.tar.gz -C DEST`

`DEST` must already exist (`mkdir -p DEST`).

<!-- list: Tar: extract one file | Tar: extraer un solo archivo -->
<!-- es: Tar: extraer un solo archivo -->
## Tar: extract only one file
`tar -xvf ARCHIVE.tar.gz path/inside/FILE`

The path must match exactly what `tar -tf` shows.

<!-- list: Tar: list contents | Tar: listar el contenido -->
<!-- es: Tar: listar el contenido con permisos, tamaños y fechas -->
## Tar: list contents with permissions, sizes and dates
`tar -tvf ARCHIVE.tar.gz`

Use `tar -tf` for names only.

## Examples
```
zip -r website.zip public/
zip -r project.zip project/ -x '*/node_modules/*' '*/.git/*'
zip -er documents.zip ~/Documents
zip -r -s 100m videos.zip ~/Videos
unzip website.zip -d /tmp/website
unzip -l website.zip
unzip -p website.zip public/index.html | less
tar -czvf website.tar.gz public/
tar -xvf website.tar.gz -C /tmp/website
```
