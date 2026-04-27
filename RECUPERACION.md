# Recuperación de archivo borrado accidentalmente

## 1. Error simulado
Se creó el archivo `errores.sh` y posteriormente se borró accidentalmente.  
El borrado se confirmó con un commit para simular un error real en un repositorio.

## 2. Herramienta utilizada
Se utilizó `git reflog` para localizar el commit donde el archivo existía.

## 3. Proceso de recuperación
1. Se ejecutó `git reflog` para ver el historial completo.
2. Se identificó el commit anterior al borrado.
3. Se recuperó el archivo con `git checkout 1cebca7 -- errores.sh`

## 4.Resultado
El archivo fue restaurado correctamente sin afectar al resto del repositorio.
