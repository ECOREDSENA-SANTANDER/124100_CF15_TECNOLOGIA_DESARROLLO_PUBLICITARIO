<template lang="pug">
.curso-main-container.pb-3
  BannerInterno
  .container.tarjeta.tarjeta--blanca.p-4.p-md-5.mb-5
    .titulo-principal.color-acento-contenido
      .titulo-principal__numero
        span 4
      h1 Google #[em Analytics]

    .row.justify-content-center.mb-3(data-aos="zoom-in-left")
      .col-sm-12.col-md-12.col-lg-6
        .cajon.color-secundario.p-3.mb-5
          p.p-4.mb-0 Es una herramienta gratuita que permite la optimización de los sitios web para mejorar el ROI de los negocios #[em online]. Mediante esta herramienta es posible: 
        ul.lista-ul.fa-ul
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0  Mejorar la experiencia del usuario.
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0 Incrementar conversiones.
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0 Medir el rendimiento de palabras claves y de campañas.
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0  Acceder a métricas relacionadas con el negocio.
      .col-8.col-md-6.col-lg-4
       img(src='@/assets/curso/temas/tema4/imagen1.png')

    .row.justify-content-center.mb-5(data-aos="zoom-in-left")
      .col-8.col-md-6.col-lg-4.d-none.d-lg-block
        img(src='@/assets/curso/temas/tema4/imagen2.svg')
      .col-sm-12.col-md-12.col-lg-6
        p.mb-4.mt-4 Además, permite a un empresario saber:
        ul.lista-ul.fa-ul.mb-2
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0  La forma cómo los usuarios llegan a la web de la empresa.
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0  Dónde viven los visitantes.
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0  Cómo hacer campañas más efectivas.
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0  Cómo es la interacción de los usuarios con la web.
          li
            i.fas.fa-check-circle.color-chulo.mb-3
            span.mb-0  Si el contenido ofrecido es eficiente o deben hacerse mejoras en ese sentido.

    .row.justify-content-center.align-items-center.mb-5(data-aos="zoom-in-left")
      .col-sm-12.col-lg-12.bg1.p-4
       .row.justify-content-center.align-items-center
        .col-sm-12.col-lg-2.d-none.d-lg-block
          img(src='@/assets/curso/temas/tema1/imagen2.png', style="max-width: 60%; margin: auto;")
        .col-sm-12.col-lg-10
          h4.mb-0.text-white.fw-bold Para el funcionamiento de Google #[em Analytics] es necesario crear una cuenta que permite acceder al menú para realizar todos los análisis y métricas que permite la plataforma. En cada cuenta creada se enlaza, al menos, una web de la empresa que puede ser administrada por varios usuarios y para la que se pueden crear diversas visitas. Si una empresa tiene varios sitios web, se pueden hacer seguimientos a estos desde una misma cuenta.

    .row.justify-content-center.align-items-center.mb-5(data-aos="zoom-in-left")
      .col-sm-12.col-md-12.col-lg-9
        .row.justify-content-center.align-items-center
          .col-6.col-md-4.col-lg.tarj14.borde-redondo-f
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            p.mb-0.text-center #[b Informes de]
            p.mb-0.text-center #[b audiencia en]
            p.mb-0.text-center #[b Google #[em Analytics]]
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            .row.mb-5.mt-5
          .col-6.col-md-4.col-lg.tarj15.borde-redondo-f
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            p.mb-0.text-center #[b Dimensiones]
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            .row.mb-5.mt-5
          .col-6.col-md-4.col-lg.tarj16.borde-redondo-f
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            p.mb-0.text-center #[b Informes]
            p.mb-0.text-center #[b básicos de]
            p.mb-0.text-center #[b audiencia]            
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            .row.mb-5.mt-5
          .col-6.col-md-4.col-lg.tarj17.borde-redondo-f
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            p.mb-0.text-center #[b Métrica]
            p.mb-0.text-center #[b de]
            p.mb-0.text-center #[b adquisición]
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            .row.mb-5.mt-5
          .col-6.col-md-4.col-lg.tarj18.borde-redondo-f
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            p.mb-0.text-center #[b Informes]
            p.mb-0.text-center #[b básicos]
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            .row.mb-5.mt-5
            .row.mb-4.mt-4


    Separador  
    #t_4_1.titulo-segundo.color-secundario(data-aos="zoom-in-left")
      h2 4.1  Informes de audiencia en  Google #[em Analytics]

    .row.justify-content-center.align-items-center.bg3(data-aos="zoom-in-left")
      .col-6.col-md-4.col-lg-3
        img.mt-5.mb-5(src='@/assets/curso/temas/tema4/imagen4.svg')
      .col-sm-12.col-md-8.col-lg-7
        #t_1_1.titulo-segundo.color-secundario.ps-5.mt-5
          h2 Informes de audiencia en Google #[em Analytics]
        p.mb-5.ps-5 Las mediciones de audiencia son una información con mucho valor para la empresa. Estas permiten conocer el perfil en detalle de los visitantes de una página para la toma de decisiones. Se encuentra:
        .row.ps-5.mb-5
          .col-12
            a.boton.color-acento-botones(:href="obtenerLink('/downloads/Anexos/informes_audiencia_en_google_analytics.pdf')" target="_blank")
              span Descargar
              i.fas.fa-dile-download

    Separador  
    #t_4_2.titulo-segundo.color-secundario(data-aos="zoom-in-left")
      h2 4.2  Dimensiones

    .row.justify-content-center.mb-5(data-aos="zoom-in-left")
      .col-sm-12.col-md-12.col-lg-5.mb-cus
        img.w-cus.mb-4(src='@/assets/curso/temas/tema4/escala1/img1.svg')
        p.mb-0.br-cus #[b Tipo de usuario:] esta métrica discrimina entre usuarios nuevos y recurrentes y está ligada a las sesiones pero no a los usuarios. Por lo tanto, debe considerarse como una sesión en la que el usuario se comporta como nuevo o recurrente.
        p.mb-4
        img.w-cus.mb-4(src='@/assets/curso/temas/tema4/escala1/img2.svg')
        p.mb-0.br-cus #[b Idioma:]  determina el idioma que tiene configurado cada visitante de la página en su dispositivo o navegador.
        p.mb-4
        img.w-cus.mb-4(src='@/assets/curso/temas/tema4/escala1/img3.svg')
        p.mb-0.br-cus #[b Otras dimensiones:]  están ligadas a visitantes que se conectan desde un dispositivo móvil: navegador que utilizan, sistema operativo, resolución de la pantalla, colores de pantalla, versión de Flash, compatibilidad Java y proveedor de servicio.
        p.mb-4
        img.w-cus.mb-4(src='@/assets/curso/temas/tema4/escala1/img4.svg')
        p.mb-0 #[b Dispositivo:]  está ligado a las visitas desde móviles. Presenta una información variada en relación con los dispositivos desde los cuales se accede: marca, modelo y tipo de escritura (táctil, joystick o lápiz).
      .col-sm-12.col-md-12.col-lg-5.mb-cus
        img.w-cus.mb-4(src='@/assets/curso/temas/tema4/escala1/img5.svg')
        p.mb-0 #[b Edad y género:]  esta información requiere una codificación especial en  Google #[em Analytics] para que genere los datos a partir de páginas de terceros, así como otros datos demográficos. Una vez configurado, se muestran las cantidades de personas de cada género que han visitado el sitio web.
        p.mb-4
        img.w-cus.mb-4(src='@/assets/curso/temas/tema4/escala1/img6.svg')
        p.mb-0 #[b Ubicación geográfica:]  determina la ubicación de cada visitante a partir de la IP de conexión a internet.
        p.mb-4
        img.w-cus.mb-4(src='@/assets/curso/temas/tema4/escala1/img7.svg')
        p.mb-0 #[b Tipo de dispositivo:]  determina el tipo de dispositivo desde el cual el usuario visita el sitio web: computador, móvil o tablet.

    Separador  
    #t_4_3.titulo-segundo.color-secundario(data-aos="zoom-in-left")
      h2 4.3  Informes básicos de audiencia
    p Los datos de audiencia suelen ser los más relevantes para los usuarios, pues es allí donde se pondrán los contenidos y se generará el #[em feedback]; estos informes incluyen:
     
    .row.align-items-center.justify-content-center.mb-5
      .col-lg-11.col-md-12.col-12
        .row.align-items-center.justify-content-center.mb-0
          .col-lg-4.col-md-6.col-9
            img.img-a.img-t.mb-4(src='@/assets/curso/temas/tema4/imagen5.svg', alt='Texto que describa la imagen')
          .col-lg-7.col-md-12.col-12
            .tarjeta.tarjeta--verde.p-5
              SlyderA(tipo="b")
                .row
                  .col-lg-12.col-lg-6
                    p #[b Usuarios activos] 
                    p.mb-0 Indica los usuarios que han iniciado una sesión en los últimos 1, 7, 14 o 30 días.
                .row
                  .col-lg-12.col-lg-6
                    p #[b Análisis del grupo] 
                    p.mb-0 Un grupo está conformado por varios usuarios que tienen características comunes. Este informe permite analizar el comportamiento de estos grupos.
                .row
                  .col-lg-12.col-lg-6
                    p #[b Valor del ciclo de vida del cliente] 
                    p.mb-0 Se puede determinar la rentabilidad de cada usuario en función del rendimiento de su ciclo de vida como usuario.
                .row
                  .col-lg-12.col-lg-6
                    p #[b Versión de las aplicaciones ] 
                    p.mb-0 Esta métrica determina la versión de la app del usuario para determinar el nivel de actualización que realizan de la misma.
                .row
                  .col-lg-12.col-lg-6
                    p #[b Datos demográficos ] 
                    p.mb-0 Permite conocer la edad y sexo de los visitantes. Sin embargo, no se puede obtener el 100% de la información, puesto que no todos los usuarios suministran esta información.
                    .row.mb-5.mt-5
                .row
                  .col-lg-12.col-lg-6
                    p #[b Intereses ] 
                    p.mb-0 Esta información se obtiene de la misma forma que la edad y el sexo. Esta métrica permite conocer los gustos e intereses que tienen los visitantes al sitio web.
                .row
                  .col-lg-12.col-lg-6
                    p #[b Comparativas ] 
                    p.mb-0 Este ítem permite comparar los resultados de la web analizada con otras similares, lo que permite mejorar las estrategias y trazar metas de alcance de la empresa.
                .row
                  .col-lg-12.col-lg-6
                    p #[b ID de usuario ] 
                    p.mb-0 Es una dificultad en el análisis, en realidad se registra un navegador y no un usuario; así, si alguien abre el sitio en tres navegadores diferentes, está generando tres sesiones y no una.

    Separador  
    #t_4_4.titulo-segundo.color-secundario(data-aos="zoom-in-left")
      h2 4.4  Métricas de adquisición
    p Estas métricas están relacionadas con la audiencia del sitio web y la conversión. Encontrando:

    SlyderF.mb-5.mt-5(columnas="col-lg-6 col-xl-4")(data-aos="zoom-in-left")
      .tarjeta.color-secundario-cus.py-4.px-5
        .row.justify-content-center.mb-4
          .col-sm-3.col-lg-5.mb-4
            img(src='@/assets/curso/temas/tema4/tarjeta1/imagen1.svg')
        .title-card.bg8.mx-2.mb-4 IMPRESIONES
        p.mb-0.text-center Consiste en medir el número de veces que un anuncio ha sido visto por un usuario en cualquiera de las plataformas.
      .tarjeta.color-secundario-cus.py-4.px-5
        .row.justify-content-center.mb-4
          .col-sm-3.col-lg-5.mb-4
            img(src='@/assets/curso/temas/tema4/tarjeta1/imagen2.svg')
        .title-card.bg8.mx-2.mb-4 CLICS
        p.mb-0.text-center Mide la cantidad de veces que los usuarios hicieron clic en los anuncios de la empresa.
      .tarjeta.color-secundario-cus.py-4.px-5
        .row.justify-content-center.mb-4
          .col-sm-3.col-lg-5.mb-4
            img(src='@/assets/curso/temas/tema4/tarjeta1/imagen3.svg')
        .title-card.bg8.mx-2.mb-4 COSTO
        p.mb-0.text-center Determina el pago realizado por los clics que han conseguido los anuncios. Esto determina, en consecuencia, el costo de la campaña.
      .tarjeta.color-secundario-cus.py-4.px-5
        .row.justify-content-center.mb-4
          .col-sm-3.col-lg-5.mb-4
            img(src='@/assets/curso/temas/tema4/tarjeta1/imagen4.svg')
        .title-card.bg8.mx-2.mb-4 CTR
        p.mb-0.text-center #[em Click Through Rate], porcentaje de usuarios que hacen clic en los anuncios de la empresa en relación con las impresiones de estos.
      .tarjeta.color-secundario-cus.py-4.px-5
        .row.justify-content-center.mb-4
          .col-sm-3.col-lg-5.mb-4
            img(src='@/assets/curso/temas/tema4/tarjeta1/imagen5.svg')
        .title-card.bg8.mx-2.mb-4 CPC
        p.mb-0.text-center Costo Por Clic, determina el precio que se paga por cada clic que realizan los usuarios en un anuncio.
      .tarjeta.color-secundario-cus.py-4.px-5
        .row.justify-content-center.mb-4
          .col-sm-3.col-lg-5.mb-4
            img(src='@/assets/curso/temas/tema4/tarjeta1/imagen6.svg')
        .title-card.bg8.mx-2.mb-4 ROI
        p.mb-0.text-center Es el retorno sobre la inversión, mide el retorno que obtiene la empresa sobre la inversión generada. Se calcula restando a los ingresos el gasto y dividiendo por los ingresos obtenidos.
      .tarjeta.color-secundario-cus.py-4.px-5
        .row.justify-content-center.mb-4
          .col-sm-3.col-lg-5.mb-4
            img(src='@/assets/curso/temas/tema4/tarjeta1/imagen7.svg')
        .title-card.bg8.mx-2.mb-4 AGRUPACIÓN DE CANALES
        p.mb-0.text-center Informa sobre la procedencia del tráfico; directo, búsqueda orgánica, referencia, correo electrónico, publicidad en buscadores, publicidad en otros medios y redes sociales.

    Separador  
    #t_4_5.titulo-segundo.color-secundario(data-aos="zoom-in-left")
      h2 4.5  Informes básicos
    p Google #[em Analytics] genera informes de audiencia con datos generales relevantes a:

    .row.align-items-center.justify-content-center.mb-5
      .col-sm-12.col-md-12.col-lg-6
        .row.bg4.p-4
          ul.lista-ul.fa-ul
            li.mb-5
              i.fas.fa-check-circle.color-chulo.mb-0
              span.mb-0  #[b Visión general: ] indica de forma general las principales métricas de adquisición, comportamiento y conversión.
            li.mb-5
              i.fas.fa-check-circle.color-chulo.mb-0
              span.mb-0  #[b Todo el tráfico: ] en estas métricas se puede ver la procedencia de los visitantes: canales, mapas de árbol, fuente o medio y referencia.
            li.mb-5
              i.fas.fa-check-circle.color-chulo.mb-0
              span.mb-0  #[b #[em AdWords:] ] con estos informes se puede analizar el rendimiento de las campañas, anuncios y palabras clave.
            li.mb-5
              i.fas.fa-check-circle.color-chulo.mb-0
              span.mb-0  #[b Social: ] con esta métrica se analiza el comportamiento de los botones sociales que se hayan instalado en la web.
            li.mb-0
              i.fas.fa-check-circle.color-chulo.mb-0
              span.mb-0  #[b Campañas: ] permite medir la efectividad y el comportamiento de las campañas #[em online].
      .col-12.col-md-12.col-lg-6
        img(src='@/assets/curso/temas/tema4/imagen6.png')





</template>

<script>
export default {
  name: 'Tema4',
  data: () => ({
    // variables de vue
  }),
  mounted() {
    this.$nextTick(() => {
      this.$aosRefresh()
    })
  },
  updated() {
    this.$aosRefresh()
  },
}
</script>

<style lang="sass"></style>
