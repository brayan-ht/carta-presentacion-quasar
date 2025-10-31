<template>
  <div class="contenedor">
    <aside class="lado">
      <div class="foto-perfil">
        <img src="~assets/img-perfil.jpg" alt="Foto de perfil" />
      </div>
      <h1>Brayan Huamaní</h1>
      <h4>
        Estudiante de Ingeniería de <br />
        Tecnologías de Información y Sistemas
      </h4>
      <nav>
        <ul>
          <li><a href="#sobre">Sobre mí</a></li>
          <li><a href="#experiencia">Experiencia</a></li>
          <li><a href="#proyectos">Proyectos</a></li>
        </ul>
      </nav>
      <div class="redes">
        <a
          href="https://www.facebook.com/bryanalvar.huamanitineo.5"
          target="_blank"
          ><i class="fa-brands fa-facebook-f"></i
        ></a>
        <a href="https://github.com/HT15094" target="_blank"
          ><i class="fa-brands fa-github"></i
        ></a>
        <a href="https://wa.me/51910024082" target="_blank"
          ><i class="fa-brands fa-whatsapp"></i
        ></a>
      </div>
    </aside>

    <main class="contenido">
      <section id="sobre">
        <h2>Sobre mí</h2>
        <p>
          Soy un <strong>Desarrollador Web Freelance</strong> apasionado por
          transformar ideas en experiencias digitales funcionales, modernas y
          atractivas. Me especializo en la creación de
          <strong>landing pages optimizadas</strong>,
          <strong>tiendas online con pasarela de pago</strong> y
          <strong>sitios personalizados a código</strong>, donde combino diseño
          intuitivo con una arquitectura sólida y escalable. Mi enfoque está en
          <strong
            >crear interfaces de usuario accesibles y de alto
            rendimiento</strong
          >, cuidando los detalles tanto de diseño como de usabilidad, para que
          cada proyecto no solo luzca profesional, sino que también sea rápido,
          seguro y fácil de usar. <br /><br />Actualmente, trabajo como
          <strong>freelancer en Studio Camaleón</strong>, brindando soluciones
          digitales a negocios y personas que buscan destacar en internet con un
          sitio web hecho a la medida de sus necesidades. He tenido la
          oportunidad de trabajar en proyectos diversos: desde
          <strong>páginas corporativas para empresas locales</strong>, hasta
          <strong
            >tiendas online con integración de WordPress + WooCommerce</strong
          >
          y <strong>sistemas a medida en HTML, CSS y JavaScript</strong>. En mi
          tiempo libre, me gusta seguir explorando tendencias en desarrollo,
          experimentar con nuevos frameworks, aprender más sobre
          <strong>experiencia de usuario</strong> y, por supuesto, llevar mis
          ideas a código.
        </p>
      </section>

      <section id="experiencia">
        <h2>Experiencia</h2>
        <div class="linea-tiempo">
          <div class="item">
            <span class="fecha">ENE 2022</span>
            <div class="caja">
              <h3>Desarrollador Web Freelance</h3>
              <h4>Lima, Perú</h4>
              <p>
                Diseño y desarrollo de páginas web personalizadas para negocios
                y proyectos personales. Landing pages modernas, integración de
                tiendas online con pasarelas de pago, y optimización de
                interfaces responsivas. Trabajo directo con clientes para
                transformar ideas en proyectos digitales efectivos.
              </p>
            </div>
          </div>
          <div class="item">
            <span class="fecha">AGO 2022</span>
            <div class="caja">
              <h3>Becario Beca 18</h3>
              <h4>Ministerio de Educación del Perú</h4>
              <p>
                Obtuve la Beca 18 gracias a mi dedicación académica y
                compromiso social, un logro que marcó el inicio de una etapa
                decisiva en mi formación profesional y me abrió la puerta a
                nuevas oportunidades en el ámbito tecnológico y académico.
              </p>
            </div>
          </div>
          <div class="item">
            <span class="fecha">JUN 2025</span>
            <div class="caja">
              <h3>Desarrollador App Flutter</h3>
              <h4>Universidad ESAN</h4>
              <p>
                Diseñé y programé una aplicación móvil utilizando Flutter y
                Supabase, enfocada en ofrecer una experiencia ágil, moderna y
                eficiente, aplicando conceptos de desarrollo multiplataforma y
                gestión de datos en tiempo real.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section id="proyectos">
        <h2>Proyectos</h2>

        <div class="proyecto">
          <img src="~assets/pr1.png" alt="Proyecto" />
          <div class="info">
            <h3>Universidad Nacional Toribio Rodríguez de Mendoza</h3>
            <p>
              Desarrollé la web del Programa de Genética y Mejoramiento
              Genético, destacando proyectos de investigación, seminarios y
              conservación de la biodiversidad con una navegación clara y
              accesible.
            </p>
            <a href="https://plantbreeding.untrm.edu.pe/" target="_blank">
              <i class="fa-solid fa-link"></i> plantbreeding.untrm.edu.pe
            </a>
          </div>
        </div>

        <div class="proyecto">
          <img src="~assets/pr3.png" alt="Proyecto" />
          <div class="info">
            <h3>CodepIAI – Blog de Inteligencia Artificial</h3>
            <p>
              Creé un blog moderno sobre IA, con artículos de ciencia de datos,
              ofreciendo un espacio digital atractivo para empresas y
              emprendedores.
            </p>
            <a href="https://codeplai.pe/" target="_blank">
              <i class="fa-solid fa-link"></i> codeplai.pe
            </a>
          </div>
        </div>

        <div class="proyecto">
          <img src="~assets/pr2.png" alt="Proyecto" />
          <div class="info">
            <h3>RONCAS – Tienda Virtual</h3>
            <p>
              Implementé una tienda online para productos de bienestar
              respiratorio, con catálogo optimizado y un diseño que transmite
              confianza y respaldo científico.
            </p>
            <a href="https://roncas.mx/" target="_blank">
              <i class="fa-solid fa-link"></i> roncas.mx
            </a>
          </div>
        </div>
      </section>

      <footer>
        <i class="fa-solid fa-code"></i>
        <p>
          Diseñado y programado en <strong>Visual Studio Code</strong> por mí.
        </p>
      </footer>
    </main>
  </div>
