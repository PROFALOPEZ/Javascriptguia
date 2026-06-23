<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Unidad: Interactividad en la Web con JavaScript</title>
    <!-- Tailwind CSS para un diseño moderno y fluido -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons para mejorar la interfaz visual -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        /* Estilos personalizados para transiciones suaves */
        .tab-content {
            display: none;
        }
        .tab-content.active {
            display: block;
        }
        /* Personalización del scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans min-h-screen flex flex-col">

    <!-- Encabezado Principal -->
    <header class="bg-gradient-to-r from-blue-600 to-indigo-700 text-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 py-6 sm:px-6 lg:px-8 flex flex-col md:flex-row md:items-center md:justify-between gap-4">
            <div>
                <span class="bg-blue-500 text-xs font-bold uppercase px-3 py-1 rounded-full text-white tracking-wider">Unidad Didáctica Práctica</span>
                <h1 class="text-3xl font-extrabold tracking-tight mt-1">Interactividad en Páginas Web (JavaScript)</h1>
                <p class="text-blue-100 mt-1 text-sm sm:text-base">Aprende programación del lado del cliente de forma interactiva y aplica los conceptos en tiempo real.</p>
            </div>
            <div class="flex items-center gap-3 bg-white/10 p-3 rounded-lg backdrop-blur-sm self-start md:self-auto">
                <i data-lucide="book-open" class="w-6 h-6 text-yellow-300"></i>
                <div class="text-xs">
                    <p class="font-bold text-white">Objetivo Principal:</p>
                    <p class="text-slate-200">Dar vida y dinamismo a tus proyectos HTML/CSS</p>
                </div>
            </div>
        </div>
    </header>

    <!-- Panel de Objetivos y Justificación -->
    <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mt-6 w-full">
        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 flex items-start gap-4">
                <div class="p-3 bg-blue-100 text-blue-600 rounded-lg">
                    <i data-lucide="compass" class="w-6 h-6"></i>
                </div>
                <div>
                    <h3 class="font-bold text-slate-900 text-base">¿Por qué JavaScript?</h3>
                    <p class="text-xs text-slate-600 mt-1 leading-relaxed">Permite que el navegador responda a las acciones del usuario sin recargar la página, haciendo que el proyecto final sea moderno, dinámico y totalmente profesional.</p>
                </div>
            </div>
            <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 flex items-start gap-4">
                <div class="p-3 bg-emerald-100 text-emerald-600 rounded-lg">
                    <i data-lucide="target" class="w-6 h-6"></i>
                </div>
                <div>
                    <h3 class="font-bold text-slate-900 text-base">Objetivos de la Unidad</h3>
                    <ul class="text-xs text-slate-600 mt-1 list-disc pl-4 space-y-1">
                        <li>Comprender la programación del lado del cliente.</li>
                        <li>Utilizar variables, funciones y detectar eventos.</li>
                        <li>Validar datos de formularios antes del envío.</li>
                    </ul>
                </div>
            </div>
            <div class="bg-white p-5 rounded-xl shadow-sm border border-slate-200 flex items-start gap-4">
                <div class="p-3 bg-amber-100 text-amber-600 rounded-lg">
                    <i data-lucide="code" class="w-6 h-6"></i>
                </div>
                <div>
                    <h3 class="font-bold text-slate-900 text-base">Metodología Activa</h3>
                    <p class="text-xs text-slate-600 mt-1 leading-relaxed">Esta guía contiene teoría compacta junto a un panel de pruebas donde puedes escribir, modificar y ejecutar código para observar el resultado de inmediato.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contenedor Principal de Contenidos e Interacción -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex-grow w-full">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <!-- Barra Lateral de Navegación de Contenidos -->
            <div class="lg:col-span-4 bg-white rounded-xl shadow-sm border border-slate-200 p-4 h-fit sticky top-6">
                <h2 class="text-sm font-bold uppercase tracking-wider text-slate-400 mb-4 px-2">Temario de la Unidad</h2>
                <nav class="space-y-1" id="tab-navigation">
                    <button onclick="switchTab('intro')" id="btn-intro" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-left text-sm font-medium transition-colors bg-blue-50 text-blue-700 border-l-4 border-blue-600">
                        <span class="flex items-center gap-2">
                            <i data-lucide="terminal" class="w-4 h-4"></i>
                            1. Introducción a JS y el DOM
                        </span>
                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </button>
                    <button onclick="switchTab('variables')" id="btn-variables" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-left text-sm font-medium transition-colors text-slate-600 hover:bg-slate-50 hover:text-slate-900">
                        <span class="flex items-center gap-2">
                            <i data-lucide="database" class="w-4 h-4"></i>
                            2. Variables y Funciones
                        </span>
                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </button>
                    <button onclick="switchTab('eventos')" id="btn-eventos" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-left text-sm font-medium transition-colors text-slate-600 hover:bg-slate-50 hover:text-slate-900">
                        <span class="flex items-center gap-2">
                            <i data-lucide="zap" class="w-4 h-4"></i>
                            3. Eventos e Interactividad
                        </span>
                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </button>
                    <button onclick="switchTab('formularios')" id="btn-formularios" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-left text-sm font-medium transition-colors text-slate-600 hover:bg-slate-50 hover:text-slate-900">
                        <span class="flex items-center gap-2">
                            <i data-lucide="check-square" class="w-4 h-4"></i>
                            4. Formularios y Validación
                        </span>
                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </button>
                    <button onclick="switchTab('integracion')" id="btn-integracion" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-left text-sm font-medium transition-colors text-slate-600 hover:bg-slate-50 hover:text-slate-900">
                        <span class="flex items-center gap-2">
                            <i data-lucide="layers" class="w-4 h-4"></i>
                            5. Proyecto de Integración
                        </span>
                        <i data-lucide="chevron-right" class="w-4 h-4"></i>
                    </button>
                </nav>

                <!-- Tarjeta informativa / Recordatorio en barra lateral -->
                <div class="mt-6 p-4 bg-slate-50 rounded-lg border border-slate-150">
                    <div class="flex gap-2 items-center text-slate-700 mb-1.5">
                        <i data-lucide="info" class="w-4 h-4 text-blue-500"></i>
                        <span class="text-xs font-bold uppercase">Consola de Depuración</span>
                    </div>
                    <p class="text-xs text-slate-500 leading-relaxed">
                        Usa el botón de ejecución en los editores de código para comprobar instantáneamente tus modificaciones o probar tus propios algoritmos interactivos.
                    </p>
                </div>
            </div>

            <!-- Contenido del Tema Seleccionado (Dinámico) -->
            <div class="lg:col-span-8 flex flex-col gap-6">

                <!-- TEMA 1: INTRODUCCIÓN A JAVASCRIPT Y EL DOM -->
                <div id="content-intro" class="tab-content active space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                            <span class="flex items-center justify-center w-8 h-8 rounded-lg bg-blue-100 text-blue-600 text-sm font-bold">1</span>
                            Introducción a JavaScript y el DOM
                        </h2>
                        <div class="prose prose-slate max-w-none mt-4 text-sm text-slate-600 space-y-3">
                            <p>
                                <strong>JavaScript (JS)</strong> es el lenguaje de programación estándar que se ejecuta en el navegador del usuario (lado del cliente). Mientras que HTML estructura el contenido y CSS define el estilo estético, JavaScript aporta el <strong>comportamiento interactivo</strong>.
                            </p>
                            <div class="bg-blue-50 p-4 rounded-lg border-l-4 border-blue-500 my-4 text-slate-700">
                                <h4 class="font-bold text-xs uppercase text-blue-800 mb-1">Concepto clave: El DOM (Document Object Model)</h4>
                                <p class="text-xs">
                                    El DOM es la representación estructurada que el navegador hace de tu HTML. JavaScript utiliza el DOM para acceder a los elementos, cambiarlos, eliminarlos o agregar nuevos de forma dinámica y sin tener que recargar la página completa.
                                </p>
                            </div>
                            <p>
                                Para vincular un script de JavaScript a tu archivo HTML, utilizamos la etiqueta <code>&lt;script&gt;</code>:
                            </p>
                            <pre class="bg-slate-900 text-slate-200 p-3 rounded-md text-xs font-mono overflow-x-auto">
&lt;!-- Archivo HTML externo --&gt;
&lt;script src="miscript.js"&gt;&lt;/script&gt;

&lt;!-- O código embebido al final del body --&gt;
&lt;script&gt;
    console.log("¡Hola desde el navegador!");
&lt;/script&gt;</pre>
                        </div>
                    </div>

                    <!-- Sandbox Interactivo para Tema 1 -->
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <div class="flex items-center justify-between border-b pb-3 mb-4">
                            <h3 class="font-bold text-slate-900 flex items-center gap-2 text-sm uppercase tracking-wide">
                                <i data-lucide="play-circle" class="w-4 h-4 text-indigo-500"></i> Práctica 1: Hola Mundo y manipulación básica
                            </h3>
                            <span class="text-xs text-slate-400">Edita y haz clic en Ejecutar</span>
                        </div>
                        <p class="text-xs text-slate-600 mb-4">
                            Modifica el texto dentro de la variable <code>mensaje</code> o cambia el color en el código y observa cómo cambia la caja de resultados.
                        </p>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-500 mb-1 uppercase">Código JavaScript:</label>
                                <textarea id="code-t1" class="w-full h-44 p-3 bg-slate-900 text-emerald-400 font-mono text-xs rounded-lg border border-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 leading-relaxed" spellcheck="false">// 1. Seleccionamos los elementos del DOM
const titulo = document.getElementById("titulo-practica1");
const caja = document.getElementById("contenedor-practica1");

// 2. Modificamos contenido y estilos usando JavaScript
titulo.textContent = "¡JavaScript ha tomado el control! ⚡";
caja.style.backgroundColor = "#dbeafe"; // Azul claro
caja.style.borderColor = "#2563eb";     // Azul fuerte
</textarea>
                            </div>
                            <div class="flex flex-col">
                                <label class="block text-xs font-bold text-slate-500 mb-1 uppercase">Vista Previa del DOM de prueba:</label>
                                <div id="contenedor-practica1" class="flex-grow p-4 bg-slate-100 border-2 border-dashed border-slate-300 rounded-lg flex flex-col justify-center items-center text-center transition-all duration-300">
                                    <h4 id="titulo-practica1" class="font-bold text-slate-800 text-sm">Este es el título original del HTML</h4>
                                    <p class="text-xs text-slate-500 mt-2">La caja inicial es gris y tiene bordes segmentados. Al presionar "Ejecutar", el script del lado izquierdo alterará este elemento en tiempo real.</p>
                                </div>
                            </div>
                        </div>
                        <div class="mt-4 flex justify-end">
                            <button onclick="runCode(1)" class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-xs px-4 py-2 rounded-lg flex items-center gap-1.5 shadow transition-all">
                                <i data-lucide="play" class="w-3.5 h-3.5"></i> Ejecutar Script
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TEMA 2: VARIABLES Y FUNCIONES -->
                <div id="content-variables" class="tab-content space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                            <span class="flex items-center justify-center w-8 h-8 rounded-lg bg-blue-100 text-blue-600 text-sm font-bold">2</span>
                            Variables y Funciones Básicas
                        </h2>
                        <div class="prose prose-slate max-w-none mt-4 text-sm text-slate-600 space-y-4">
                            <p>
                                Para estructurar cualquier algoritmo lógico básico, necesitamos almacenar datos en memoria (variables) y empaquetar bloques de instrucciones para que se ejecuten cuando sea necesario (funciones).
                            </p>
                            
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-4 my-2">
                                <div class="bg-slate-50 p-4 rounded-lg border border-slate-200">
                                    <h4 class="font-bold text-slate-800 text-xs uppercase mb-2 flex items-center gap-1.5"><i data-lucide="database" class="w-3.5 h-3.5 text-blue-500"></i> Declarando Variables</h4>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><code>let</code>: Permite declarar variables cuyo valor puede cambiar durante el tiempo de ejecución.</li>
                                        <li><code>const</code>: Declara una constante cuyo valor es fijo y no se puede reasignar.</li>
                                        <li><span class="text-red-500 font-bold">Evitar `var`</span>: Es una práctica antigua que posee problemas de alcance de bloque (scope).</li>
                                    </ul>
                                </div>
                                <div class="bg-slate-50 p-4 rounded-lg border border-slate-200">
                                    <h4 class="font-bold text-slate-800 text-xs uppercase mb-2 flex items-center gap-1.5"><i data-lucide="terminal" class="w-3.5 h-3.5 text-emerald-500"></i> Funciones</h4>
                                    <p class="text-xs leading-relaxed">
                                        Las funciones se declaran mediante la palabra clave <code>function</code>, opcionalmente reciben parámetros de entrada y devuelven un valor de salida usando <code>return</code>.
                                    </p>
                                    <pre class="bg-slate-900 text-emerald-400 p-2 rounded text-[11px] font-mono mt-2">
function saludar(nombre) {
  return "¡Hola, " + nombre + "!";
}</pre>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Sandbox Interactivo para Tema 2 -->
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <div class="flex items-center justify-between border-b pb-3 mb-4">
                            <h3 class="font-bold text-slate-900 flex items-center gap-2 text-sm uppercase tracking-wide">
                                <i data-lucide="play-circle" class="w-4 h-4 text-indigo-500"></i> Práctica 2: Calculadora de Área de Rectángulos
                            </h3>
                            <span class="text-xs text-slate-400">Prueba modificando los valores</span>
                        </div>
                        <p class="text-xs text-slate-600 mb-4">
                            En esta práctica, definiremos variables para la base y la altura de una figura geométrica y una función que calcule de forma dinámica su área de superficie.
                        </p>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-500 mb-1 uppercase">Código JavaScript (Variables y Cálculos):</label>
                                <textarea id="code-t2" class="w-full h-48 p-3 bg-slate-900 text-emerald-400 font-mono text-xs rounded-lg border border-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 leading-relaxed" spellcheck="false">// 1. Definición de variables de entrada
let base = 15;
let altura = 8;

// 2. Función para realizar el cálculo matemático
function calcularArea(b, a) {
    return b * a;
}

// 3. Obtener el resultado llamando a la función
let areaTotal = calcularArea(base, altura);

// 4. Pintar el resultado en el DOM interactivo
document.getElementById("res-base").textContent = base + " m";
document.getElementById("res-altura").textContent = altura + " m";
document.getElementById("res-area").textContent = areaTotal + " m²";
</textarea>
                            </div>
                            <div class="flex flex-col justify-between bg-slate-50 p-4 rounded-lg border border-slate-200">
                                <div>
                                    <span class="text-xs font-bold uppercase text-slate-400">Resultado Procesado en Vivo:</span>
                                    <div class="mt-3 space-y-2">
                                        <div class="flex justify-between items-center text-xs py-1.5 border-b">
                                            <span class="text-slate-500">Valor de Base:</span>
                                            <span id="res-base" class="font-bold text-slate-800 font-mono">--</span>
                                        </div>
                                        <div class="flex justify-between items-center text-xs py-1.5 border-b">
                                            <span class="text-slate-500">Valor de Altura:</span>
                                            <span id="res-altura" class="font-bold text-slate-800 font-mono">--</span>
                                        </div>
                                        <div class="flex justify-between items-center text-xs py-2 bg-indigo-50 px-2 rounded">
                                            <span class="text-indigo-700 font-semibold">Área Calculada (Fórmula):</span>
                                            <span id="res-area" class="font-extrabold text-indigo-900 font-mono text-sm">--</span>
                                        </div>
                                    </div>
                                </div>
                                <p class="text-[11px] text-slate-400 leading-normal mt-4">
                                    <strong>Consejo pedagógico:</strong> Intenta cambiar la base por un número flotante como <code>15.5</code> o la altura por <code>12</code> en el panel de la izquierda y haz clic en Ejecutar para ver la actualización inmediata.
                                </p>
                            </div>
                        </div>
                        <div class="mt-4 flex justify-end">
                            <button onclick="runCode(2)" class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-xs px-4 py-2 rounded-lg flex items-center gap-1.5 shadow transition-all">
                                <i data-lucide="play" class="w-3.5 h-3.5"></i> Calcular Área
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TEMA 3: EVENTOS Y BOTONES INTERACTIVOS -->
                <div id="content-eventos" class="tab-content space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                            <span class="flex items-center justify-center w-8 h-8 rounded-lg bg-blue-100 text-blue-600 text-sm font-bold">3</span>
                            Eventos e Interactividad
                        </h2>
                        <div class="prose prose-slate max-w-none mt-4 text-sm text-slate-600 space-y-3">
                            <p>
                                Un <strong>evento</strong> es cualquier acción que el usuario realiza en la página web, tal como un clic, mover el puntero del mouse, presionar una tecla del teclado, o redimensionar la ventana.
                            </p>
                            <p>
                                Para responder a un evento, asociamos un "escuchador de eventos" (<code>addEventListener</code>) a un elemento del DOM específico:
                            </p>
                            <pre class="bg-slate-900 text-emerald-400 p-3 rounded-md text-xs font-mono overflow-x-auto">
const boton = document.getElementById("miBoton");

// Escuchar el evento de click de forma limpia
boton.addEventListener("click", function() {
    console.log("¡Hiciste click en el botón!");
});</pre>
                            <h4 class="font-bold text-slate-800 text-xs uppercase mt-4 mb-2">Eventos de uso común:</h4>
                            <div class="grid grid-cols-1 md:grid-cols-3 gap-3 text-xs">
                                <div class="p-2.5 bg-slate-50 rounded border">
                                    <strong class="text-blue-600">click</strong>
                                    <p class="text-slate-500 mt-0.5">Se activa cuando un usuario pulsa sobre un elemento.</p>
                                </div>
                                <div class="p-2.5 bg-slate-50 rounded border">
                                    <strong class="text-blue-600">mouseover / mouseout</strong>
                                    <p class="text-slate-500 mt-0.5">Detecta cuando el mouse entra o sale del área de un botón o elemento.</p>
                                </div>
                                <div class="p-2.5 bg-slate-50 rounded border">
                                    <strong class="text-blue-600">input / change</strong>
                                    <p class="text-slate-500 mt-0.5">Se activa cuando un usuario escribe o cambia el valor de un campo de formulario.</p>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Sandbox Interactivo para Tema 3 -->
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <div class="flex items-center justify-between border-b pb-3 mb-4">
                            <h3 class="font-bold text-slate-900 flex items-center gap-2 text-sm uppercase tracking-wide">
                                <i data-lucide="play-circle" class="w-4 h-4 text-indigo-500"></i> Práctica 3: Contador de Clics Interactivos
                            </h3>
                            <span class="text-xs text-slate-400">Edita el código para alterar la lógica del evento</span>
                        </div>
                        <p class="text-xs text-slate-600 mb-4">
                            El siguiente script configura un contador que se incrementa en cada clic. También asociaremos un evento <code>mouseover</code> para cambiar el color del botón temporalmente.
                        </p>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-500 mb-1 uppercase">Código JavaScript (Eventos):</label>
                                <textarea id="code-t3" class="w-full h-48 p-3 bg-slate-900 text-emerald-400 font-mono text-xs rounded-lg border border-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 leading-relaxed" spellcheck="false">// 1. Inicialización del estado
let clics = 0;
const boton = document.getElementById("btn-pulsador");
const visor = document.getElementById("contador-visor");

// 2. Evento Click: Sumar al contador
boton.onclick = function() {
    clics += 1;
    visor.textContent = clics;
    
    // Si llegamos a 10, cambiamos el estilo a modo de logro
    if (clics >= 10) {
        visor.className = "text-3xl font-black text-rose-600 animate-bounce";
    }
};

// 3. Evento MouseEnter: Efecto interactivo adicional
boton.onmouseenter = function() {
    boton.textContent = "¡Presióname ya! 🔥";
};

boton.onmouseleave = function() {
    boton.textContent = "Hacer Click aquí";
};
</textarea>
                            </div>
                            <div class="flex flex-col justify-center items-center bg-indigo-50/50 p-6 rounded-lg border border-indigo-100 text-center gap-4">
                                <div>
                                    <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest block mb-1">Visor de Estado</span>
                                    <div id="contador-visor" class="text-4xl font-extrabold text-slate-800">
                                        0
                                    </div>
                                    <p class="text-xs text-slate-500 mt-2">Número total de clics registrados</p>
                                </div>
                                <button id="btn-pulsador" class="bg-indigo-600 hover:bg-indigo-700 text-white font-bold text-xs py-3 px-6 rounded-full shadow-md transition-all active:scale-95">
                                    Hacer Click aquí
                                </button>
                                <button onclick="resetT3()" class="text-[10px] text-slate-400 underline hover:text-slate-600">Reiniciar Contador</button>
                            </div>
                        </div>
                        <div class="mt-4 flex justify-between items-center">
                            <span class="text-xs text-amber-600 font-medium bg-amber-50 px-2 py-1 rounded">⚠️ Primero pulsa en "Activar Eventos" para iniciar la escucha de eventos del lado derecho.</span>
                            <button onclick="runCode(3)" class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-xs px-4 py-2 rounded-lg flex items-center gap-1.5 shadow transition-all">
                                <i data-lucide="zap" class="w-3.5 h-3.5"></i> Activar Eventos
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TEMA 4: FORMULARIOS Y VALIDACIONES SIMPLES -->
                <div id="content-formularios" class="tab-content space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                            <span class="flex items-center justify-center w-8 h-8 rounded-lg bg-blue-100 text-blue-600 text-sm font-bold">4</span>
                            Formularios y Validaciones
                        </h2>
                        <div class="prose prose-slate max-w-none mt-4 text-sm text-slate-600 space-y-3">
                            <p>
                                Una de las aplicaciones comerciales y prácticas más importantes de JavaScript es la <strong>validación de datos del lado del cliente</strong>. Esto evita enviar información incompleta, incorrecta o nula hacia los servidores y mejora la experiencia de usuario.
                            </p>
                            <p>
                                Interceptamos el evento <code>submit</code> del formulario, validamos las reglas con estructuras de control condicional (<code>if</code>), y bloqueamos el envío usando <code>event.preventDefault()</code> si algo es incorrecto.
                            </p>
                            
                            <div class="bg-amber-50 p-4 rounded-lg border-l-4 border-amber-500 text-slate-700 my-4 text-xs space-y-1.5">
                                <p class="font-bold text-amber-800 uppercase text-[11px] mb-1">Reglas de validación comunes implementadas con JavaScript:</p>
                                <p>• <strong>Campo requerido:</strong> Verificar si el valor del input está vacío usando <code>valor.trim() === ""</code>.</p>
                                <p>• <strong>Contraseñas seguras:</strong> Validar longitud mínima de seguridad: <code>password.length >= 8</code>.</p>
                                <p>• <strong>Formato correo electrónico:</strong> Uso de expresiones regulares básicas para corroborar un patrón con un carácter <code>@</code>.</p>
                            </div>
                        </div>
                    </div>

                    <!-- Sandbox Interactivo para Tema 4 -->
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <div class="flex items-center justify-between border-b pb-3 mb-4">
                            <h3 class="font-bold text-slate-900 flex items-center gap-2 text-sm uppercase tracking-wide">
                                <i data-lucide="play-circle" class="w-4 h-4 text-indigo-500"></i> Práctica 4: Formulario de Registro con Validación en Tiempo Real
                            </h3>
                            <span class="text-xs text-slate-400">Edita la validación para agregar nuevas reglas</span>
                        </div>
                        <p class="text-xs text-slate-600 mb-4">
                            Modifica o analiza la lógica del script izquierdo. Ésta valida que el campo de nombre no esté vacío y que la clave posea una extensión segura de caracteres.
                        </p>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-500 mb-1 uppercase">Código de Validación JavaScript:</label>
                                <textarea id="code-t4" class="w-full h-56 p-3 bg-slate-900 text-emerald-400 font-mono text-xs rounded-lg border border-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500 leading-relaxed" spellcheck="false">// Capturamos los campos del formulario
const inputNombre = document.getElementById("reg-nombre");
const inputClave = document.getElementById("reg-clave");
const cajaFeedback = document.getElementById("feedback-mensaje");

// Evento que se ejecuta al enviar
document.getElementById("form-practica4").onsubmit = function(event) {
    // 1. Evitamos que el formulario intente recargar la página
    event.preventDefault();
    
    // 2. Limpieza de variables para evaluación
    let nombre = inputNombre.value.trim();
    let clave = inputClave.value;
    
    // 3. Reglas de Validación Condicionales (IF / ELSE)
    if (nombre === "") {
        mostrarError("Por favor, ingresa tu nombre de usuario.");
        return;
    }
    
    if (clave.length < 6) {
        mostrarError("La contraseña debe tener mínimo 6 caracteres.");
        return;
    }
    
    // 4. Si todas las validaciones son exitosas
    mostrarExito("¡Registro completado de forma correcta! 🎉");
};

function mostrarError(mensaje) {
    cajaFeedback.className = "p-3 rounded text-xs bg-red-100 text-red-700 font-medium";
    cajaFeedback.textContent = mensaje;
}

function mostrarExito(mensaje) {
    cajaFeedback.className = "p-3 rounded text-xs bg-emerald-100 text-emerald-700 font-medium";
    cajaFeedback.textContent = mensaje;
}
</textarea>
                            </div>
                            <div class="bg-slate-50 p-4 rounded-lg border border-slate-200 flex flex-col justify-between">
                                <form id="form-practica4" class="space-y-3">
                                    <span class="text-xs font-bold uppercase text-slate-400 block mb-1">Formulario de Prueba</span>
                                    <div>
                                        <label class="block text-[11px] font-bold text-slate-600 mb-1">Nombre de Usuario:</label>
                                        <input type="text" id="reg-nombre" placeholder="Ej. juan_perez" class="w-full p-2 border rounded text-xs focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                                    </div>
                                    <div>
                                        <label class="block text-[11px] font-bold text-slate-600 mb-1">Contraseña de Acceso:</label>
                                        <input type="password" id="reg-clave" placeholder="Ingresa tu clave" class="w-full p-2 border rounded text-xs focus:ring-2 focus:ring-indigo-500 focus:outline-none">
                                    </div>
                                    <button type="submit" class="w-full bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs py-2 rounded shadow transition-all">
                                        Enviar Datos de Registro
                                    </button>
                                </form>
                                <div class="mt-4">
                                    <div id="feedback-mensaje" class="p-3 rounded text-xs bg-blue-50 text-blue-700 border border-blue-200">
                                        Completa el formulario y presiona "Enviar" para ejecutar el script de validación.
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="mt-4 flex justify-between items-center">
                            <span class="text-xs text-amber-600 font-medium bg-amber-50 px-2 py-1 rounded">⚠️ Asegúrate de presionar primero "Vincular Script" para activar este validador en tu formulario.</span>
                            <button onclick="runCode(4)" class="bg-indigo-600 hover:bg-indigo-700 text-white font-semibold text-xs px-4 py-2 rounded-lg flex items-center gap-1.5 shadow transition-all">
                                <i data-lucide="check-square" class="w-3.5 h-3.5"></i> Vincular Script
                            </button>
                        </div>
                    </div>
                </div>

                <!-- TEMA 5: PROYECTO DE INTEGRACIÓN (EJEMPLO PRÁCTICO REAL) -->
                <div id="content-integracion" class="tab-content space-y-6">
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <h2 class="text-xl font-bold text-slate-900 flex items-center gap-2">
                            <span class="flex items-center justify-center w-8 h-8 rounded-lg bg-blue-100 text-blue-600 text-sm font-bold">5</span>
                            Proyecto de Integración: Carrito de Compras Básico
                        </h2>
                        <div class="prose prose-slate max-w-none mt-4 text-sm text-slate-600 space-y-3">
                            <p>
                                Para poner a prueba todo lo aprendido en la unidad de manera global, te mostramos un <strong>mini-proyecto comercial</strong>: un sistema de catálogo de productos interactivo donde los estudiantes integran arrays, manipulación del DOM, cálculo matemático básico y actualización visual de componentes dinámicos.
                            </p>
                            <p>
                                Analiza y ejecuta el código a continuación para interactuar directamente con un catálogo interactivo con carrito de compras integrado:
                            </p>
                        </div>
                    </div>

                    <!-- Sandbox Interactivo para Tema 5 -->
                    <div class="bg-white p-6 rounded-xl shadow-sm border border-slate-200">
                        <div class="flex items-center justify-between border-b pb-3 mb-4">
                            <h3 class="font-bold text-slate-900 flex items-center gap-2 text-sm uppercase tracking-wide">
                                <i data-lucide="shopping-cart" class="w-4 h-4 text-indigo-500"></i> Proyecto Final: Catálogo de Gadgets y Carrito
                            </h3>
                            <span class="text-xs text-slate-400">Interactividad completa de e-commerce</span>
                        </div>
                        
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                            <!-- Lado Izquierdo: Catálogo de Productos -->
                            <div class="space-y-4">
                                <h4 class="font-bold text-xs text-slate-500 uppercase tracking-wider">Catálogo de Productos Disponibles</h4>
                                
                                <div class="grid grid-cols-1 gap-3">
                                    <!-- Producto 1 -->
                                    <div class="p-3 bg-white rounded-lg border flex items-center justify-between shadow-sm hover:border-indigo-500 transition-colors">
                                        <div class="flex items-center gap-3">
                                            <div class="w-10 h-10 bg-indigo-100 text-indigo-600 rounded-lg flex items-center justify-center">
                                                <i data-lucide="headphones" class="w-5 h-5"></i>
                                            </div>
                                            <div>
                                                <h5 class="text-xs font-bold text-slate-800">Auriculares Premium</h5>
                                                <p class="text-[10px] text-slate-400">$59.99</p>
                                            </div>
                                        </div>
                                        <button onclick="agregarAlCarrito('Auriculares Premium', 59.99)" class="bg-indigo-600 hover:bg-indigo-700 text-white text-[10px] font-bold px-3 py-1.5 rounded-md flex items-center gap-1 transition-all">
                                            <i data-lucide="plus-circle" class="w-3 h-3"></i> Agregar
                                        </button>
                                    </div>
                                    <!-- Producto 2 -->
                                    <div class="p-3 bg-white rounded-lg border flex items-center justify-between shadow-sm hover:border-indigo-500 transition-colors">
                                        <div class="flex items-center gap-3">
                                            <div class="w-10 h-10 bg-emerald-100 text-emerald-600 rounded-lg flex items-center justify-center">
                                                <i data-lucide="watch" class="w-5 h-5"></i>
                                            </div>
                                            <div>
                                                <h5 class="text-xs font-bold text-slate-800">Smartwatch Deportivo</h5>
                                                <p class="text-[10px] text-slate-400">$89.50</p>
                                            </div>
                                        </div>
                                        <button onclick="agregarAlCarrito('Smartwatch Deportivo', 89.50)" class="bg-indigo-600 hover:bg-indigo-700 text-white text-[10px] font-bold px-3 py-1.5 rounded-md flex items-center gap-1 transition-all">
                                            <i data-lucide="plus-circle" class="w-3 h-3"></i> Agregar
                                        </button>
                                    </div>
                                    <!-- Producto 3 -->
                                    <div class="p-3 bg-white rounded-lg border flex items-center justify-between shadow-sm hover:border-indigo-500 transition-colors">
                                        <div class="flex items-center gap-3">
                                            <div class="w-10 h-10 bg-amber-100 text-amber-600 rounded-lg flex items-center justify-center">
                                                <i data-lucide="mouse" class="w-5 h-5"></i>
                                            </div>
                                            <div>
                                                <h5 class="text-xs font-bold text-slate-800">Mouse Ergonómico</h5>
                                                <p class="text-[10px] text-slate-400">$35.00</p>
                                            </div>
                                        </div>
                                        <button onclick="agregarAlCarrito('Mouse Ergonómico', 35.00)" class="bg-indigo-600 hover:bg-indigo-700 text-white text-[10px] font-bold px-3 py-1.5 rounded-md flex items-center gap-1 transition-all">
                                            <i data-lucide="plus-circle" class="w-3 h-3"></i> Agregar
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <!-- Lado Derecho: Carrito de Compras Dinámico -->
                            <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 flex flex-col justify-between min-h-[250px]">
                                <div>
                                    <div class="flex items-center justify-between border-b pb-2 mb-3">
                                        <h4 class="font-bold text-xs text-slate-700 uppercase flex items-center gap-1.5">
                                            <i data-lucide="shopping-bag" class="w-4 h-4 text-indigo-500"></i> Mi Carrito de Compras
                                        </h4>
                                        <span id="items-count" class="bg-indigo-100 text-indigo-800 text-[10px] font-extrabold px-2 py-0.5 rounded-full">0 artículos</span>
                                    </div>

                                    <!-- Lista Dinámica de Compras -->
                                    <div id="lista-carrito" class="space-y-2 max-h-36 overflow-y-auto pr-1">
                                        <!-- Mensaje vacío inicial -->
                                        <p id="carrito-vacio-msg" class="text-xs text-slate-400 text-center py-6 italic">Tu carrito de compras está vacío actualmente.</p>
                                    </div>
                                </div>

                                <!-- Subtotal y Total -->
                                <div class="border-t pt-3 mt-4 space-y-1.5">
                                    <div class="flex justify-between items-center text-xs">
                                        <span class="text-slate-500">Subtotal estimado:</span>
                                        <span id="subtotal-visor" class="font-bold text-slate-800">$0.00</span>
                                    </div>
                                    <div class="flex justify-between items-center text-xs">
                                        <span class="text-slate-500">I.V.A. (15%):</span>
                                        <span id="iva-visor" class="font-bold text-slate-800">$0.00</span>
                                    </div>
                                    <div class="flex justify-between items-center text-sm font-extrabold bg-white p-2 rounded border border-slate-150">
                                        <span class="text-indigo-800">Total a pagar:</span>
                                        <span id="total-visor" class="text-indigo-900 font-mono text-base">$0.00</span>
                                    </div>
                                    <div class="flex gap-2 mt-2">
                                        <button onclick="vaciarCarrito()" class="w-1/3 bg-slate-200 hover:bg-slate-300 text-slate-700 text-[10px] font-bold py-2 rounded transition-colors">
                                            Vaciar Todo
                                        </button>
                                        <button onclick="procesarCompra()" class="w-2/3 bg-indigo-600 hover:bg-indigo-700 text-white text-[10px] font-bold py-2 rounded shadow transition-colors">
                                            Confirmar Pedido
                                        </button>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Panel de Explicación de Código de Proyecto -->
                        <div class="mt-6 bg-slate-900 text-slate-200 p-4 rounded-lg">
                            <h4 class="font-bold text-xs uppercase text-slate-400 mb-2 flex items-center gap-1.5">
                                <i data-lucide="help-circle" class="w-4 h-4 text-amber-400"></i> ¿Cómo funciona el proyecto de integración por detrás?
                            </h4>
                            <p class="text-[11px] text-slate-400 leading-relaxed">
                                Este proyecto utiliza un <strong>Array de objetos</strong> (<code>let carrito = []</code>) para almacenar temporalmente los productos seleccionados. Al hacer clic en agregar, llamamos a la función <code>agregarAlCarrito(nombre, precio)</code>, que añade el elemento al array, realiza la suma total utilizando un bucle (o sumatoria de valores), calcula el impuesto final (IVA 15%) y manipula dinámicamente el DOM para dibujar la nueva lista de compra sin refrescar la página.
                            </p>
                        </div>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <!-- Modal para Mensajes amigables de Compra o Logs (Evitando alertas molestas) -->
    <div id="modal-feedback" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm hidden flex items-center justify-center z-50 p-4">
        <div class="bg-white rounded-xl shadow-2xl max-w-sm w-full p-6 text-center transform scale-95 transition-all duration-300">
            <div id="modal-icono" class="w-12 h-12 rounded-full mx-auto flex items-center justify-center mb-4">
                <!-- Icono dinámico -->
            </div>
            <h3 id="modal-titulo" class="text-lg font-bold text-slate-900 mb-2">Mensaje del Navegador</h3>
            <p id="modal-descripcion" class="text-xs text-slate-600 leading-relaxed mb-6">Descripción del evento ejecutado de forma interactiva.</p>
            <button onclick="cerrarModal()" class="w-full bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs py-2.5 rounded-lg shadow-md transition-colors">
                Entendido / Continuar
            </button>
        </div>
    </div>

    <!-- Pie de Página Informativo -->
    <footer class="bg-slate-900 text-slate-400 py-6 mt-12 border-t border-slate-800">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center text-xs space-y-2">
            <p class="font-semibold text-slate-300">Unidad 3: Introducción a la Interactividad en Sitios Web</p>
            <p>Diseñado con fines pedagógicos y autodidactas. Modifica libremente el código para ver el comportamiento de las APIs web.</p>
        </div>
    </footer>

    <!-- LÓGICA DE CONTROL DE LA GUÍA INTERACTIVA (JS) -->
    <script>
        // Inicializar Lucide Icons
        lucide.createIcons();

        // Control del Tab Switching (Navegación de Temas)
        function switchTab(tabId) {
            // Ocultar todos los bloques de contenido
            document.querySelectorAll('.tab-content').forEach(content => {
                content.classList.remove('active');
            });
            // Remover estilos activos de todos los botones de navegación
            const navContainer = document.getElementById('tab-navigation');
            navContainer.querySelectorAll('button').forEach(btn => {
                btn.className = "w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-left text-sm font-medium transition-colors text-slate-600 hover:bg-slate-50 hover:text-slate-900";
            });

            // Mostrar el bloque seleccionado
            document.getElementById(`content-${tabId}`).classList.add('active');
            
            // Colocar estilo activo al botón correspondiente
            const activeBtn = document.getElementById(`btn-${tabId}`);
            activeBtn.className = "w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-left text-sm font-medium transition-colors bg-blue-50 text-blue-700 border-l-4 border-blue-600";
        }

        // Ejecutor seguro de los Sandboxes Interactivos (eval)
        function runCode(temaId) {
            const rawCode = document.getElementById(`code-t${temaId}`).value;
            try {
                // Ejecutamos de manera local para el ámbito de la simulación del DOM interactivo
                const execute = new Function(rawCode);
                execute();
                
                // Mostrar confirmación
                if (temaId === 1 || temaId === 2) {
                    mostrarAlertaModal("Éxito de Ejecución", "El script de JS se ha ejecutado exitosamente. Observa cómo han cambiado los contenedores y los datos en vivo.", "success");
                } else if (temaId === 3) {
                    mostrarAlertaModal("Eventos Activados", "Los escuchadores de eventos click, mouseenter y mouseleave están listos en el botón. ¡Pruébalo haciendo clic sobre él!", "info");
                } else if (temaId === 4) {
                    mostrarAlertaModal("Script Vinculado", "La validación personalizada ha sido enlazada. Ahora intenta enviar el formulario de registro con campos vacíos o claves inseguras.", "info");
                }
            } catch (error) {
                mostrarAlertaModal("Error en tu Código", "Hubo un error de sintaxis en el script: " + error.message, "error");
            }
        }

        // Funciones auxiliares para resets de prácticas
        function resetT3() {
            const visor = document.getElementById("contador-visor");
            visor.textContent = "0";
            visor.className = "text-4xl font-extrabold text-slate-800";
            mostrarAlertaModal("Reset Completado", "El contador se ha reiniciado a 0.", "info");
        }

        // LÓGICA DEL PROYECTO DE INTEGRACIÓN (TEMA 5)
        let carrito = [];

        function agregarAlCarrito(nombre, precio) {
            carrito.push({ nombre, precio });
            actualizarUI();
        }

        function vaciarCarrito() {
            carrito = [];
            actualizarUI();
        }

        function actualizarUI() {
            const lista = document.getElementById("lista-carrito");
            const itemsCount = document.getElementById("items-count");
            const emptyMsg = document.getElementById("carrito-vacio-msg");
            
            const subtotalVisor = document.getElementById("subtotal-visor");
            const ivaVisor = document.getElementById("iva-visor");
            const totalVisor = document.getElementById("total-visor");

            // Limpieza inicial
            lista.innerHTML = "";

            if (carrito.length === 0) {
                lista.appendChild(emptyMsg);
                itemsCount.textContent = "0 artículos";
                subtotalVisor.textContent = "$0.00";
                ivaVisor.textContent = "$0.00";
                totalVisor.textContent = "$0.00";
                return;
            }

            // Renderizar items del carrito
            itemsCount.textContent = `${carrito.length} ${carrito.length === 1 ? 'artículo' : 'artículos'}`;
            let subtotal = 0;

            carrito.forEach((item, index) => {
                subtotal += item.precio;

                const itemDiv = document.createElement("div");
                itemDiv.className = "flex justify-between items-center bg-white p-2 rounded border border-slate-150 text-xs shadow-sm";
                itemDiv.innerHTML = `
                    <span class="font-medium text-slate-700">${item.nombre}</span>
                    <div class="flex items-center gap-2">
                        <span class="font-mono text-slate-500">$${item.precio.toFixed(2)}</span>
                        <button onclick="eliminarDelCarrito(${index})" class="text-red-500 hover:text-red-700">
                            <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                        </button>
                    </div>
                `;
                lista.appendChild(itemDiv);
            });

            // Re-renderizar iconos cargados dinámicamente
            lucide.createIcons();

            // Cálculos finales e impuestos
            let iva = subtotal * 0.15;
            let total = subtotal + iva;

            subtotalVisor.textContent = `$${subtotal.toFixed(2)}`;
            ivaVisor.textContent = `$${iva.toFixed(2)}`;
            totalVisor.textContent = `$${total.toFixed(2)}`;
        }

        function eliminarDelCarrito(index) {
            carrito.splice(index, 1);
            actualizarUI();
        }

        function procesarCompra() {
            if (carrito.length === 0) {
                mostrarAlertaModal("Carrito Vacío", "No tienes productos en tu carrito de compras para procesar el pedido.", "error");
                return;
            }
            mostrarAlertaModal("¡Pedido Procesado!", "¡Excelente! Los eventos dinámicos y el cálculo se ejecutaron a la perfección mediante JavaScript interactivo del lado del cliente.", "success");
            vaciarCarrito();
        }

        // Lógica del Modal Customizado de Feedback (Evitando Alert de navegador)
        function mostrarAlertaModal(titulo, desc, tipo) {
            const modal = document.getElementById("modal-feedback");
            const mTitulo = document.getElementById("modal-titulo");
            const mDesc = document.getElementById("modal-descripcion");
            const mIcono = document.getElementById("modal-icono");

            mTitulo.textContent = titulo;
            mDesc.textContent = desc;

            if (tipo === "success") {
                mIcono.className = "w-12 h-12 rounded-full mx-auto flex items-center justify-center mb-4 bg-emerald-100 text-emerald-600";
                mIcono.innerHTML = `<i data-lucide="check-circle-2" class="w-6 h-6"></i>`;
            } else if (tipo === "info") {
                mIcono.className = "w-12 h-12 rounded-full mx-auto flex items-center justify-center mb-4 bg-blue-100 text-blue-600";
                mIcono.innerHTML = `<i data-lucide="info" class="w-6 h-6"></i>`;
            } else {
                mIcono.className = "w-12 h-12 rounded-full mx-auto flex items-center justify-center mb-4 bg-red-100 text-red-600";
                mIcono.innerHTML = `<i data-lucide="alert-triangle" class="w-6 h-6"></i>`;
            }

            // Volver a renderizar icono del modal
            lucide.createIcons();

            modal.classList.remove("hidden");
        }

        function cerrarModal() {
            document.getElementById("modal-feedback").classList.add("hidden");
        }
    </script>
</body>
</html>
