<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panel Interactivo: Día del Sobregiro de la Tierra</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;660;700&display=swap" rel="stylesheet">
    <style>
        /* General page styles, adapted from the Brand Identity Manual */
        body {
            font-family: 'Montserrat', sans-serif;
            background-color: #F8F8F8; /* A light gray for the background */
            color: #1A2403; /* Dark green from the manual */
        }
        .chart-container {
            position: relative;
            height: 300px;
            width: 100%;
            max-width: 450px;
            margin: auto;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 350px;
            }
        }
        .nav-link {
            transition: color 0.3s, border-bottom-color 0.3s;
            border-bottom: 2px solid transparent;
        }
        .nav-link.active, .nav-link:hover {
            color: #FFCE00; /* Yellow from the manual */
            border-bottom-color: #FFCE00;
        }
        .tab-button {
            transition: background-color 0.3s, color 0.3s, border-bottom-color 0.3s;
            border-bottom-width: 2px;
            border-bottom-style: solid;
            border-bottom-color: transparent;
        }
        .tab-button.active {
            background-color: #1A2403;
            color: white;
            border-bottom-color: #C8FF01; /* Light green accent */
        }
        .consequence-card {
            transition: transform 0.3s, box-shadow 0.3s;
            cursor: pointer;
        }
        .consequence-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
        }
        /* Styles for the decorative mascot */
        .mascot-image {
            max-width: 150px;
            height: auto;
            position: absolute;
            right: -20px;
            top: -20px;
            transform: rotate(10deg);
            z-index: 10;
        }
        /* Styles for the parent container of the watermark */
        #solutions-content {
            position: relative;
            background-color: #f3f4f6; /* Light gray background */
            z-index: 1; /* Ensure this element is above its siblings */
        }
        /* Styles for the watermark to improve legibility */
        #solutions-content::after {
            content: '';
            background-image: url("https://raw.githubusercontent.com/Caroltg/imagenes/main/MarcadeAgua.png");
            background-repeat: no-repeat;
            background-position: center;
            background-size: 300px; /* Adjust size to be a watermark */
            opacity: 0.2; /* Aumentar la opacidad para que sea más visible */
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1; /* Place the pseudo-element behind the content */
        }
        /* New styles for the drivers section content */
        .drivers-tab-content {
            display: none;
            flex-direction: column;
            gap: 1.5rem;
            align-items: center;
        }
        .drivers-tab-content.active {
            display: flex;
        }
        .drivers-tab-content .prose {
            max-width: 100%;
        }
        /* Adjustments for chart container inside drivers content */
        .drivers-chart-container {
            position: relative;
            height: 250px; /* Smaller height for drivers charts */
            width: 100%;
            max-width: 400px; /* Consistent max-width */
            margin: auto;
        }
        /* Styles for the new video background in the hero section */
        #hero {
            position: relative; /* Essential for positioning the video */
            height: 100vh; /* Make hero section full viewport height */
            color: white; /* Default text color for this section */
        }
        #hero video {
            position: absolute;
            top: 50%;
            left: 50%;
            min-width: 100%;
            min-height: 100%;
            width: auto;
            height: auto;
            z-index: -1; /* Place video behind content */
            transform: translate(-50%, -50%);
            object-fit: cover; /* Ensure video covers the entire container */
        }
        #hero .overlay {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.5); /* Semi-transparent black overlay */
            z-index: -1; /* Place overlay on top of video but behind content */
        }
        #hero .hero-content {
            position: relative;
            z-index: 10; /* Ensure content is on top */
            height: 100%;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.7); /* Text shadow for better readability */
        }
        
        /* New styles for the solution tabs based on brand colors */
        .solution-tab-button {
            transition: background-color 0.3s, color 0.3s, border-bottom-color 0.3s;
            border-bottom: 2px solid transparent;
        }

        .solution-tab-button:hover {
            color: #FFCE00;
        }

        [data-tab="individual"].solution-tab-button.active {
            background-color: #C8FF01; /* Light green */
            color: #1A2403; /* Dark green */
            border-bottom-color: #1A2403;
        }

        [data-tab="tecnologia"].solution-tab-button.active {
            background-color: #00A4B5; /* Cyan */
            color: white;
            border-bottom-color: #1A2403;
        }
        [data-tab="politica"].solution-tab-button.active {
            background-color: #FFCE00; /* Yellow */
            color: #1A2403; /* Dark green */
            border-bottom-color: #1A2403;
        }

    </style>
