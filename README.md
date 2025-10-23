1. La aplicacion necesita NodeJS, fue comprobado con la version 22-alpine.
2. Por organizacion copiar y correr la aplicacion en el path `/app`
3. Para instalar la aplicacion hay que correr el comando `yarn install --production` en la carpeta del repositorio.
4. El comando para correr la aplicacion es: `node src/index.js`
5. Luego de correr la aplicacion, un cambio fue solicitado: Cambiar linea en src/static/js/app.js

```
 -                <p className="text-center">No items yet! Add one above!</p>
 +                <p className="text-center">You have no todo items yet! Add one above!</p>
```
