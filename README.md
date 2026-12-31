# Puerta basculante (PWA)

Simulador, plano acotado y contrapeso de una puerta de garaje basculante. No requiere base de datos ni compilación.

## Desplegar en Dokploy

1. Sube estos archivos a la raíz de un repositorio de GitHub.
2. En Dokploy crea una aplicación con ese repositorio y tipo de build **Dockerfile**.
3. Agrega el dominio `puerta.vipcursos.cloud` con puerto **80** y activa HTTPS (Let's Encrypt). Sin HTTPS no se puede instalar.
4. Despliega.

## Instalar

- Android (Chrome): botón **Instalar** o menú > Instalar aplicación.
- iPhone (Safari): Compartir > Agregar a inicio.

## Actualizar

Cambia `puerta-v1` por `puerta-v2` en `sw.js` y vuelve a desplegar.

## Fórmulas

H: altura; e: distancia horizontal del riel al pivote fijo; h = H/2.

- y = h² / (2(h − e))
- x = y − e
