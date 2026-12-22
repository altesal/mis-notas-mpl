# Configurar repo por usuario

```
$ git config --global user.name "mpl"
$ git config --global user.email mpl@email.com
```` 

## Repos remotos

```
$git init
$git remote add origin https://github.com/altesal/backend-auth-otp-jwt
$git remote set-url origin https://github.com/altesal/backend-auth-otp-jwt
$git remote -v
```

## Saltarme los tests en el push

git push --no-verify


# Reglas de protección de ramas

### Asegurar que los cambios pasen por una Pull Request antes de hacer merge a rama master

- Ir a Settings > Branches > Branch protection rules

  Branche name patterns = master

  ✔ Require a pull request before merging

Con lo anterior, nadie podrá hacer git push directo a master. Todos los cambios tendrán que pasar por una PR.

# Operaciones con ramas

### Ver diferencias en un fichero

```
$ git --no-pager diff ./src/App.jsx
```
### Clonar  un repo a otro con nombre distinto
```
$ git clone https://github.com/altesal/repo1.git nuevo-repo1

$ git push --set-upstream origin master

```

### Listar ramas

1. Listar ramas locales
  ```
  git branch

  ```

2. Listar ramas remotas
  ```
  git branch -r

  ```


### Borrar rama

1. Eliminar rama si ha sido fusionada
  ```
  git branch -d nombre_rama

  ```

2. Eliminar rama aunque no haya sido fusionada
  ```
  git branch -D nombre_rama

  ```

### Info sobre el últiimo commit
```
$ git log -1 --format="%h %an <%ae>"
8924177 MPL <email-usuario@gmail.com>
```

### Consulta del historial de commits y archivos modificados desde fecha dada 
```` 
git log --all --since="2026-10-28" --date=iso --name-status --pretty=format:"COMMIT: %H | FECHA: %ad | AUTOR: %an | MENSAJE: %s" -- Front\SPFx > C:\Temp\historial_completo.txt
````

### Consulta de ramas Git locales y remotas, ordenadas por fecha del último commit 
```` 
git for-each-ref --sort=-committerdate --format="%(committerdate:iso8601) | %(refname:short) | %(objectname:short) | %(subject)" refs/heads refs/remotes > C:\Temp\ramas.txt
````

``
