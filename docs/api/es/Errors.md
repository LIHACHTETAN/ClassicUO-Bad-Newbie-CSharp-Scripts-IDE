[Українська](../Errors.md) · [Русский](../ru/Errors.md) · [English](../en/Errors.md) · [Deutsch](../de/Errors.md) · [Français](../fr/Errors.md) · [Italiano](../it/Errors.md) · [Español](Errors.md) · [繁體中文](../zh-tw/Errors.md) · [日本語](../ja/Errors.md) · [한국어](../ko/Errors.md)

# Errores de Manager, del cliente y de los scripts

Busca el número mostrado con el error y sigue las indicaciones. Si se repite, guarda el número, el identificador del informe y el paso anterior al error. Revisa el informe antes de compartirlo.

Los códigos del compilador, como CS1002, aparecen en el panel de diagnóstico del IDE con el archivo y la posición.

[API](../Overview.md)

| Número de error | Causa | Qué hacer |
| --- | --- | --- |
| `MUO-1000` | Todavía no se ha determinado la causa exacta. | Guarda un informe de error e indica la acción que lo provocó. |
| `MUO-1001` | El canal Manager–SessionHost no está disponible. Se desconoce la causa. | Actualiza el estado del perfil. Guarda un informe si el error se repite. |
| `MUO-1002` | El gestor no pudo leer un estado válido de la sesión. | Actualiza el perfil. Si el problema se repite, guarda un informe. |
| `MUO-1003` | El estado de la sesión o del perfil ha cambiado. | Actualiza el estado y repite la acción para la sesión actual. |
| `MUO-1004` | La sesión rechazó la acción. | Revisa el mensaje y el estado del perfil antes de volver a intentarlo. |
| `MUO-1005` | La interfaz informó de un error. Se desconoce qué acción falló. | Guarda un informe de error y anota qué estabas haciendo. |
| `MUO-1006` | Se cerró la conexión al juego. Se desconoce quién la inició. | Comprueba los registros de conexión y del servidor antes de reconectarte. |
| `MUO-1007` | El destino rechazó la conexión. | Comprueba la dirección, el puerto y la disponibilidad del servicio. |
| `MUO-1008` | No se pudo resolver el nombre del servidor. | Comprueba el nombre del servidor y la configuración DNS. |
| `MUO-1009` | La solicitud agotó el tiempo de espera. Se desconoce la causa del retraso. | Actualiza el estado y comprueba si la acción terminó antes de repetirla. |
| `MUO-1010` | Los datos no superaron la validación. | Comprueba el archivo seleccionado y la compatibilidad de versiones. Guarda un informe. |
| `MUO-1011` | No se encontró un archivo o una carpeta necesarios. | Comprueba la ruta y restaura el archivo que falta. |
| `MUO-1012` | Windows ha denegado el acceso. | Comprueba los permisos del archivo o de la carpeta indicados. |
| `MUO-1013` | Otra operación ha bloqueado el archivo. | Cierra el programa que utiliza el archivo e inténtalo de nuevo. |
| `MUO-1014` | La aplicación no pudo asignar memoria. | Comprueba la memoria disponible y cierra las ventanas que no uses. |
| `MUO-1015` | El compilador detectó un error en el script. | Corrige la línea indicada, guarda el archivo e inténtalo de nuevo. |
| `MUO-1016` | El mapa compartido cambió después de abrirlo. | Actualiza el mapa y aplica el cambio a la versión actual. |
| `MUO-1017` | La interfaz no pudo iniciarse o cargarse en WebView2. | Vuelve a abrir el gestor. Si el problema se repite, guarda un informe. |
| `MUO-1018` | Una operación en segundo plano terminó con un error. | Guarda un informe si el error se repite o afecta al trabajo. |
| `MUO-1019` | Otra operación está usando el almacén C# compartido. | Inténtalo más tarde. Gestiona este error temporal en el script. |
| `MUO-1020` | Falta un ajuste obligatorio del perfil de juego o su valor no es válido. | Abre los ajustes del perfil y corrige el campo indicado en el mensaje. |
| `MUO-1021` | El perfil, el grupo o los ajustes guardados cambiaron desde que se abrió esta vista. | Actualiza la vista del gestor y aplica el cambio a los ajustes actuales. |
| `MUO-1022` | El gestor no pudo abrir la ventana del juego para esta sesión. | Comprueba el mensaje y el estado del perfil y vuelve a intentar abrir la ventana. |
| `MUO-1023` | El SessionHost del perfil no pudo iniciarse o no llegó a estar listo. | Comprueba que el paquete del gestor esté instalado por completo. Si el problema se repite, guarda un informe. |
| `MUO-1024` | Falta el cliente gráfico elegido o su componente de sesión compartida, o son incompatibles. | Selecciona el ejecutable de la carpeta completa Full_Client o Client correspondiente a esta versión del gestor. |
| `MUO-1025` | El servicio local del gestor no pudo utilizar el puerto configurado. | Selecciona Auto o indica un puerto local libre en los ajustes. |
| `MUO-1026` | La dirección IP local configurada no está disponible en este equipo. | Selecciona Auto o usa una dirección de bucle invertido disponible en este equipo. |
| `MUO-1027` | El gestor no pudo cerrar una o más sesiones o servicios compartidos. | Comprueba el mensaje y las ventanas abiertas del juego o del IDE y vuelve a seleccionar Salir. |
| `MUO-1028` | El IDE compartido de scripts está esperando una decisión sobre cambios sin guardar. | Responde a la ventana de guardado del IDE y vuelve a seleccionar Salir en el gestor. |
| `MUO-1029` | El gestor no pudo restaurar la disposición guardada de la ventana o los paneles. | Vuelve a abrir el panel afectado y reorganízalo. Guarda un informe si el problema se repite. |
| `MUO-1030` | El gestor no pudo obtener o guardar los ajustes actuales de ventanas o paneles. | Comprueba los permisos de escritura y el espacio libre de la carpeta de datos. Guarda un informe si el problema se repite. |
| `MUO-1031` | El gestor no pudo abrir sus registros o guardar el informe de diagnóstico. | Elige una carpeta con permisos de escritura y suficiente espacio libre y vuelve a intentarlo. |
| `MUO-1032` | La contraseña guardada para la cuenta del juego o del proxy no está disponible. | Introduce la contraseña solicitada en los ajustes del perfil e intenta conectarte de nuevo. |
| `MUO-1033` | Otra versión del gestor ya controla la sesión activa de este perfil. | Cierra la sesión en el gestor anterior y conéctate o abre el juego desde esta versión. |
| `MUO-1034` | El entorno de ejecución de C# de esta sesión no está disponible o aún se está iniciando. | Comprueba el estado del perfil y vuelve a iniciar el script cuando la sesión esté lista. |
| `MUO-1050` | No hay un comando UO registrado que coincida con el nombre y los argumentos. | Consulta el manual de la API. Ejecuta los procedimientos desde su punto de entrada. |
| `MUO-1051` | Falta el compilador C# compartido en esta instalación. | Repara la instalación o restaura la carpeta Compiler de la misma versión. |
| `MUO-1052` | El compilador y el entorno de ejecución de C# tienen versiones distintas. | Usa archivos de la misma versión y vuelve a abrir la sesión. |
| `MUO-1053` | El servicio de compilación no devolvió el resultado tras varios intentos. | Vuelve a intentarlo. Si se repite, guarda el informe y reinicia el servicio. |
| `MUO-1054` | No se pudo obtener ni verificar el ensamblado C# en caché. | Repite la ejecución. Si se repite, borra la caché de C# desde los ajustes. |
| `MUO-1055` | El archivo AutoLoad seleccionado o su carpeta no existen. | Selecciona un archivo existente o restáuralo en la carpeta de scripts. |
| `MUO-1056` | No se pudo leer el archivo AutoLoad seleccionado. | Comprueba el acceso al archivo y vuelve a cargarlo. |
| `MUO-1057` | El script no tiene un procedimiento con ese nombre. | Comprueba el nombre y guarda el procedimiento en el archivo seleccionado. |
| `MUO-1058` | Varios procedimientos coinciden con el nombre solicitado. | Dales nombres distintos o selecciona la declaración correcta. |
| `MUO-1059` | No se puede iniciar el procedimiento con estos parámetros. | Revisa la validación, la visibilidad y los argumentos obligatorios. |
| `MUO-1060` | Una dependencia de C# cambió durante la compilación. | Guarda las dependencias y vuelve a compilar. |
| `MUO-1061` | El SDK de .NET no pudo compilar el proyecto C#. | Revisa la salida de MSBuild y corrige el error indicado. |
| `MUO-1062` | La validación del proyecto C# superó el límite de tiempo. | Comprueba la restauración de paquetes y las tareas de compilación, y vuelve a intentarlo. |
| `MUO-1063` | El IDE de C# no encontró una versión compatible de Node.js. | Instala una versión compatible de Node.js x64 y vuelve a abrir el IDE. |
| `MUO-1064` | Faltan los archivos del servidor de Eclipse Theia. | Repara la instalación usando la misma versión. |
| `MUO-1065` | El comando UO está registrado, pero este cliente no lo implementa. | Busca un comando compatible en el manual de la API. |
| `MUO-1067` | El script terminó por una excepción no controlada. | Revisa la excepción y la ubicación indicada en el IDE. |
| `MUO-1068` | No se encontró dotnet.exe, necesario para iniciar el compilador. | Instala o repara el entorno de ejecución de .NET compatible. |
| `MUO-1100` | El cliente de juego se detuvo por un error inesperado del motor. | Guarda el informe e indica qué hacías justo antes del fallo. |
| `MUO-1101` | La carpeta de datos de Ultima Online seleccionada no está accesible o no contiene tiledata.mul. | Selecciona la carpeta de datos del juego y comprueba que tiledata.mul exista y se pueda leer. |
| `MUO-1102` | No se pudo determinar la versión del cliente desde la configuración ni desde client.exe. | Configura la versión que exige tu servidor y comprueba el client.exe seleccionado. |
| `MUO-1103` | El cliente no encontró un archivo de datos del juego necesario. | Comprueba que estén todos los archivos del juego en la carpeta seleccionada. |
| `MUO-1104` | No se pudo leer un archivo de datos del juego en el formato esperado. | Comprueba que los archivos estén completos y correspondan a la versión seleccionada. |
| `MUO-1105` | El cliente no pudo leer ni guardar un archivo de configuración. | Comprueba los permisos de la carpeta y restaura una copia válida del archivo si está dañado. |
| `MUO-1106` | El cliente no pudo restaurar el diseño guardado de las ventanas o una de las ventanas. | Restaura un gumps.xml válido para el personaje o vuelve a colocar las ventanas. |
| `MUO-1110` | El cliente no pudo inicializar la ventana gráfica o el motor de renderizado. | Comprueba el modo gráfico y el controlador de vídeo, y vuelve a abrir la ventana del juego. |
| `MUO-1111` | La ventana gráfica falló al dibujar un fotograma o al actualizar su estado. | Vuelve a abrir la ventana. Si el problema se repite, indica en el informe la acción que lo desencadena. |
| `MUO-1112` | Se produjo un error al liberar los recursos de la ventana gráfica. | Si la ventana no vuelve a abrirse, guarda un informe e indica cómo la cerraste. |
| `MUO-1113` | La ventana gráfica o el proceso de sesión no responde. Se desconoce qué llamada se bloqueó. | Anota cuándo se bloqueó y qué hacías. Adjunta el informe de Windows si existe. |
| `MUO-1125` | El cliente no pudo cargar o dibujar el mapa del mundo seleccionado. | Comprueba que los archivos de mapas estén disponibles e indica el mapa afectado si el problema se repite. |
| `MUO-1126` | No se pudo tomar o guardar la captura de pantalla. | Comprueba los permisos y el espacio disponible en la carpeta de capturas y vuelve a intentarlo. |
| `MUO-1127` | El fondo de la ventana del personaje en el estilo BadNewbie tapa los iconos de perfil y grupo. | Si vuelve a ocurrir, indica el estilo de escritorio y los iconos afectados. |
| `MUO-1128` | La silueta de un jugador o una criatura sigue visible cuando sale del campo de visión. | Indica qué entidad salió del campo de visión y cuándo su silueta permaneció en pantalla. |
| `MUO-1129` | Una tecla rápida asignada escribe texto o interfiere con el ratón al mantenerla pulsada. | Indica la tecla, el campo activo y cómo cambió el comportamiento del ratón. |
