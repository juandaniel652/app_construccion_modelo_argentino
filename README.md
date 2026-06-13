# Calculadora de Materiales para Obra (Offline)

Una aplicación web móvil minimalista, sobria y 100% offline diseñada para constructores y capataces en Argentina. Permite calcular con exactitud los materiales necesarios en el terreno sin depender de señal de internet.

## 🛠️ Características Principales

* **Cálculo de Hormigón H-21:** Dosificación adaptada a los estándares locales (7 bolsas de cemento de 50 kg por m³).
* **100% Funcional Offline:** Ideal para sótanos, zonas rurales o inicios de obra desde cero. Sin bases de datos externas ni servidores.
* **Fórmulas Personalizadas:** El obrero puede configurar sus propias proporciones bajo su supervisión. Las mezclas se guardan en la memoria interna del teléfono (`localStorage`).
* **Interfaz Sobria:** Diseño limpio y de alto contraste pensado para verse bien bajo el sol de la obra.

## 📁 Estructura del Código

* `index.html`: Pantallas, casilleros de ingreso de datos y resultados.
* `js/script.js`: El motor matemático y la lógica de almacenamiento local.
* `css/`: Estilos visuales minimalistas basados en Bootstrap.

## 🚀 Cómo Empezar (Sin Instalaciones)

1. Descargá o cloná esta carpeta en tu computadora o celular.
2. Hacé doble clic en el archivo `index.html`.
3. ¡Listo! Ya podés calcular el volumen y las bolsas necesarias.

## ⚖️ Responsabilidad Técnica
La aplicación ejecuta matemática lineal estricta basada en las proporciones ingresadas. El uso de mezclas personalizadas fuera de la norma técnica corre bajo exclusiva supervisión y responsabilidad del usuario de la obra.