</head>
<body class="bg-stone-50 text-[#1A2403]">

    <header class="bg-white/80 backdrop-blur-md sticky top-0 z-50 shadow-sm">
        <nav class="container mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center flex-shrink-0 p-2">
                    <!-- Logo from the GitHub repository, now with adjusted size -->
                    <img src="https://raw.githubusercontent.com/Caroltg/imagenes/main/Logotipo.png" alt="Logo Universidad de América" class="h-14 w-auto">
                </div>
                <div class="hidden md:block">
                    <div class="ml-10 flex items-baseline space-x-4">
                        <a href="#problema" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-stone-600">El Problema</a>
                        <a href="#consecuencias" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-stone-600">Las Consecuencias</a>
                        <a href="#soluciones" class="nav-link px-3 py-2 rounded-md text-sm font-medium text-stone-600">La Solución</a>
                    </div>
                </div>
            </div>
        </nav>
    </header>

    <main>
        <section id="hero">
            <!-- Video background for the hero section -->
            <video autoplay loop muted playsinline>
                <source src="https://raw.githubusercontent.com/Caroltg/imagenes/main/AnimacionTierra.mp4" type="video/mp4">
                Your browser does not support the video tag.
            </video>
            <div class="overlay"></div>
            <div class="hero-content text-center container mx-auto px-4 sm:px-6 lg:px-8">
                <p class="text-lg md:text-xl text-[#FFCE00] font-semibold">Día del Sobregiro de la Tierra 2025</p>
                <h2 id="overshoot-date" class="text-5xl md:text-7xl lg:text-8xl font-bold my-4">24 de Julio</h2>
                <p class="mt-4 text-lg md:text-2xl max-w-3xl mx-auto">
                    A partir de esta fecha, la humanidad ha consumido todos los recursos que el planeta puede regenerar en un año.
                    Vivimos a crédito ecológico, utilizando los recursos de <span class="font-bold text-2xl md:text-3xl">1.8 Tierras</span>.
                </p>
            </div>
        </section>

        <section id="problema" class="py-16 md:py-24 relative">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                <!-- Mascot image from the GitHub repository -->
                <img src="https://raw.githubusercontent.com/Caroltg/imagenes/main/image.png" alt="Mascota de la Universidad de América" class="mascot-image hidden md:block">
                
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#1A2403]">El Problema: Nuestra Deuda Ecológica</h2>
                    <p class="mt-4 max-w-3xl mx-auto text-lg text-stone-600">
                        El sobregiro ocurre cuando nuestra demanda de recursos (la Huella Ecológica) supera la capacidad de la naturaleza para reponerlos (la Biocapacidad). Esta sección desglosa los principales motores de este desequilibrio.
                    </p>
                </div>

                <div class="grid md:grid-cols-2 gap-12 items-center">
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-bold text-center mb-4 text-[#1A2403]">Demanda vs. Biocapacidad</h3>
                        <div class="chart-container">
                            <canvas id="biocapacityChart"></canvas>
                        </div>
                        <p class="text-center mt-4 text-stone-600">Nuestra demanda excede la capacidad de regeneración de la Tierra en un 80%.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-md">
                        <h3 class="text-xl font-bold text-center mb-4 text-[#1A2403]">¿Qué compone nuestra Huella?</h3>
                        <div class="chart-container">
                            <canvas id="footprintChart"></canvas>
                        </div>
                        <p class="text-center mt-4 text-stone-600">La huella de carbono es el componente más grande, representando el 60% de nuestra demanda total.</p>
                    </div>
                </div>

                <div class="mt-16">
                    <h3 class="text-2xl font-bold text-center mb-8 text-[#1A2403]">Factores Clave del Sobregiro</h3>
                    <div id="drivers-tabs" class="max-w-4xl mx-auto">
                        <div class="flex justify-center border-b border-stone-200 mb-6">
                            <button data-tab="consumo" class="tab-button px-6 py-3 text-lg font-medium text-stone-600 -mb-px">Consumo</button>
                            <button data-tab="poblacion" class="tab-button px-6 py-3 text-lg font-medium text-stone-600 -mb-px">Población</button>
                            <button data-tab="ineficiencia" class="tab-button px-6 py-3 text-lg font-medium text-stone-600 -mb-px">Ineficiencia</button>
                        </div>
                        <div id="drivers-content-container" class="bg-white p-8 rounded-lg shadow-inner">
                            <!-- Dynamic content for each tab goes here -->
                            <div id="consumo-content" class="drivers-tab-content active">
                                <h4 class="text-2xl font-bold text-[#1A2403] mb-4">Consumo y Afluencia</h4>
                                <div class="prose max-w-none text-stone-700 text-center">
                                    <p>El consumo excesivo, especialmente en naciones desarrolladas, es el principal motor. El 10% más rico de la población mundial consume el 40% de la productividad biológica de la Tierra. El problema no es el consumo en sí, sino el sobreconsumo impulsado por un paradigma de crecimiento infinito en un planeta finito.</p>
                                </div>
                                <div class="drivers-chart-container">
                                    <canvas id="consumoChart"></canvas>
                                </div>
                            </div>
                            <div id="poblacion-content" class="drivers-tab-content">
                                <h4 class="text-2xl font-bold text-[#1A2403] mb-4">Crecimiento Poblacional</h4>
                                <div class="prose max-w-none text-stone-700 text-center">
                                    <p>La población mundial ha crecido de 2.6 mil millones a más de 8 mil millones desde mediados del siglo XX. Aunque el consumo por persona es clave, el número total de personas multiplica el impacto agregado. Abordar el crecimiento poblacional es un componente necesario, pero no suficiente, de la solución.</p>
                                </div>
                                <div class="drivers-chart-container">
                                    <canvas id="poblacionChart"></canvas>
                                </div>
                            </div>
                            <div id="ineficiencia-content" class="drivers-tab-content">
                                <h4 class="text-2xl font-bold text-[#1A2403] mb-4">Ineficiencia en la Producción</h4>
                                <div class="prose max-w-none text-stone-700 text-center">
                                    <p>Los procesos de producción ineficientes demandan más recursos y generan más residuos. A pesar de los avances tecnológicos, la expansión de la productividad no ha podido seguir el ritmo del crecimiento de la demanda. Los modelos económicos lineales son rentables porque no internalizan los costos ambientales y sociales de sus actividades.</p>
                                </div>
                                <div class="drivers-chart-container">
                                    <canvas id="ineficienciaChart"></canvas>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <section id="consecuencias" class="py-16 md:py-24 bg-white">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#1A2403]">Las Consecuencias: Un Planeta en Crisis</h2>
                    <p class="mt-4 max-w-3xl mx-auto text-lg text-stone-600">
                        El sobregiro ecológico no es un concepto abstracto; sus efectos son reales y se manifiestan en múltiples crisis interconectadas. Explore a continuación los impactos más críticos en nuestro planeta y sociedad.
                    </p>
                </div>
                <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8 mb-8">
                    <div class="consequence-card bg-stone-50 p-6 rounded-lg border border-stone-200" data-consequence="clima">
                        <p class="text-4xl mb-3 text-[#FFCE00]">🌡️</p>
                        <h3 class="font-bold text-lg">Cambio Climático</h3>
                        <p class="text-sm text-stone-600">Eventos extremos, derretimiento de glaciares y acidificación oceánica.</p>
                    </div>
                    <div class="consequence-card bg-stone-50 p-6 rounded-lg border border-stone-200" data-consequence="biodiversidad">
                        <p class="text-4xl mb-3 text-[#FFCE00]">🦋</p>
                        <h3 class="font-bold text-lg">Pérdida de Biodiversidad</h3>
                        <p class="text-sm text-stone-600">69% de disminución en poblaciones de vertebrados desde 1970.</p>
                    </div>
                    <div class="consequence-card bg-stone-50 p-6 rounded-lg border border-stone-200" data-consequence="agua">
                        <p class="text-4xl mb-3 text-[#FFCE00]">💧</p>
                        <h3 class="font-bold text-lg">Escasez de Agua</h3>
                        <p class="text-sm text-stone-600">Solo 0.5% del agua es dulce y disponible, y está en riesgo.</p>
                    </div>
                    <div class="consequence-card bg-stone-50 p-6 rounded-lg border border-stone-200" data-consequence="social">
                        <p class="text-4xl mb-3 text-[#FFCE00]">🌍</p>
                        <h3 class="font-bold text-lg">Conflictos y Desigualdad</h3>
                        <p class="text-sm text-stone-600">Inseguridad alimentaria, migraciones forzadas y tensiones geopolíticas.</p>
                    </div>
                </div>
                <div id="consequence-detail-panel" class="bg-stone-100 p-8 rounded-lg min-h-[150px] transition-all duration-500">
                    <h4 id="consequence-title" class="text-xl font-bold text-[#1A2403] mb-2">Seleccione una consecuencia</h4>
                    <p id="consequence-text" class="text-stone-700">Haga clic en una de las tarjetas de arriba para ver más detalles sobre su impacto y cómo se relaciona con el sobregiro ecológico.</p>
                </div>
            </div>
        </section>

        <section id="soluciones" class="py-16 md:py-24 bg-gray-100">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-[#1A2403]">La Solución: #MoveTheDate</h2>
                    <p class="mt-4 max-w-3xl mx-auto text-lg text-stone-600">
                        La buena noticia es que podemos cambiar esta trayectoria. El objetivo es mover el Día del Sobregiro hacia el final del año. Si retrasamos la fecha 6 días cada año, viviremos dentro de los límites de un planeta antes de 2050.
                    </p>
                </div>

                <div class="max-w-4xl mx-auto">
                    <div class="flex justify-center border-b border-stone-200 mb-6">
                        <button data-tab="individual" class="solution-tab-button px-6 py-3 text-lg font-medium text-stone-600 -mb-px">Acción Individual</button>
                        <button data-tab="tecnologia" class="solution-tab-button px-6 py-3 text-lg font-medium text-stone-600 -mb-px">Tecnología</button>
                        <button data-tab="politica" class="solution-tab-button px-6 py-3 text-lg font-medium text-stone-600 -mb-px">Políticas Globales</button>
                    </div>
                    <div id="solutions-content" class="bg-white p-8 rounded-lg shadow-inner min-h-[300px]">
                    </div>
                </div>
            </div>
        </section>
        
        <!-- New section for the interactive buttons -->
        <section class="py-16 bg-white">
            <div class="container mx-auto px-4 sm:px-6 lg:px-8 text-center">
                <h3 class="text-2xl md:text-3xl font-bold mb-8">¡Inspírate!</h3>
                <div class="flex justify-center items-center gap-8">
                    <a href="#" class="block transition-transform duration-300 hover:scale-110" aria-label="Botón Chévere">
                        <img src="https://raw.githubusercontent.com/Caroltg/imagenes/main/Chevere.png" alt="Botón con la imagen Chévere" class="h-16 w-auto">
                    </a>
                    <a href="#" class="block transition-transform duration-300 hover:scale-110" aria-label="Botón Hugui">
                        <img src="https://raw.githubusercontent.com/Caroltg/imagenes/main/Hugui.png" alt="Botón con la imagen Hugui" class="h-16 w-auto">
                    </a>
                </div>
            </div>
        </section>
    </main>

    <footer class="bg-[#1A2403] text-white">
        <div class="container mx-auto py-8 px-4 sm:px-6 lg:px-8 text-center">
            <p>Aplicación interactiva creada para visualizar el informe sobre el Día del Sobregiro de la Tierra.</p>
            <p class="text-sm text-stone-400 mt-2">Datos y conceptos basados en el análisis de la Global Footprint Network y fuentes asociadas.</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const data = {
                drivers: {
                    consumo: {
                        title: "Consumo y Afluencia",
                        content: `El consumo excesivo, especialmente en naciones desarrolladas, es el principal motor. El 10% más rico de la población mundial consume el 40% de la productividad biológica de la Tierra. El problema no es el consumo en sí, sino el sobreconsumo impulsado por un paradigma de crecimiento infinito en un planeta finito.`
                    },
                    poblacion: {
                        title: "Crecimiento Poblacional",
                        content: `La población mundial ha crecido de 2.6 mil millones a más de 8 mil millones desde mediados del siglo XX. Aunque el consumo por persona es clave, el número total de personas multiplica el impacto agregado. Abordar el crecimiento poblacional es un componente necesario, pero no suficiente, de la solución.`
                    },
                    ineficiencia: {
                        title: "Ineficiencia en la Producción",
                        content: `Los procesos de producción ineficientes demandan más recursos y generan más residuos. A pesar de los avances tecnológicos, la expansión de la productividad no ha podido seguir el ritmo del crecimiento de la demanda. Los modelos económicos lineales son rentables porque no internalizan los costos ambientales y sociales de sus actividades.`
                    }
                },
                consequences: {
                    clima: {
                        title: 'Impacto: Cambio Climático',
                        text: 'El sobregiro, impulsado por nuestra huella de carbono, es la causa principal del cambio climático. La acumulación de CO2 en la atmósfera altera los patrones climáticos, intensifica los desastres naturales y amenaza los ecosistemas. Esto crea un círculo vicioso: el cambio climático degrada la biocapacidad de la Tierra, acelerando aún más el sobregiro.'
                    },
                    biodiversidad: {
                        title: 'Impacto: Pérdida de Biodiversidad',
                        text: 'La expansión agrícola, la deforestación y la urbanización destruyen hábitats naturales a un ritmo alarmante. La civilización humana ha causado la pérdida del 83% de los mamíferos salvajes. Esta pérdida no solo es trágica, sino que debilita los servicios ecosistémicos esenciales para nuestra propia supervivencia, como la polinización y la purificación del agua.'
                    },
                    agua: {
                        title: 'Impacto: Escasez y Contaminación del Agua',
                        text: 'El cambio climático altera el ciclo del agua, agravando la escasez. En los últimos 20 años, el almacenamiento de agua terrestre ha disminuido 1 cm por año. La creciente demanda para agricultura e industria, junto con la contaminación, pone en jaque la disponibilidad de este recurso vital, siendo un motor de inestabilidad y conflicto.'
                    },
                    social: {
                        title: 'Impacto: Conflictos y Desigualdad',
                        text: 'La competencia por recursos cada vez más escasos (agua, tierra, alimentos) es una fuente creciente de tensión geopolítica y conflictos. Estos impactos afectan de manera desproporcionada a las poblaciones más vulnerables, que son las que menos han contribuido a la crisis, exacerbando la desigualdad y creando trampas de pobreza.'
                    }
                },
                solutions: {
                    individual: {
                        title: 'Acción Individual',
                        content: `
                            <p class="mb-4">Tus elecciones diarias tienen un poder acumulativo. Aquí hay algunas áreas clave:</p>
                            <ul class="list-disc list-inside space-y-3 text-[#1A2403]">
                                <li><strong>Alimentación:</strong> Reducir el consumo de carne y lácteos, y minimizar el desperdicio de alimentos. La producción de alimentos representa una parte significativa de nuestra huella.</li>
                                <li><strong>Energía en el Hogar:</strong> Mejorar el aislamiento, usar electrodomésticos eficientes y optar por energías renovables cuando sea posible.</li>
                                <li><strong>Transporte:</strong> Priorizar caminar, la bicicleta o el transporte público. Reducir los viajes en avión y considerar vehículos más eficientes.</li>
                                <li><strong>Consumo Consciente:</strong> Comprar menos y mejor. Optar por productos duraderos, de segunda mano y reparar en lugar de reemplazar.</li>
                            </ul>`
                    },
                    tecnologia: {
                        title: 'Innovación Tecnológica',
                        content: `
                            <p class="mb-4">La tecnología es una herramienta crucial para mejorar la eficiencia y crear nuevas soluciones.</p>
                            <ul class="list-disc list-inside space-y-3 text-[#1A2403]">
                                <li><strong>Energías Renovables:</strong> Acelerar la transición hacia la energía solar, eólica y otras fuentes limpias para descarbonizar nuestra economía.</li>
                                <li><strong>Eficiencia de Recursos:</strong> Implementar ecodiseño en productos para que duren más, sean más fáciles de reparar y reciclar. Optimizar procesos industriales para reducir el consumo de materiales y energía.</li>
                                <li><strong>Agricultura Sostenible:</strong> Desarrollar técnicas como la agricultura de precisión y la aeroponía para producir más alimentos con menos tierra y agua.</li>
                            </ul>`
                    },
                    politica: {
                        title: 'Políticas Globales y Gobernanza',
                        content: `
                            <p class="mb-4">Se necesita un cambio sistémico impulsado por políticas valientes y cooperación internacional.</p>
                            <ul class="list-disc list-inside space-y-3 text-[#1A2403]">
                                <li><strong>Acuerdos Internacionales:</strong> Cumplir y fortalecer los compromisos del Acuerdo de París y los Objetivos de Desarrollo Sostenible (ODS).</li>
                                <li><strong>Economía Circular:</strong> Crear políticas que incentiven modelos de negocio circulares (reducir, reutilizar, reciclar) y penalicen los modelos lineales de "usar y tirar". Esto incluye internalizar los costos ambientales.</li>
                                <li><strong>Soluciones Basadas en la Naturaleza:</strong> Invertir en la restauración de ecosistemas como bosques y humedales, que actúan como sumideros de carbono y protegen la biodiversidad.</li>
                            </ul>`
                    }
                }
            };
            
            // Charts for the main problem section
            const biocapacityCtx = document.getElementById('biocapacityChart').getContext('2d');
            new Chart(biocapacityCtx, {
                type: 'bar',
                data: {
                    labels: ['Capacidad de la Tierra', 'Nuestra Demanda'],
                    datasets: [{
                        label: 'Unidades de Biocapacidad Global',
                        data: [1, 1.8],
                        backgroundColor: [
                            'rgba(255, 206, 0, 0.7)',
                            'rgba(26, 36, 3, 0.7)'
                        ],
                        borderColor: [
                            'rgb(255, 206, 0)',
                            'rgb(26, 36, 3)'
                        ],
                        borderWidth: 1
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    indexAxis: 'y',
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    let label = context.dataset.label || '';
                                    if (label) {
                                        label += ': ';
                                    }
                                    if (context.parsed.x !== null) {
                                        label += context.parsed.x + ' Planetas';
                                    }
                                    return label;
                                }
                            }
                        },
                    },
                    scales: {
                        x: {
                            beginAtZero: true,
                            title: { display: true, text: 'Equivalente en Planetas Tierra' }
                        }
                    }
                }
            });

            const footprintCtx = document.getElementById('footprintChart').getContext('2d');
            new Chart(footprintCtx, {
                type: 'doughnut',
                data: {
                    labels: ['Huella de Carbono', 'Tierras de Cultivo', 'Pastizales', 'Bosques', 'Áreas de Pesca', 'Área Construida'],
                    datasets: [{
                        label: 'Composición de la Huella Ecológica',
                        data: [60, 18, 8, 8, 4, 2],
                        backgroundColor: [
                            '#C8FF01', /* Light green */
                            '#00A4B5', /* Cyan */
                            '#FF7900', /* Orange */
                            '#7223B7', /* Purple */
                            '#63783A', /* Olive green */
                            '#A7A9AA'  /* Gray */
                        ],
                        hoverOffset: 4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { position: 'bottom', labels: { boxWidth: 15 } },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return `${context.label}: ${context.parsed}%`;
                                }
                            }
                        }
                    }
                }
            });

            // Initialize charts for the "Factores Clave del Sobregiro" section
            const driversCharts = {};
            function initDriversCharts() {
                // Chart for "Consumo" tab
                driversCharts['consumo'] = new Chart(document.getElementById('consumoChart').getContext('2d'), {
                    type: 'bar',
                    data: {
                        labels: ['Países de Ingreso Alto', 'Países de Ingreso Bajo'],
                        datasets: [{
                            label: 'Huella Ecológica per cápita (gha)',
                            data: [6.1, 1.3], // Fictitious data for demonstration
                            backgroundColor: [
                                '#1A2403',
                                '#C8FF01'
                            ],
                            borderColor: [
                                '#1A2403',
                                '#C8FF01'
                            ],
                            borderWidth: 1
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: { display: false },
                            title: {
                                display: true,
                                text: 'Huella Ecológica per cápita por nivel de ingresos',
                                font: { size: 14 }
                            },
                            tooltip: {
                                callbacks: {
                                    label: function(context) {
                                        let label = context.dataset.label || '';
                                        if (label) {
                                            label += ': ';
                                        }
                                        if (context.parsed.y !== null) {
                                            label += context.parsed.y + ' gha';
                                        }
                                        return label;
                                    }
                                }
                            }
                        },
                        scales: {
                            y: {
                                beginAtZero: true,
                                title: { display: true, text: 'Gectáreas globales (gha)' }
                            }
                        }
                    }
                });

                // Chart for "Población" tab
                driversCharts['poblacion'] = new Chart(document.getElementById('poblacionChart').getContext('2d'), {
                    type: 'line',
                    data: {
                        labels: ['1950', '1970', '1990', '2010', '2025'], // Fictitious timeline
                        datasets: [{
                            label: 'Población Mundial (miles de millones)',
                            data: [2.5, 3.7, 5.3, 6.9, 8.2], // Fictitious data for demonstration
                            borderColor: '#00A4B5',
                            backgroundColor: 'rgba(0, 164, 181, 0.2)',
                            tension: 0.4,
                            fill: true
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: { display: false },
                            title: {
                                display: true,
                                text: 'Crecimiento de la Población Mundial',
                                font: { size: 14 }
                            }
                        },
                        scales: {
                            y: {
                                beginAtZero: false,
                                title: { display: true, text: 'Población (mil millones)' }
                            },
                            x: {
                                title: { display: true, text: 'Año' }
                            }
                        }
                    }
                });

                // Chart for "Ineficiencia" tab
                driversCharts['ineficiencia'] = new Chart(document.getElementById('ineficienciaChart').getContext('2d'), {
                    type: 'bar',
                    data: {
                        labels: ['Alimentos Producidos', 'Alimentos Desperdiciados'],
                        datasets: [{
                            label: 'Tasa de Desperdicio',
                            data: [67, 33], // Fictitious data: 33% of food is wasted
                            backgroundColor: [
                                '#C8FF01',
                                '#FF7900'
                            ],
                            borderColor: [
                                '#C8FF01',
                                '#FF7900'
                            ],
                            borderWidth: 1
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: { display: false },
                            title: {
                                display: true,
                                text: 'Porcentaje de Desperdicio de Alimentos',
                                font: { size: 14 }
                            },
                            tooltip: {
                                callbacks: {
                                    label: function(context) {
                                        let label = context.dataset.label || '';
                                        if (label) {
                                            label += ': ';
                                        }
                                        if (context.parsed.y !== null) {
                                            label += context.parsed.y + '%';
                                        }
                                        return label;
                                    }
                                }
                            }
                        },
                        scales: {
                            y: {
                                beginAtZero: true,
                                max: 100,
                                title: { display: true, text: 'Porcentaje' }
                            }
                        }
                    }
                });
            }

            // Function to manage the tabs in the drivers section
            function setupDriversTabs() {
                const tabButtons = document.querySelectorAll('#drivers-tabs .tab-button');
                const tabContents = document.querySelectorAll('#drivers-content-container .drivers-tab-content');

                function showTab(tabId) {
                    tabContents.forEach(content => {
                        content.classList.remove('active');
                        if (content.id === `${tabId}-content`) {
                            content.classList.add('active');
                            // Ensure the chart is rendered or updated for this tab
                            if (driversCharts[tabId]) {
                                driversCharts[tabId].update();
                            }
                        }
                    });

                    tabButtons.forEach(btn => {
                        btn.classList.toggle('active', btn.dataset.tab === tabId);
                    });
                }
                
                // Add event listeners to buttons
                tabButtons.forEach(button => {
                    button.addEventListener('click', (e) => {
                        const tabId = e.target.dataset.tab;
                        showTab(tabId);
                    });
                });

                // Show the default tab on load
                showTab('consumo');
            }

            // Function to manage the tabs in the solutions section (unchanged)
            function setupSolutionsTabs() {
                const tabContainer = document.querySelector('#soluciones > div > div > div');
                const contentContainer = document.getElementById('solutions-content');
                const solutionsData = data.solutions;

                function updateContent(tabKey) {
                    const tabData = solutionsData[tabKey];
                    if (tabData) {
                        contentContainer.innerHTML = `
                            <h4 class="text-2xl font-bold text-[#1A2403] mb-4">${tabData.title}</h4>
                            <div class="prose max-w-none text-stone-700">${tabData.content}</div>
                        `;
                    }
                    tabContainer.querySelectorAll('button').forEach(btn => {
                        btn.classList.toggle('active', btn.dataset.tab === tabKey);
                    });
                }

                tabContainer.addEventListener('click', (e) => {
                    if (e.target.matches('button')) {
                        const tabKey = e.target.dataset.tab;
                        updateContent(tabKey);
                    }
                });

                // Initial load
                updateContent('individual');
            }


            const consequenceCards = document.querySelectorAll('.consequence-card');
            const consequenceDetailPanel = document.getElementById('consequence-detail-panel');
            const consequenceTitle = document.getElementById('consequence-title');
            const consequenceText = document.getElementById('consequence-text');

            consequenceCards.forEach(card => {
                card.addEventListener('click', () => {
                    const key = card.dataset.consequence;
                    const detail = data.consequences[key];
                    consequenceTitle.textContent = detail.title;
                    consequenceText.textContent = detail.text;
                });
            });

            const navLinks = document.querySelectorAll('.nav-link');
            const sections = document.querySelectorAll('main section');

            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        navLinks.forEach(link => {
                            link.classList.remove('active');
                            if (link.getAttribute('href').substring(1) === entry.target.id) {
                                link.classList.add('active');
                            }
                        });
                    }
                });
            }, { rootMargin: "-50% 0px -50% 0px" });

            sections.forEach(section => {
                observer.observe(section);
            });

            // Call the new functions to initialize the interactive elements
            initDriversCharts();
            setupDriversTabs();
            setupSolutionsTabs();
        });
    </script>
</body>
</html>