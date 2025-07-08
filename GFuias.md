## 1. descargar el proyecto

1. Abre tu navegador y ve a  
   `https://github.com/josemangar/EvidenciaIMC`  
2. Haz clic en el boton **Code** y luego en **Download ZIP**.  
3. Descomprime el archivo ZIP en una carpeta de tu eleccion.  


## 2. Abrir el proyecto en NetBeans IDE

1. Abre **NetBeans IDE**.  
2. Ve a **File -> Open Projec**  
3. Busca la carpeta donde descomprimiste `EvidenciaIMC` y seleccionala.  
4. Haz clic en **Open Project**.  


## 3. para trabajr en este proyecto.

1. En **GitHub**, arriba veras un menú desplegable de ramas(branches)  
2. Selecciona `develop` para trabajar en mejoras.  
3. Cuando quieras ver el código estable, cambiate a `master`.


## 4. Compilar y generar el WAR

1. En NetBeans IDE, en la ventana **Projects**, haz clic derecho sobre el proyecto ->**Clean and Build**.  
2. Veras en la pestaña **Output** cómo Maven compila todo.  
3. Cuando termine, el archivo `EvidenciaIMC.war` estará en la carpeta `target/` dentro del proyecto.


## 5. Desplegar en GlassFish

1. En NetBeans abre la pestaña **Services** 
2. Expande **Servers-> GlassFish Server y asegúrate de que esté arrancado (ícono verde).



## 6. Probar la aplicación en el navegador
1. Abre tu navegador en la dirección:http://localhost:8080/EvidenciaIMC/ , en caso de que no abra automaticamente.
2. Verás la página de inicio.

3. **Registrate:**  
- Haz clic en “Registro”.  
- Rellena nombre, usuario, contraseña, edad, sexo y estatura.  
- Haz clic en **Enviar**.  


4. **Para calcular tu IMC:**  
- Inicia sesion con tu usuario y contraseña.  
- Escribe tu peso y pulsa en **Calcular IMC**.  
- Veras tu IMC actual y, más abajo, tu historial de calculos.