</template>

<script setup>
// Efecto de animación al hacer scroll
import { onMounted } from 'vue'

onMounted(() => {
  const sections = document.querySelectorAll('.contenido section')
  const observer = new IntersectionObserver(
    entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible')
        } else {
          entry.target.classList.remove('visible')
        }
      })
    },
    { threshold: 0.1 }
  )
  sections.forEach(section => observer.observe(section))
})
</script>

<style scoped>
@import url("https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.0/css/all.min.css");
@import url("https://fonts.cdnfonts.com/css/sf-pro-display");

/* --- Tu CSS completo aquí --- */

:root {
  --fondo: #121212;
  --fondo-claro: #1f1f1f;
  --principal: #09c269;
  --fondo-principal: #25362e;
  --texto: #fafafa;
  --secundario: rgb(136, 136, 136);
  --borde: #4d4d4d9f;
  --max-ancho: 1200px;                                                
  --fuente: 'SF Pro Display', sans-serif;
  --padding: 20px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

h1{
    font-weight: 700;
    font-size: 35px;
    line-height: 1.2;
}
h2{
    font-weight: 700;
    font-size: 25px;
    
}
h3{
    color: var(--texto) !important;
}

h4{
    font-weight: 500;
    font-size: 18px;
    line-height: 1.4;
}
p{
    color: var(--secundario) !important;
    font-size: 16px !important;
    line-height: 1.4;
}
p strong{
    color: var(--texto);
    font-weight: 500 !important;
}
body {
  background: var(--fondo);
  color: var(--texto);
  font-family: var(--fuente);
  line-height: 1.6;
}

.contenedor {
  display: grid;
  grid-template-columns: 500px 1fr;
  max-width: var(--max-ancho);
  margin: 0 auto;
  min-height: 100vh;
}

.lado {
  position: sticky;
  top: 0;
  height: 100vh;
  padding: var(--padding);
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.lado .foto-perfil{
    background-color: var(--fondo-claro);
    padding: 15px 20px;
    width: min-content;
    border-radius: 20px;

}
.lado img{
    display: block;
    width: 150px;
    border-radius: 18px;
}

.lado h1 {
  color: var(--texto);
  margin-bottom: 10px;
}
.lado nav{
    margin-top: 30px;
    margin-bottom: 30px;
}
.lado nav ul {
  list-style: none;
}

.lado nav ul li {
  margin: 10px 0;
}

.lado nav ul li a {
  text-decoration: none;
  color: var(--principal);
  font-family: var(--fuente);
  position: relative;
  padding-left: 25px; 
  transition: all 200ms ease-in-out;
}

nav ul li a::before {
  content: "";
  position: absolute;
  left: 0;
  top: 50%;
  transform: translateY(-50%);
  width: 20px;
  height: 2px;
  border-radius: 3px;
  background: var(--principal);
  transition: width 0.3s ease-in-out;
}

nav ul li a:hover{
  padding-left: 35px;
}

nav ul li a:hover::before {
  width: 25px; 
}

.lado .redes{
    margin-top: 20px;
    gap: 15px;
    display: flex;
}
.lado .redes i{
    color: var(--texto);
    font-size: 25px;
    transition: all 300ms ease-in-out;
} 
.lado .redes a:hover i{
    color: var(--principal);
}  

.contenido {
  padding: var(--padding);
}

section {
  margin-bottom: 60px;
  margin-top: 4rem;
}

section h2 {
  margin-bottom: 20px;
  color: var(--principal);
  position: sticky;
  top: 0;
  background: var(--fondo);
  padding: 10px 0;
  border-bottom: 1px solid var(--borde);
  z-index: 10;
}

.linea-tiempo {
  position: relative;
  margin: 20px 0;
}

.item {
  margin-bottom: 50px;
  position: relative;
  padding-left: 120px;
}

.fecha {
  display: inline-block;
  background: var(--fondo-principal);
  color: var(--principal);
  font-size: 14px;
  font-weight: bold;
  padding: 5px 15px;
  border-radius: 20px;
  position: absolute;
  left: 0;
  top: 0;
}

.caja h3 {
  font-family: var(--fuente);
  font-size: 18px;
  color: var(--texto);
  margin-bottom: 5px;
}

.caja h4 {
  font-size: 16px;
  color: var(--texto);
  margin-bottom: 10px;
}

.caja p {
  font-size: 14px;
  color: var(--texto);
}


.proyecto {
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 40px;
  padding: 20px;
  background-color: var(--fondo-claro);
  border: 1px solid var(--borde);
  border-radius: 8px;
}

.proyecto img {
  width: 300px;
  height: 200px;
  display: block;
  object-fit: cover;
  object-position: center;
  border-radius: 10px;
  border: 1px solid var(--borde);
}

.proyecto .info h3 {
  font-size: 18px;
  margin-bottom: 10px;
}

.proyecto .info p {
  font-size: 14px;
  color: var(--texto);
  margin-bottom: 15px;
}
.proyecto .info a{
    text-decoration: none;
    color: var(--principal);
}
footer{
    width: 100%;
    align-items: center;
    justify-content: center;
    display: flex;
    flex-direction: column;
    text-align: center;
    padding-bottom: 30px;
}
footer i{
    font-size: 25px;
    color: var(--secundario);
    margin-bottom: 10px;
}
footer p{
    width: 400px;
    text-decoration: none;
}


.contenido section {
  opacity: 0;
  transform: translateY(0px);
  transition: opacity 1s ease, transform 1s ease;
}

.contenido section.visible {
  opacity: 1;
  transform: translateY(0);
}


@media (max-width: 900px) {
  .contenedor {
    grid-template-columns: 1fr;
  }
  .lado {
    position: relative;
    height: auto;
    border-right: none;
    align-items: center;
    text-align: center;
    padding-top: 7rem;
  }
  .item {
    padding-left: 0;
    margin-left: 0;
  }
  .fecha {
    position: relative;
    margin-bottom: 10px;
  }
  .punto {
    left: 0;
    position: relative;
    display: inline-block;
    margin-right: 10px;
  }
  .item:not(:last-child)::after {
    left: 6px;
  }
  .proyecto {
    flex-direction: column;
    align-items: flex-start;
  }
  .proyecto img {
    width: 100%;
  }
  footer i{
    font-size: 35px;
}
}

</style>
