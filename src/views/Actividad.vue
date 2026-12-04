<template lang="pug">
  .curso-main-container.pb-3
    BannerInterno(icono="far fa-question-circle" titulo="Actividad didáctica")
    .container.tarjeta.tarjeta--blanca.p-4.p-md-5
      // Para cuestionario usar: ActividadController(:cuestionario="cuestionario") 
      // Para parrafo usar: ActividadController(:parrafo="parrafo")
      ActividadController(:cuestionario="cuestionario")
  </template>

<script>
import ActividadController from '@ecored-sena/base-kit/plugin/components/actividad/ActividadController.vue'

export default {
  name: 'ActividadDidactica',
  components: {
    ActividadController,
  },
  data: () => ({
    parrafo: {
      tema: 'Comprendiendo el diseño de presupuestos y estrategias de ahorro',
      titulo: 'Completar frases',
      introduccion:
        '<b> Objetivo:</b> identificar conceptos clave relacionados con el presupuesto personal, la cultura del ahorro y la planificación financiera.',
      instruccion:
        'Complete correctamente los enunciados con la palabra que falta según los contenidos estudiados en el componente formativo.',
      imagen: require('@/assets/actividad/imagen5.png'),
      barajarPreguntas: true,
      textos: [
        {
          id: 1,
          texto:
            'El [respuesta] personal es una herramienta que permite proyectar ingresos y egresos para mantener la estabilidad económica.',
          respuesta: 'presupuesto',
        },
        {
          id: 2,
          texto:
            'La constancia en el cumplimiento del presupuesto refleja un alto nivel de [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 3,
          texto:
            'Ahorrar no es lo que sobra, sino lo que se [respuesta] guardar antes de gastar.',
          respuesta: 'planifica',
        },
        {
          id: 4,
          texto:
            'Un gasto innecesario que puede eliminarse sin afectar la calidad de vida básica se denomina gasto [respuesta].',
          respuesta: 'discrecional',
        },
        {
          id: 5,
          texto:
            'La cultura del ahorro promueve el uso responsable de los [respuesta] disponibles.',
          respuesta: 'recursos',
        },
        {
          id: 6,
          texto:
            'El estado de [respuesta] personales permite analizar la relación entre ingresos y egresos en un periodo determinado.',
          respuesta: 'resultados',
        },
        {
          id: 7,
          texto:
            'Cuando los ingresos son mayores que los egresos se generan una [respuesta] que puede destinarse al ahorro.',
          respuesta: 'utilidad',
        },
        {
          id: 8,
          texto:
            'Uno de los beneficios de ejecutar un presupuesto es la reducción del [respuesta] financiero.',
          respuesta: 'estrés',
        },
        {
          id: 9,
          texto:
            'Evitar gastos impulsivos y mantener límites presupuestales refleja [respuesta] financiera.',
          respuesta: 'disciplina',
        },
        {
          id: 10,
          texto:
            'Contar con un fondo de [respuesta] permite enfrentar gastos inesperados sin afectar el presupuesto.',
          respuesta: 'emergencia',
        },
      ],
    },
    cuestionario: {
      tema: 'Analítica web',
      titulo: 'Cuestionario',
      introduccion:
        '<b> Objetivo:</b> verificar la comprensión de la analítica web y la interpretación de métricas de redes sociales y Google Analytics.',
      barajarPreguntas: true,
      titulo_aprobado: '¡BUEN TRABAJO!..',
      titulo_reprobado: 'VUELVA A INTENTARLO..',
      preguntas: [
        {
          id: 1,
          texto:
            'Una empresa detecta bajo rendimiento de su campaña digital mientras está activa. ¿Qué acción corresponde?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Esperar el cierre de la campaña.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Analizar los datos y ajustar la estrategia.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Eliminar los registros anteriores.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Aumentar la pauta sin evaluar resultados.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Reconoce el valor de ajustar estrategias con datos.',
          mensaje_incorrecto: 'Revise la finalidad de la analítica web.',
        },
        {
          id: 2,
          texto:
            'Una marca analiza información generada por sus redes sociales para orientar decisiones comerciales. ¿Qué tendencia aplica?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Mobile analytics.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Análisis de inventarios.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Medición de ventas físicas.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Social analytics.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Identifica el análisis de datos de redes sociales.',
          mensaje_incorrecto: 'Revise las tendencias de analítica web.',
        },
        {
          id: 3,
          texto:
            'Una empresa estudia los datos generados por su aplicación para teléfonos inteligentes. ¿Qué tendencia utiliza?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Mobile analytics.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Social analytics.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Publicidad exterior.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Investigación de precios.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Reconoce el análisis de datos de aplicaciones móviles.',
          mensaje_incorrecto: 'Revise el concepto de mobile analytics.',
        },
        {
          id: 4,
          texto:
            'Una organización integra grandes volúmenes de datos de sitios web y sistemas de información. ¿Qué tendencia aplica?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Medición de alcance.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Segmentación por dispositivo.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Big data.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Medición de clics.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Identifica el aprovechamiento de grandes volúmenes de datos.',
          mensaje_incorrecto: 'Revise el concepto de big data.',
        },
        {
          id: 5,
          texto:
            'Un anuncio de Facebook llega a 800 personas y registra 1200 impresiones. ¿Qué dato corresponde al alcance?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '1200 impresiones.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: '800 personas.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: '400 impresiones adicionales.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '2000 registros.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Distingue las personas alcanzadas de las impresiones.',
          mensaje_incorrecto:
            'Revise la diferencia entre alcance e impresiones.',
        },
        {
          id: 6,
          texto:
            'Una publicación recibe comentarios, reacciones y contenido compartido. ¿Qué métrica reúne estas acciones?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Visitas al perfil.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Alcance de historias.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Total de seguidores.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Interacción con la publicación.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Identifica las acciones que conforman la interacción.',
          mensaje_incorrecto: 'Revise las métricas de interacción en Facebook.',
        },
        {
          id: 7,
          texto:
            'Una página obtiene seguidores sin invertir en pauta. ¿Cómo se clasifican estos seguidores?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Orgánicos.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Pagados.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Anulados.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Promocionados.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto: 'Reconoce el crecimiento sin publicidad pagada.',
          mensaje_incorrecto: 'Revise la clasificación de seguidores.',
        },
        {
          id: 8,
          texto:
            'Una agencia quiere identificar cuántas personas pulsaron el enlace de un anuncio de Facebook. ¿Qué métrica debe consultar?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Recomendaciones.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Alcance.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Clics en el enlace.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Total de seguidores.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto: 'Identifica la métrica de acceso mediante enlaces.',
          mensaje_incorrecto: 'Revise las métricas del centro de anuncios.',
        },
        {
          id: 9,
          texto:
            'Una marca necesita elegir el horario de publicación en Facebook. ¿Qué información resulta pertinente?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Total histórico de recomendaciones.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Momentos de conexión de sus seguidores.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Presupuesto total de producción.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Cantidad de páginas administradas.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Relaciona los horarios de conexión con la programación.',
          mensaje_incorrecto: 'Revise las estadísticas de publicaciones.',
        },
        {
          id: 10,
          texto:
            'Una empresa desea conocer la edad y el sexo de las personas alcanzadas en Facebook. ¿Qué apartado debe consultar?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Centro de anuncios.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Historias.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Visitas por sección.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Personas.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Identifica los datos demográficos de la audiencia.',
          mensaje_incorrecto: 'Revise las estadísticas de personas.',
        },
        {
          id: 11,
          texto:
            'Una marca quiere saber cuántas veces los usuarios conservaron una publicación de Instagram para consultarla después. ¿Qué dato utiliza?',
          imagen: require('@/assets/actividad/imagen1.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Veces guardada.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Visitas al perfil.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Impresiones.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Seguimientos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto: 'Reconoce la métrica de publicaciones guardadas.',
          mensaje_incorrecto:
            'Revise las métricas de publicaciones de Instagram.',
        },
        {
          id: 12,
          texto:
            'Una historia de Instagram registra numerosos abandonos. ¿A qué grupo de métricas pertenece este dato?',
          imagen: require('@/assets/actividad/imagen2.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Crecimiento.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Descubrimiento.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Navegación.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Datos demográficos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Identifica los abandonos como datos de navegación.',
          mensaje_incorrecto: 'Revise las métricas de historias.',
        },
        {
          id: 13,
          texto:
            'Una empresa quiere identificar las ciudades donde se concentran sus seguidores de Instagram. ¿Qué dato debe analizar?',
          imagen: require('@/assets/actividad/imagen3.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Veces compartida.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Lugares principales.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: 'Impresiones del perfil.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Retrocesos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Reconoce la información geográfica de los seguidores.',
          mensaje_incorrecto: 'Revise las métricas del público de Instagram.',
        },
        {
          id: 14,
          texto:
            'Una cuenta de Instagram incorpora 90 seguidores y pierde 20 en una semana. ¿Qué métrica permite estudiar esta variación?',
          imagen: require('@/assets/actividad/imagen4.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Alcance.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Impresiones.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Visitas al perfil.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Crecimiento.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto: 'Relaciona las altas y bajas con el crecimiento.',
          mensaje_incorrecto: 'Revise la métrica de crecimiento de seguidores.',
        },
        {
          id: 15,
          texto:
            'Una tienda virtual necesita conocer cómo llegan los usuarios a su sitio y cómo interactúan con él. ¿Qué herramienta es pertinente?',
          imagen: require('@/assets/actividad/imagen5.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Google Analytics.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Editor de piezas gráficas.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Gestor de inventarios.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Procesador de textos.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto: 'Reconoce la utilidad de Google Analytics.',
          mensaje_incorrecto: 'Revise los propósitos de Google Analytics.',
        },
        {
          id: 16,
          texto:
            'Una empresa requiere distinguir las visitas desde computadores, móviles y tabletas. ¿Qué dimensión debe analizar?',
          imagen: require('@/assets/actividad/imagen6.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Idioma.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Ubicación geográfica.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Tipo de dispositivo.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Intereses.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Identifica la dimensión que clasifica los equipos de acceso.',
          mensaje_incorrecto: 'Revise las dimensiones de audiencia.',
        },
        {
          id: 17,
          texto:
            'Una campaña registra 1000 impresiones y 50 clics. ¿Cuál es su porcentaje de clics (CTR)?',
          imagen: require('@/assets/actividad/imagen7.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '2 %.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: '5 %.',
              esCorrecta: true,
            },
            {
              id: 'c',
              texto: '20 %.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '50 %.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Calcula el CTR dividiendo los clics entre las impresiones.',
          mensaje_incorrecto: 'Revise el cálculo del CTR.',
        },
        {
          id: 18,
          texto:
            'Una campaña invierte $60.000 y obtiene 300 clics. ¿Cuál es el costo promedio por clic (CPC)?',
          imagen: require('@/assets/actividad/imagen8.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: '$20.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: '$50.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: '$300.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: '$200.',
              esCorrecta: true,
            },
          ],
          mensaje_correcto:
            'Calcula el CPC dividiendo el costo entre los clics.',
          mensaje_incorrecto: 'Revise el concepto de costo por clic.',
        },
        {
          id: 19,
          texto:
            'Una empresa quiere distinguir las visitas provenientes de búsqueda orgánica, correo y redes sociales. ¿Qué dato debe consultar?',
          imagen: require('@/assets/actividad/imagen9.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Agrupación de canales.',
              esCorrecta: true,
            },
            {
              id: 'b',
              texto: 'Rangos de edad.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Tipo de dispositivo.',
              esCorrecta: false,
            },
            {
              id: 'd',
              texto: 'Valor del ciclo de vida.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Identifica la procedencia del tráfico mediante los canales.',
          mensaje_incorrecto: 'Revise las métricas de adquisición.',
        },
        {
          id: 20,
          texto:
            'Una marca desea evaluar sus estrategias en LinkedIn y TikTok. ¿Qué acción es pertinente?',
          imagen: require('@/assets/actividad/imagen10.png'),
          barajarRespuestas: true,
          opciones: [
            {
              id: 'a',
              texto: 'Utilizar solo las cifras de Facebook.',
              esCorrecta: false,
            },
            {
              id: 'b',
              texto: 'Medir únicamente el presupuesto.',
              esCorrecta: false,
            },
            {
              id: 'c',
              texto: 'Analizar las estadísticas de cada red social.',
              esCorrecta: true,
            },
            {
              id: 'd',
              texto: 'Aplicar los resultados de Instagram sin cambios.',
              esCorrecta: false,
            },
          ],
          mensaje_correcto:
            'Reconoce la utilidad de las estadísticas de cada plataforma.',
          mensaje_incorrecto: 'Revise las métricas de otras redes sociales.',
        },
      ],
      mensaje_final_aprobado:
        'Ha alcanzado al menos el 70 % de respuestas correctas. Demuestra comprensión del componente formativo.',
      mensaje_final_reprobado:
        'Aún no ha alcanzado el 70 % de respuestas correctas. Revise los contenidos del componente y realice nuevamente el cuestionario.',
    },
  }),
}
</script>
