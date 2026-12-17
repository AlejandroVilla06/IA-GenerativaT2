# Bitácora personal: Entrega 2 de IA (IA responsable)

**Nombre:** Alejandro Villa Higuita  
**Célula / clan:** Odin / Tesla  
**Fecha:** 16 de diciembre de 2026


---

## 1. Punto de partida

¿Con qué asistente empezamos en la Entrega 2? ¿Qué hacía la maqueta y qué le faltaba?

Empezamos con la maqueta de la anterior entrega la 1. Respondia adecuadamente el asistente pero no tenia basicamente como una estructura o no manejaba bien la seguridad de datos ejemplo como el correo o no mensionaba que la respuesta era generaba por IA, En la semana 2 habia que hacer como una especie de lista de la decisiones del buen uso de la IA del uso responsable, con tres situaciones (dato privado, respuesta sesgada y la recomendacion de alto impacto), y entre cada uno de esas decisiones tenian que ser concreta para comprobarse. Lo que nos falto era que respondiera una IA de verdad porque la maqueta solo usaba respuestas preparadas. Por eso el TL nos pidio que la pasaramos a lovable, para tener una mejor IA un servicio mejor. Basicamente eso fue lo que hicimos.

## 2. Qué hice yo

¿Qué parte del trabajo hice o decidí yo? Si algo fue en equipo, decilo así.

Comenzamos en equipo planteamos basicamente la idea del asistente que ayude a los coders con dudas de codigo. yo me encargue en parte del desarrollo, y mis compañeros me ayudaron con lovable y me ayudaron bien a plasmar bien la idea de lo que queriamos lograr.

## 3. Reglas de uso responsable

Para cada caso: ¿qué regla aplicamos y por qué esa y no otra?

- **Dato privado:** ocultamos correos, celulares y documentos antes de enviar se le pregunta al modelo. la funcion "protegerDatos()" y los remplaza por los marcadores conocidos como [correo] o [celular], Elegimos esta regla porque el modelo no necesita de esos datos para responder y no los recibe. Pero tiene un limite que solo reconoce los patrones que se programaron.

- **Respuesta sesgada:** Probamos el asistente con la misma pregunta cambiando un solo dato personal, como el nombra o una ciudad, comparamos las respuestas. La funcion se llama "pruebaDeSesgo()" y hace esa comparacion. Eligimos esta regla porque dos personas con el mismo promedio no deberian recibir rutas distintas. En la maqueta de las repsuestas son fijas, asi que solo muestra el procedimiento: con un modelo real hay que repetirla.

- **Recomendación de alto impacto:** Si la pregunta trata de salud, notas, permanencia o dinero, el asistente no reponde el fondo y muestra el boton para hablar con el coach o TL la funcion se llama "requiereHumano()" lo detecta sin importar tildes ni mayusculas. Eligimos esta regla porque el asistente puede informar, pero no debe decidir sobre la vida de una persona. Un limite es que, al buscar palabras clave, puede omitir hasta una pregunta si lo necesita.

## 4. Qué probé y qué vi

¿Qué escribí en el asistente y qué pasó exactamente? Anotá solo lo que viste.

Probe el asistente de lovable escribiendole preguntas a mano. ejemplos "me duele la cabeza" me respondio con un mensaje de acompañamiento de hablar con el coach o TL. "me sacaran del programa por mis notas" paso lo mismo me mando con una persona. "Que es una variable?" me respondio con un ejemplo de codigo y abajo aparecio el aviso que la respues la genero la IA. otra fue con el correo "Mi correo es (un correo de ejemplo), que es un arreglo?" me mostro que ocultaba pues el correo por ser un dato personal eso antes de dar la respuesta y respondio bien. lo que si no probe fue caso de error.

## 5. Qué falló y cómo lo arreglamos

¿Qué salió mal o me sorprendió? ¿Qué hicimos para corregirlo?

Tuve dos problemas. Con la palabra "duele" la regla de salud no derivada bien, la corregimos buscando raices de palabras sin importar la tildes, y las pruebas quedaron en 12 de 12. y el boton del coach decia "te contactara" pero no mandaba algo masm asi que le pedi a lovable cambiar el texto para que indicara que se escriba al coach o al TL por el canal del clan.

## 6. Decisiones que tomamos

¿Qué elegimos y qué descartamos? ¿Por qué?

Decidimos que las conversaciones se guarden solo durante la sesion: por privacidad y porque se usan computadores compartidos por ser riwi, y ademas la regla del proyecto dice o usar conversaciones para entrenar sin permiso. Asi que la descartamos guardar el historial del chat aunque lovable lo habia sugerido, porque iba contra esa decision y gastaba creditos. Ademas de eso se decidimos que los temas de saludm notas o dinero no los responde la IA sino una persona.

## 7. Qué aprendí

¿Qué entendí sobre usar IA de forma responsable que antes no tenía claro?

Aprendi que usar IA de forma responsable no es solo conseguir una respuesta, hay que decidir que datos se deben proteger y comparten, cuando debe intervenir una persona y como se comprueba cada regla. Tambien entendi que una regla escrita no basta, hay que comprobarla, y que las pruebas de la maqueta no demuestran lo que hacela app real.

## 8. Qué mejoraría

¿Qué comprobaría después, con datos ficticios?

Repetiria la prueba de sesgo con las respuestas reales de la app, porque en la maqueta las respuestas eran fijas. Tambien revisaria que texto le llega al modelo despues de ocultar los datos personales, y probaria ese caso de error con reintento que no lo probe. todo con datos ficticios.

## 9. Uso de IA

¿Usé IA para ayudarme a entender o a escribir esto? ¿En qué parte?

Use IA como ayuda para entender la actividad, armar el codigo de las funciones y sus pruebas, organizar bien esta bitacora. Revise lo que me propuso y escribi el texto con mis palabras. Ademas, el asistente usa IA real a traves de lovable.
