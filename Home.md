### ****Entornos de virtualización para pruebas y desarrollo – Docker****

Docker es una herramienta de virtualización que utiliza contenedores para empaquetar y ejecutar aplicaciones y sus dependencias en un entorno aislado. Gracias a sus ventajas sobre todo en términos de eficiencia, portabilidad y consistencia, Docker se utiliza con mayor frecuencia en pruebas y desarrollo que en producción. Los aspectos clave de Docker en pruebas y desarrollo incluyen: 

## Aislamiento:  
  mientras se ejecuta en un contenedor, la aplicación no afecta ni es afectada por otras aplicaciones en contenedores. Esto brinda un entorno aislado más limpio para las pruebas.
## Portabilidad: 
cualquier contenedor Docker se puede ejecutar en cualquier máquina que ejecute Docker, ya sea una computadora portátil, un servidor o un contenedor en la nube. 
## Entorno local del desarrollo: 
un contenedor Docker se puede ejecutar en una máquina de desarrollo que funciona de la misma manera que el entorno de producción, independientemente del sistema operativo y hardware de la máquina de desarrollo. 
## Consistencia:
 un contenedor Docker siempre se comporta igual en cualquier lugar porque sus dependencias e instalaciones se empaquetan con la aplicación en forma de contenedor. 
## Eficiencia: 
los contenedores comparten el núcleo del sistema operativo y las dependencias solo con la aplicación en lugar de recrear todo el sistema operativo y las dependencias.
## Integración continua y despliegue continuo (CI/CD): 
Docker se integra bien con las herramientas de CI/CD, permitiendo construir, probar y desplegar aplicaciones de manera automatizada y consistente.


### **Contenedores en virtualización: ventajas**
El pequeño tamaño de los contenedores alivia la sobrecarga de recursos, lo que posibilita implementaciones mucho más densas que las máquinas virtuales tradicionales. La virtualización de contenedores es algo completamente distinto a un hipervisor, como VMware, y proporciona una alternativa ligera y eficiente. La comparación del rendimiento de Docker con un hipervisor o una VM realza las ventajas de los contenedores en términos de tiempo y eficiente uso de recursos. Habiendo señalado distintas diferencias entre los contenedores y las VM, se puede discutir su uso concreto.
### Contenedores en la nube
Como contenedores en la nube, por ejemplo, los contenedores de AWS tienen muchas ventajas: primero, son una forma muy escalable de usar hardware y recursos en la nube según sea necesario; segundo, los contenedores pueden arrastrarse con ellos mismos si se cambian a otra nube o a un hardware diferente. Debido a estas ventajas, los contenedores son muy útiles para las aplicaciones basadas en la nube nativas para la implementación, lo que acelera significativamente su creación y modificación. Las tecnologías de contenedores, como Docker, hacen que empaquetar y adjuntar aplicaciones a la nube sea muy simple.
### Ejemplo.
![image](https://github.com/user-attachments/assets/3f4cb8c3-fe35-4d6a-a461-3f4731d3a555)

**En resumen, docker proporciona una plataforma para pruebas y desarrollo permitiendo un trabajo consistente y reproducible.**
### Bibliografia
https://www.scalecomputing.com/resources/container-virtualization-explained

https://www.redhat.com/es/topics/containers/what-is-docker

