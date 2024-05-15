### Introducción

Se han empezado a usar Redes Definidas por Software (SDN) debido a que el crecimiento en tamaño de las redes, y administrar redes de tan gran tamaño de forma eficiente, haciendo asi una tarea mas complicada y repetitiva, las SDN resuelven esta problemática haciendo que su administración se haga en una maquina centralizada que controla, configura y cambia la operación usando las interfaces como controladores, en la Fig. 1, se puede observar la diferencia lógica.

![image](https://github.com/GermanG55/Lab-3.-Gestion-de-redes/assets/40509764/abdc1892-c685-4432-a595-3df7022ce41d)

**Fig. 1.** Red Tradicional comparada a una Red Definida por Software [1]

### ¿Qué es una SDN?

Una red definida por software se caracteriza porque separa el tráfico de red de los controladores de red, o separar el plano de datos del plano de control de en los que en estructuras tradicionales se encuentran juntos, y en un SDN hay una maquina ya sea computador o servidor que se encarga de gestionar el plano de control y los dispositivos de red solo se encargan de realizar el tráfico de red.

Asi toda la configuración se realizada desde un lugar centralizado y no se requiere una configuración manual para cada dispositivo sino configurar atreves de entornos de código lo que hace las configuraciones fáciles de replicar.

### ¿Por qué es importante?

La implementación de Redes Definidas por Software simplifica la gestión de redes permitiendo la administración, actualización y configuración del plano de control independientemente del hardware usado

### ¿Cómo funciona?

Como ya se mencionó se divide el plano de control y el plano de datos, el plano de control tiene los controladores SDN que por medio de APIs gestiona el plano de datos o dispositivos de red de forma remota las API se encargan de decirle al dispositivo de red como actuar y son configuradas en el controlador SDN

![image](https://github.com/GermanG55/Lab-3.-Gestion-de-redes/assets/40509764/b4a897ff-754c-4634-8dd0-2f8e7e1a6f46)

**Fig. 2.** Como se divide una red SDN.

### ¿Qué tipos existen?

* SDN Abierta: funciona por medio de protocolos como OpenFLow.
* SDN por API: funciona por medio de una interfaz de programación (API).
* Modelo de superposición de SDN: se establece una red virtual que crea túneles dinámicos encima de la red física.
* SDN Hibrida: la SDN comparte el control con la parte física se usa como primer paso a la integración de una SDN completa.

### Ventajas

* Flexibilidad
* Replicabilidad
* Diseño y operación de redes remotos y simplificados
* Mayor control sobre seguridad

### Limitaciones

Centralizar la gestión de red manejada por un solo controlador SDN, lo que lo convierte en un punto de fallo de la red, si la seguridad de este controlador no está bien implementada, un fallo de seguridad puede generar que toda la red administrada por el SDN falle, además que si por motivos de catástrofe como terremotos o sorpresas como un corte energético la red puede fallar.

### Conclusiones

En conclusión, las Redes Definidas por Software es un acercamiento a las redes que permite una administración del plano de control más centralizada comparada a enfoques más tradicionales el cual debe ser planteado de forma correcta para evitar o disminuir la posibilidad de que se caiga la red, y aprovechar los beneficios de replicabilidad flexibilidad y configuración remota.

### Referencias
[1]	 S. H. Haji, «Comparison of Software Defined Networking with Traditional Networking», AJRCoS, vol. 9, no. 2, pp. 1–18, May 2021. Changes were made. https://journalajrcos.com/index.php/AJRCOS/article/view/169/337

[2]	 D. S. Rana, S. A. Dhondiyal, and S. K. Chamoli, “Software Defined Networking (SDN) Challenges, issues and Solution,” researchgate, Jan. 31, 2019. https://www.researchgate.net/profile/Deepak-Rana-7/publication/331275404_Software_Defined_Networking_SDN_Challenges_issues_and_Solution/links/5c6f9ff9a6fdcc471591ad4f/Software-Defined-Networking-SDN-Challenges-issues-and-Solution.pdf



