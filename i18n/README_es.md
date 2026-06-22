[![Añadir a Chrome — Gratis](https://img.shields.io/badge/⬇_Añadir_a_Chrome-Gratis-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=es)

# 🚀 ChatGPT Automation — Prompts por lotes y generación masiva de imágenes para chatgpt.com

> **Idiomas:** [English](../README.md) · [简体中文](README_zh.md) · **Español** · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** es una extensión de Chrome que convierte [chatgpt.com](https://chatgpt.com) en un motor de lotes que trabaja solo. En lugar de pegar los prompts uno a uno, pones en cola docenas —o cientos— de prompts y dejas que la extensión los envíe, espere a que pasen los límites de uso, capture cada respuesta y descargue los resultados automáticamente. Está pensada para redactores, profesionales del marketing, ingenieros de prompts y creadores que usan ChatGPT a gran escala y están cansados de tener que vigilar la pestaña.

👉 **Descubre más y mira las demos en [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Qué hace ChatGPT Automation

* **🚀 Procesamiento de prompts por lotes a gran escala** — Carga una cola de prompts y olvídate. La extensión se encarga del envío, la generación y la recopilación de cada prompt de la lista.
* **💬 Generación masiva de texto** — Ejecuta muchos prompts de texto de ChatGPT uno tras otro con retardos configurables entre cada uno.
* **🧩 Ingredientes a Texto** — Adjunta imágenes de referencia o archivos de componentes a *cada* prompt para que todas las generaciones compartan el mismo contexto.
* **🖼️ Texto a Imagen por lotes** — Convierte una lista de descripciones en una carpeta llena de imágenes en una sola ejecución.
* **🔄 Transformaciones de Imagen a Imagen** — Aporta imágenes de origen más un prompt de texto para editarlas, cambiarles el estilo o escalarlas de forma masiva.
* **⚙️ Un panel de control completo:**
    * **Prompts simultáneos** — Procesa varios prompts en paralelo para reducir el tiempo total de la ejecución.
    * **Retardos inteligentes y aleatorios** — Espacia las peticiones para mantenerte por debajo de los límites de uso y parecer natural.
    * **Descarga automática** — Guarda cada resultado terminado en el disco sin hacer clic.
    * **Renombrado automático de archivos** — Mantén los resultados ordenados con nombres de archivo automáticos y predecibles.
    * **Guardar en carpeta** — Dirige las descargas de cada proyecto a su propia subcarpeta con nombre.
* **🎭 Adjuntar imágenes de personajes automáticamente** — Empareja archivos de imagen con los nombres de personajes que aparecen en tus prompts y los adjunta automáticamente.
* **📊 Panel de cola en vivo** — Sigue el progreso, los prompts activos y el estado desde el panel lateral en tiempo real.
* **🔧 Recuperación de errores con un clic** — Reinicia una generación atascada o fallida sin reiniciar todo el lote.
* **💳 Seguimiento de uso y plan** — Inicia sesión para ver tu plan y tu uso diario de prompts de un vistazo.
* **🌐 Siete idiomas de interfaz** — English, 中文, 한국어, 日本語, Deutsch, Français y Русский.

-----

## 📥 Instalación

### Desde la Chrome Web Store (recomendado)
1. Abre la [ficha de ChatGPT Automation](https://github.com/amzbase-com/chatgpt-automation-extension?hl=es) en la Chrome Web Store.
2. Haz clic en **Añadir a Chrome** y confirma.
3. Ancla la extensión a tu barra de herramientas para tenerla siempre a un clic.

Funciona en cualquier navegador basado en Chromium: Chrome, Edge, Brave, Arc y Opera.

-----

## 📖 Inicio rápido

1. **Abre ChatGPT.** Ve a [chatgpt.com](https://chatgpt.com) y asegúrate de haber iniciado sesión. La extensión solo se activa en las páginas de ChatGPT.
2. **Abre el panel lateral.** Haz clic en el icono de ChatGPT Automation en tu barra de herramientas.
3. **Configura las opciones de tu lote** en la pestaña **Control**:
   * **Prompts simultáneos** — cuántos se ejecutan a la vez.
   * **Retardo entre prompts** — cuánto esperar entre cada envío.
   * **Guardar en carpeta** — la subcarpeta para las descargas de este proyecto.
   * **Cambiar nombre de archivo automáticamente** — activa o desactiva el renombrado automático.
4. **Elige un modo** — Procesamiento de Texto, Ingredientes a Texto, Texto a Imagen o Imagen a Imagen.
5. **Pega tus prompts y pulsa Ejecutar.** La cola se encarga del resto.

-----

### 1. Modo Procesamiento de Texto

Genera un lote de respuestas escritas: correos electrónicos, resúmenes, descripciones, guiones.

1. Elige **Procesamiento de Texto**.
2. Escribe los prompts en el cuadro, separando cada uno con una **línea en blanco**.
3. O haz clic en **subir archivo .txt** para importar una lista de prompts desde un archivo de texto.
4. Pulsa **Ejecutar**.

**Ejemplo:**
```
Redacta un correo de seguimiento cordial para un cliente potencial que dejó de responder tras una demo.

Convierte estas notas de la versión en un registro de cambios de 3 frases para usuarios no técnicos.

Escribe 5 titulares publicitarios contundentes para una extensión de productividad de Chrome.
```

---

### 2. Modo Ingredientes a Texto

Procesa el mismo conjunto de imágenes o archivos junto a cada prompt: perfecto para describir productos, analizar capturas de pantalla o poner subtítulos a una serie.

1. Elige **Ingredientes a Texto**.
2. Sube las imágenes o los archivos de componentes que quieras incluir.
3. Introduce tus prompts (una línea en blanco entre cada uno). Cada prompt se ejecuta *con* las entradas subidas.
4. Opcionalmente, activa **Añadir imágenes de personajes automáticamente** para adjuntar archivos cuyos nombres coincidan con personajes de tus prompts.
5. En **Ajustes**, define **Máximo de imágenes de entrada por prompt** (1–3).
6. Pulsa **Ejecutar**.

---

### 3. Modo Texto a Imagen

Genera muchas imágenes a partir de muchas descripciones en un solo lote.

1. Elige **Texto a Imagen**.
2. Escribe una descripción de imagen por bloque, separadas por líneas en blanco.
3. Elige tu **Modelo de Imagen** en Ajustes.
4. Pulsa **Ejecutar**.

**Ejemplo:**
```
Una foto de producto minimalista de una taza de café de cerámica sobre una encimera de mármol, con luz suave de la mañana.

Una ilustración isométrica de una acogedora oficina en casa con plantas y tonos cálidos de madera.

Un icono de aplicación llamativo de diseño plano: un cohete dentro de un cuadrado redondeado, con fondo degradado.
```

---

### 4. Modo Imagen a Imagen

Transforma un conjunto de imágenes de origen con un prompt orientador: cambia el estilo, mejora o reinterpreta de forma masiva.

1. Elige **Imagen a Imagen**.
2. Sube las imágenes de origen.
3. Introduce tus prompts (una línea en blanco entre cada uno).
4. Opcionalmente, activa **Añadir imágenes de personajes automáticamente** para la coincidencia basada en el nombre de archivo.
5. En **Ajustes**, define **Máximo de imágenes de entrada por prompt** (1–10).
6. Pulsa **Ejecutar**.

---

## ⚙️ Referencia de Ajustes

Abre la pestaña **Ajustes** para afinar el comportamiento de ChatGPT Automation.

| Ajuste | Qué controla |
| :--- | :--- |
| **Modo predeterminado** | Qué modo se abre al iniciar el panel. |
| **Resultados por prompt (Texto)** | Número de respuestas de texto que se generan por prompt (1–4). |
| **Resultados por prompt (Imagen)** | Número de imágenes por prompt (1–50). |
| **Prompts simultáneos** | Cuántos prompts se ejecutan a la vez (1–6). |
| **Retardo aleatorio** | Espera aleatoria antes de iniciar el siguiente prompt. |
| **Modelo de texto** | Qué modelo de texto usa ChatGPT. |
| **Modelo de imagen** | Qué modelo gestiona la generación de texto a imagen. |
| **Modo de prompt predeterminado** | New Chat o Concat (fusionar con el siguiente prompt). El último prompt siempre usa New Chat. |
| **Modo de imagen predeterminado** | New Image o Last Image (encadenar a partir del resultado anterior). |
| **Máx. imágenes de entrada (Ingredientes)** | Imágenes adjuntas por prompt en el modo Ingredientes (1–3). |
| **Máx. imágenes de entrada (Imagen a Imagen)** | Imágenes de origen por prompt en el modo Imagen a Imagen (1–10). |
| **Máx. reintentos en caso de fallo** | Intentos de reintento cuando una generación falla (1–20). |
| **Descarga automática (Texto)** | Si el texto terminado se guarda automáticamente. |
| **Calidad de descarga automática (Imagen)** | Desactivada, o guardar con calidad 1K. |
| **Idioma** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Consejos para mejores lotes

1. **Empieza con prudencia.** Comienza con 1 prompt simultáneo y un retardo generoso, y ve subiendo cuando veas qué tolera tu cuenta.
2. **Gana a los límites de uso con retardos.** ¿Llegas a los límites? Sube el **Retardo aleatorio** antes de reducir la simultaneidad.
3. **Sé específico en los prompts.** Las instrucciones detalladas producen lotes mejores y más consistentes; los prompts vagos desperdician ejecuciones.
4. **Una línea en blanco = un prompt.** Separa siempre los prompts con una línea en blanco clara para que la cola los interprete correctamente.
5. **Organiza por proyecto.** Usa **Guardar en carpeta** para que cada lote acabe en su propio directorio etiquetado.
6. **Nombra las imágenes según los personajes.** Archivos como `hero.png` o `villain.jpg` se adjuntan automáticamente cuando **Añadir imágenes de personajes automáticamente** está activado.
7. **Encadena con Concat.** Usa el modo *Concat* para enlazar prompts en una sola conversación que se construye sobre sí misma.
8. **Encadena imágenes con Last Image.** En Imagen a Imagen, *Last Image* alimenta cada resultado al siguiente prompt.
9. **Recupérate rápido.** Si una ejecución se atasca, pulsa **Fix Error** en lugar de reiniciar toda la cola.

---

## 🔧 Solución de problemas

| Problema | Solución |
| :--- | :--- |
| **La extensión no se activa** | Confirma que estás en [chatgpt.com](https://chatgpt.com) y actualiza la página (Ctrl/Cmd+R). |
| **Las generaciones fallan continuamente** | Puede que ChatGPT esté sobrecargado. La extensión reintenta automáticamente según tu ajuste **Máx. reintentos**; usa **Fix Error** para recuperarte manualmente. |
| **Las descargas no se guardan** | **Desactiva** la opción "Preguntar dónde guardar cada archivo antes de descargarlo" en los ajustes de Chrome. |
| **Te pide iniciar sesión** | Inicia sesión en tu cuenta de ChatGPT en el mismo navegador. |
| **Error de conexión** | Actualiza la pestaña de ChatGPT. Si persiste, desactiva y vuelve a activar la extensión. |

---

## ❓ Preguntas frecuentes

**¿ChatGPT Automation es gratis?**
Sí: instálala desde la Chrome Web Store sin coste alguno. Consulta los últimos detalles en [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**¿Necesito una clave de API de OpenAI?**
No. ChatGPT Automation funciona directamente sobre tu sesión normal de chatgpt.com: sin clave de API y sin facturación adicional.

**¿El procesamiento por lotes hará que marquen mi cuenta?**
La extensión usa tu propia sesión con la sesión iniciada y añade retardos aleatorios que imitan el comportamiento humano. Mantente dentro de límites razonables, usa retardos generosos y evita la simultaneidad extrema para que el uso parezca natural.

**¿Cuántos prompts puedo poner en cola a la vez?**
No hay un tope rígido en la extensión: puedes cargar cientos. El rendimiento depende de los límites de uso de tu plan y de los retardos que configures.

**¿Puede generar imágenes de forma masiva?**
Sí. Usa **Texto a Imagen** para generar por lotes a partir de descripciones, o **Imagen a Imagen** para transformar imágenes existentes a gran escala.

**¿Funciona en Edge, Brave o Arc?**
Sí: en cualquier navegador basado en Chromium que admita extensiones de la Chrome Web Store.

**¿A dónde van mis prompts e imágenes?**
Todo permanece en local. Consulta **Privacidad y datos** más abajo.

---

## 🔒 Privacidad y datos

* **Se ejecuta en local.** Toda la lógica de automatización se ejecuta en tu navegador: tus prompts nunca pasan por nuestros servidores.
* **Sin recopilación de contenido.** No almacenamos ni transmitimos tus prompts, imágenes ni historial de chat.
* **Ajustes solo locales.** Las preferencias viven en el almacenamiento local de tu navegador y se sincronizan entre tus pestañas.

Todos los detalles de privacidad están publicados en [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Soporte y enlaces

* **Sitio web:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Consigue la extensión:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=es)
* **Informes de errores:** Usa el enlace "Reportar un error" dentro de la extensión.

---

## 📦 Versión

Versión actual: **0.1.0**

---

## 📜 Licencia

Copyright © 2026 ChatGPT Automation. Todos los derechos reservados. Este software es propietario; queda prohibida la copia o redistribución no autorizadas.

---

**Hecho para quienes usan ChatGPT a gran escala. Empieza a automatizar en [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
