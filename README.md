# Sistema de Ventas

Sistema de ventas para abarrotes desarrollado con Laravel.

## Tecnologias

- PHP 8.3+
- Laravel 13
- Composer
- Node.js y npm
- Vite
- Tailwind CSS

## Instalacion local

1. Clonar el repositorio:

```bash
git clone https://github.com/gadiiiiii/sistema-ventas.git
cd sistema-ventas
```

2. Instalar dependencias de PHP:

```bash
composer install
```

3. Instalar dependencias de frontend:

```bash
npm install
```

4. Crear el archivo de entorno:

```bash
cp .env.example .env
```

En Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

5. Generar la clave de la aplicacion:

```bash
php artisan key:generate
```

6. Configurar la base de datos en `.env` y ejecutar migraciones:

```bash
php artisan migrate
```

7. Levantar el proyecto:

```bash
composer run dev
```

## Notas importantes

- No subir `.env` a GitHub porque contiene claves y configuracion privada.
- Las carpetas `vendor` y `node_modules` no se suben; se regeneran con `composer install` y `npm install`.
- Antes de subir cambios, revisa siempre:

```bash
git status
```

## Autor

GitHub: [gadiiiiii](https://github.com/gadiiiiii)
