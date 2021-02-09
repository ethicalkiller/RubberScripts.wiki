En este trabajo de investigación realizado para el proyecto de final de máster, se va a realizar una investigación sobre la utilización de un usb Rubber Ducky, en concreto se va a utilizar usb el creado por hack5. Así como, las técnicas o metodologías necesarias para la puesta en práctica en una empresa real, siempre con el consentimiento de la persona encargada.

La motivación a la hora de realizar la investigación mencionada anteriormente viene de la curiosidad a la hora de poner en práctica en un entorno real este tipo de prácticas. Dada la falta de documentación en este aspecto, ha surgido la pregunta mencionada anteriormente y las siguientes ¿Qué haría un hacker de verdad con un Rubber Ducky? ¿Cómo podría yo como hacker ético realizar una intrusión en una empresa usando el Rubber Ducky? ¿Qué técnicas o metodologías debería seguir para la realización de dicha intrusión? 


Antes de continuar, es necesario mencionar que poseo un documento, donde el jefe de esta empresa me autoriza a la realización de la prueba. El fin de este trabajo no es ninguno más que la concienciación de la gente y el compartir conocimiento.


**Configuración del Rubber Ducky**


Para la creación de nuestro binario que ejecutará el usb rubber ducky, es necesario el encoder, este lo podemos encontrar en el siguiente link:


       -	https://github.com/hak5darren/USB-Rubber-Ducky


Para la utilización de este módulo es necesario la utilización de java de la siguiente manera:


_java -jar duckencoder.jar -i <archivo_origen> -l <Plantilla de reclado> -o /<ruta>/TuScript.bin_


Este comando nos permite crear nuestro binario que el Rubber Ducky ejecutará en el dispositivo donde se conecte.


       -        El archivo Origen es donde se programará usando el lenguaje de Rubber Ducky
       -	La plantilla de teclado es necesario para que el Rubber Ducky pulse las teclas correctas, dado que hay teclados de distintos idiomas, 
                esto es necesario para su correcta interpretación.
       -	Por último, -o para determinar el output de salida.

        
Al principio de las pruebas tuve muchos problemas con la plantilla de teclado en español original, es por eso que en foros encontré que 
“DragsterPS” tenía una plantilla y la enviaba si le dabas tu correo, pero de esto hacía muchos años. Tuve que ponerme en contacto con el por 
telegram, ya que tenía el mismo nombre de usuario y me la proporciono, desde aquí aprovecho para darle las gracias por el aporte.
 

**Creación de scripts en Powershell**


Como bien he dicho, un script será un keylogger desarrollado para corporaciones, este se ha creado con un keylogger genérico en PowerShell, pero se ha modificado para que él lo que grabe el teclado sea enviado por Outlook que es un recurso muy utilizado en corporaciones. El script se puede encontrar en el siguiente enlace.


        -	https://github.com/ethicalkiller/RubberScripts/blob/main/Duckylogger.ps1


El keylogger original es de “dasgoll”, este tiene un pequeño retoque, para que envíe lo tecleado en un mail usando Outlook como he mencionado anteriormente.


El segundo script, es un Wifi Grabber, este está totalmente creado por mí. Su función es extraer toda la información sobre los puntos wifi a los que se ha conectado el dispositivo, pero lo más importante es el nombre y la password.


        -	 https://github.com/ethicalkiller/RubberScripts/blob/main/rubberwifi


Este script se ha creado con la finalidad de si se encuentra un dispositivo con tarjeta wifi, poder extraer las credenciales del wifi de la corporación, de esta manera será posible la conexión a esta red después de realizar el ataque.


**Fase de pruebas y retoque de scripts**


El primer binario que se va a crear es el del Keyologger. Para ello se va a crear en primer lugar en lenguaje ducky lo necesario para su ejecución:
Como se puede observar las acciones que realiza son:


       -        https://github.com/ethicalkiller/RubberScripts/blob/main/rubbercommands.txt

       -	Primero abrimos el buscado de aplicaciones con “GUI r” nomenclatura usada para el presionado de la tecla WIN +R.
       -	En segundo lugar, se abrirá una consola PowerShell en modo oculto.
       -	Por último, se ejecutará un link de Pastebin donde se ha pegado el código del keylogger.
                Para la prueba de concepto este está probado para que dure 1 minuto, pero es posible modificarlo para que dure los minutos que uno c 
                quiera.


Una vez el keylogger está configurado, se ha procedido a crear el Wifi Grabber, para ello en primer lugar, se ha creado el archivo con lenguaje ducky:


       -        https://github.com/ethicalkiller/RubberScripts/blob/main/rubberwifi


Básicamente lo que realiza este script es:


       -	Exportar todos los perfiles wifi a archivos .xml.
       -        Después se pasa todo esto a un archivo llamado Wfi.txt.
       -	Se configura para que el contenido de ese archivo se envie por Gmail al correo que elijas.
       -	Por última, borra todos los archivos creados y cierra la consola PowerShell abierta.


**Planificación de la recolección de información**


La recolección de información se realizará dos días de mañana y dos por la tarde. La finalidad de esto es estudiar que turnos tienen, en que turno hay más personas dentro del sitio donde se encuentran los dispositivos y si se sigue algún tipo de rutina la cual se pueda aprovechar para acceder y realizar nuestra prueba. 


Antes de empezar la planificación, se ha realizado un reconocimiento del sitio, para ello se ha dado una vuelta por la zona simulando ser una persona que sale a da un paseo, y se ha tomado una fotografía hacia un campo que hay justo en frente de la empresa. En este, está lleno de árboles, por lo que será perfecto para la observación sin ser detectado con prismáticos.


Se ha realizado una investigación en las redes sociales. Lo primero, antes de realizar una investigación de estas personas en sus rede sociales, ha sido la creación de redes sociales falsas, de esta manera podremos acceder a su perfil sin llamar la atención si interactuamos en algún post o ven que alguien les ha visto el perfil de LinkedIn. Se han detectadoel total trabajadores en linkedlin.



**Recolección de información de la empresa**



A continuación, se mostrará de forma ordenada la información recolectada, la información que se va a exponer va a ser la más importante, ya que había más información, pero alguna irrelevante.
               

Mediante la observación se ha determinado que existen dos turnos. El primero es por la mañana a la tarde. A continuación, se ha determinado el número de trabajadores. Se han podido recolectar los horarios, los cuales no se van a publicar por motivos de confidencialidad. Mediante esta información se determinó el mejor momento para la realización de intrusión.


La persona a cargo del departamento de administración se ha visto que accede con una funda de portátil, esto cambia totalmente el ataque, en principio se pensaba usar un keylogger para extraer alguna información de interés, sin embargo, el portátil estará conectado a la red, por lo que lo más inteligente es programar un wifi grabber, para extraer la información de las claves wifi y acceder dentro de la red de la empresa cuando no haya nadie desde fuera.


**Creación de la estrategia **


En primer lugar, se ha determinado que es necesario la utilización de dos Rubber Ducky, el primero con el keylogger y el segundo será con un script wifi grabber. Tal vez sea posible extraer las claves wifi y sea posible acceder a la red una vez no haya nadie dentro. Esto aumentará las posibilidades de éxito, 


En segundo lugar, es necesario determinar la hora de entrada, después de realizar la investigación se ha determinado el mejor horario para acceder dentro de la empresa.


**Conclusión**


Lo que podemos extraer de la prueba de concepto de este TFM, es que las empresas deberían invertir más en seguridad perimetral y ciberseguridad.

