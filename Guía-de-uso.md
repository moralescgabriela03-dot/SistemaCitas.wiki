 **Abrir el proyecto**

1. Abrir el proyecto desde IntelliJ IDEA.
2. Esperar a que Maven termine de cargar las dependencias.
3. Buscar la clase `Main`.
4. Dar clic derecho sobre `Main` y seleccionar **Run 'Main.main()'**.
5. El sistema se abrirá en la consola y mostrará el menú principal.

**Ejecutar el proyecto**

Desde la terminal también se puede ejecutar el proyecto utilizando Maven con el siguiente comando:

```bash
mvn clean package

Después de realizar la compilación, Maven genera la carpeta target, donde se encuentra el archivo .jar del proyecto.