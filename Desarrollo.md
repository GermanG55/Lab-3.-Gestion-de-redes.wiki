## Objetivos
Desarrollar un red empresarial haciendo uso de SDN apoyándonos de herramientas como son Vagrant, VirtualBox, MiniNet, Pox, OpenFlow Protocol para generar un esquema y realizar una simulación que soporte varios dispositivos en una topología estática, Ademas se van a crear multiples configuraciones para diferentes switches en las cuales vamos a prohibir el paso y hacia un dispositivo no deseado y redirigir trafico sin inundar todos los puertos, y para finalizar como evidencia del funcionamiento se ejecutaran ipall e ipref.

## Inicialización
Antes de poder realizar configuraciones y probar si funcionan tenemos que montar el ambiente y maquina virtual en la que sucederá la simulación además de los controladores que nos permitirán realizar cambios y generar la comunicación dentro de la simulación.
1. Instalar Vagrant
2. Instalar VirtualBox
3. Descargar mininet-enviroment-main
4. Iniciar Maquina (vagrant up) en powershell dentro de mininet-enviroment-main
5. Conectarse a la maquina (vagrant ssh) en powershell dentro de mininet-enviroment-main

Luego de esto ya podemos proceder a realizar las configuraciones necesarias para iniciar la configuración y simulación.