# Gestor de Ligas Infantiles (Fútbol Sala)

Esta es una aplicación de escritorio moderna, rápida y completamente responsiva, diseñada para digitalizar la administración de equipos, jugadores, fixtures y estadísticas en tiempo real.

## Guía Rápida para Probar la Demo

Si ya instalaste la aplicación, te recomiendo seguir esta guía para probar todas las funcionalidades con los datos de prueba pre-cargados:

1. **Selecciona una Categoría:** En el menú lateral izquierdo, cambia el filtro global a la categoría **"Sub 8"** o **"Sub 10"**. Son las ligas que tienen equipos y jugadores pre-cargados para pruebas.
2. **Prueba el Modal de Resultados (El Acta de Encuentro):** Para ver las posibilidades del registro de eventos en vivo (goles, tarjetas, suspensiones automáticas), ve a la pestaña **Partidos / Fixture**. 
   Te recomiendo simular un partido entre **Sportivo Patria (S8)** y **San Martín Jrs** (son de la categoria sub 8), ya que ambos equipos cuentan con el plantel mínimo necesario (15 jugadores) para poder iniciar un encuentro sin alertas del sistema.

---

## Módulos del Sistema

La interfaz está dividida en 5 paneles principales diseñados para ser rápidos de usar:

### 1. Inicio
El panel de control principal, ofrece un vistazo rápido y global del estado de la categoría seleccionada: cantidad de equipos inscritos, jugadores totales, partidos próximos y un resumen del movimiento reciente.

### 2. Equipos
Aca se gestionan los clubes y sus planteles, podes ver las listas de buena fe de cada equipo, revisar la edad de los jugadores, subir fotos y escudos, y ver quiénes están habilitados para jugar.

### 3. Fichajes
El mercado de pases del torneo. Podes transferir jugadores de un club a otro de forma oficial, manteniendo un historial claro de en qué fecha se realizó el movimiento y entre qué instituciones.

### 4. Partidos / Fixture
El motor del torneo. Desde aca podes:
* **Armar Fixture Automático:** Genera un torneo "Todos contra Todos" en un clic calculando las fechas por ti.
* **Fecha Manual:** Programa partidos específicos con días y horarios.
* **Acta de Encuentro (Cargar Resultado):** Un sistema premium paso a paso. Primero haces la "Convocatoria" verificando que los jugadores no estén suspendidos, y luego pasas a la carga de eventos en tiempo real donde puedes registrar **Goles, Amarillas, Azules y Rojas** (con sus respectivos días de suspensión automática).

### 5. Estadísticas (Inteligencia de Liga)
Un módulo analítico avanzado con terminología propia para hacer más atractiva la lectura de datos. Aquí encontrarás:

* **Bota de Oro:** El ranking tradicional de máximos goleadores de la categoría seleccionada (o globales).
* **Muro de Hierro:** Muestra las **vallas menos vencidas**. Es decir, los equipos que mejor promedio tienen recibiendo la menor cantidad de "Goles en Contra" en relación a los partidos jugados.
* **Indisciplina (Radar de Sanciones):** Un ranking de juego sucio. Los equipos suman puntos por cada tarjeta (Amarilla=1, Azul=2, Roja=3). Puedes ver qué equipo pega más y desplegar un *Sheet* lateral para ver el detalle exacto de qué jugador es el "Mayor Infractor" del club.
* **Últimos Pases:** Un resumen de los movimientos recientes del mercado de fichajes filtrado por la categoría actual.

---

## Notas Técnicas Adicionales

* **Sistema de Sanciones Inteligente:** La base de datos gestiona automáticamente las suspensiones. Si un jugador recibe una roja directa, el sistema exige cargar los días de suspensión. Si un jugador acumula 4 tarjetas amarillas en distintos partidos, un *Trigger* en Supabase lo suspende automáticamente por 2 fechas.
* **Navegación Fluida:** El sistema cuenta con búsqueda en tiempo real y atajos de teclado (flechas y Enter) en módulos pesados como la convocatoria de jugadores, pensado para que el administrador trabaje rápido el fin de semana.

---
