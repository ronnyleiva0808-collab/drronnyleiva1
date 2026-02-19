<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Perfil Médico | Dr. Ronny Leiva - Neurocirugía</title>
  <meta name="description" content="Dr. Ronny Leiva - Neurocirujano. Especialista en cirugía guiada por computadora, base de cráneo, columna y abordajes microquirúrgicos. Agende cita por WhatsApp." />
  <link rel="icon" href="favicon.ico" />

  <!-- JSON-LD: datos estructurados (reemplazar si lo desea) -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Physician",
    "name": "Dr. Ronny Leiva",
    "image": "https://example.com/foto-ronny-leiva.jpg",
    "medicalSpecialty": "Neurosurgery",
    "description": "Neurocirujano con entrenamiento avanzado en abordajes microquirúrgicos y cirugía guiada por computadora.",
    "telephone": "+50496647602",
    "email": "ronnyleiva0808@gmail.com",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Hospital CMEQ",
      "addressLocality": "Juticalpa",
      "addressRegion": "Olancho",
      "addressCountry": "HN"
    }
  }
  </script>

  <style>
    :root{
      --accent:#1b3c59;
      --muted:#6b7280;
      --bg:#f4f8fb;
      --card:#ffffff;
      --radius:12px;
    }
    *{box-sizing:border-box}
    body {
      margin: 0;
      font-family: Inter, system-ui, -apple-system, Arial, Helvetica, sans-serif;
      background: var(--bg);
      color: #111827;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
      line-height:1.5;
    }
    header{
      background: linear-gradient(90deg,var(--accent), #134055);
      color:#fff;
      padding:28px 18px;
      text-align:center;
    }
    header .top{
      max-width:1100px;margin:auto;display:flex;gap:16px;align-items:center;justify-content:space-between;flex-wrap:wrap;
    }
    header h1{margin:0;font-size:1.6rem}
    header p{margin:0;opacity:.95}
    .container{max-width:1100px;margin:22px auto;padding:0 18px}

    /* Profile card */
    .profile{
      display:grid;grid-template-columns:320px 1fr;gap:24px;background:var(--card);padding:22px;border-radius:var(--radius);box-shadow:0 6px 20px rgba(8,15,25,0.06);
    }
    .profile-left{display:flex;flex-direction:column;gap:14px}
    .profile-left img{width:100%;height:320px;object-fit:cover;border-radius:10px;display:block}
    .badges{display:flex;gap:8px;flex-wrap:wrap}
    .badge{background:#eef6ff;color:var(--accent);padding:8px 10px;border-radius:8px;font-weight:600;font-size:.88rem}

    .cta-row{display:flex;gap:12px;margin-top:12px}
    .btn{display:inline-flex;align-items:center;gap:8px;padding:11px 14px;border-radius:10px;text-decoration:none;font-weight:700}
    .btn-primary{background:var(--accent);color:#fff}
    .btn-outline{border:2px solid rgba(27,60,89,0.12);background:transparent;color:var(--accent)}

    h2{color:var(--accent);margin:0 0 6px 0}
    .muted{color:var(--muted)}

    /* Sections */
    .sections{display:grid;grid-template-columns:1fr 360px;gap:22px;margin-top:22px}
    .card{background:var(--card);padding:18px;border-radius:var(--radius);box-shadow:0 6px 20px rgba(8,15,25,0.04)}
    ul{padding-left:18px}

    /* Gallery */
    .gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:12px}
    .gallery img{width:100%;height:110px;object-fit:cover;border-radius:8px}

    /* Contact */
    .contact-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .contact-item{background:#f8fafc;padding:12px;border-radius:8px;text-align:center}

    /* Testimonials */
    .testimonials{display:flex;flex-direction:column;gap:10px}
    .testimonial{padding:12px;border-left:4px solid #e6eef8;background:#fbfdff;border-radius:8px}

    /* Responsive */
    @media (max-width:980px){
      .profile{grid-template-columns:1fr}
      .sections{grid-template-columns:1fr}
      .contact-grid{grid-template-columns:repeat(2,1fr)}
    }
    @media (max-width:520px){
      header .top{flex-direction:column;align-items:center}
      .contact-grid{grid-template-columns:1fr}
    }

    /* Small print */
    footer{margin-top:28px;background:var(--accent);color:#fff;padding:16px;border-radius:10px;text-align:center}

    /* Accessibility focus */
    a:focus,button:focus{outline:3px solid rgba(30,64,175,0.18);outline-offset:3px}

  </style>
</head>
<body>

  <header>
    <div class="top">
      <div>
        <h1>Dr. Ronny Leiva</h1>
        <p class="muted">Neurocirujano • Cirugía cerebral, columna y base de cráneo</p>
      </div>
      <div style="display:flex;gap:10px;align-items:center">
        <a class="btn btn-primary" href="https://wa.me/50496647602" target="_blank" aria-label="Agendar cita por WhatsApp">📲 Agendar cita</a>
        <a class="btn btn-outline" href="#contact" aria-label="Descargar CV">📄 Descargar CV</a>
      </div>
    </div>
  </header>

  <main class="container" id="main">

    <section class="profile" aria-labelledby="perfil-heading">
      <div class="profile-left">
        <!-- Reemplazar foto por la real en la carpeta -->
        <img src="1000892578.jpg" alt="Dr. Ronny Leiva durante entrenamiento/actividad clínica" loading="lazy" />

        <div class="badges" aria-hidden="true">
          <span class="badge">Entrenamiento: Clínica Mayo</span>
          <span class="badge">Fellow Skull Base - CNS (EE. UU.)</span>
          <span class="badge">Fellow FLANC</span>
        </div>

        <div class="card">
          <h3 style="margin:0 0 6px 0">Contacto rápido</h3>
          <div class="contact-grid">
            <div class="contact-item">
              <strong>Teléfono</strong>
              <p><a href="tel:+50496647602">+504 9664-7602</a></p>
            </div>
            <div class="contact-item">
              <strong>Email</strong>
              <p><a href="mailto:ronnyleiva0808@gmail.com">ronnyleiva0808@gmail.com</a></p>
            </div>
            <div class="contact-item">
              <strong>Ubicación</strong>
              <p>Hospital CMEQ<br>Juticalpa, Olancho, Honduras</p>
            </div>
          </div>
        </div>

      </div>

      <div>
        <h2 id="perfil-heading">Perfil Profesional</h2>
        <p>
          Soy <strong>Dr. Ronny Leiva</strong>, especialista en <strong>Neurocirugía</strong> con énfasis en
          <strong>cirugía guiada por computadora</strong> y abordajes microquirúrgicos. Mi entrenamiento incluye experiencia en la <em>Clínica Mayo</em>, así como fellowships en base de cráneo y acreditación regional (Fellow FLANC).
        </p>

        <div style="display:flex;gap:12px;margin-top:14px;flex-wrap:wrap">
          <a class="btn btn-primary" href="https://wa.me/50496647602" target="_blank">Solicitar consulta</a>
          <a class="btn btn-outline" href="#areas">Ver especialidades</a>
        </div>

        <div style="margin-top:16px;display:grid;gap:10px">
          <div class="card">
            <h3 style="margin-top:0">Áreas de Especialidad</h3>
            <ul id="areas">
              <li>Cirugía guiada por computadora</li>
              <li>Abordajes microquirúrgicos</li>
              <li>Cirugía de base de cráneo</li>
              <li>Cirugía de columna vertebral</li>
              <li>Neurocirugía mínimamente invasiva</li>
              <li>Tratamiento de tumores cerebrales y vasculares complejos</li>
            </ul>
          </div>

          <div class="card">
            <h3 style="margin-top:0">Publicaciones y Presentaciones</h3>
            <p class="muted">(Reemplace por su lista de publicaciones. Se recomienda enlazar a DOI / PDF.)</p>
            <ul>
              <li>Artículo 1 — Título, Revista, Año</li>
              <li>Artículo 2 — Título, Revista, Año</li>
              <li>Presentación — Congreso, Ciudad, Año</li>
            </ul>
          </div>

        </div>

      </div>
    </section>

    <div class="sections">
      <aside class="card" aria-labelledby="galeria-heading">
        <h3 id="galeria-heading">Galería</h3>
        <p class="muted">Imágenes de instalaciones, equipo y tecnología.</p>
        <div class="gallery">
          <img src="1000892578.jpg" alt="Dr. Ronny Leiva en entorno clínico y entrenamiento especializado" loading="lazy" />
          <img src="galeria1.jpg" alt="Instalaciones médicas" loading="lazy" />
          <img src="galeria2.jpg" alt="Equipo médico" loading="lazy" />
          <img src="galeria3.jpg" alt="Tecnología quirúrgica" loading="lazy" />
        </div>

        <hr style="margin:12px 0;border:none;border-top:1px solid #eef3f7" />

        <h4 style="margin:0 0 8px 0">Testimonios</h4>
        <div class="testimonials">
          <div class="testimonial">"Excelente atención y resultados. — Paciente A"</div>
          <div class="testimonial">"Profesional y muy humano. Recomendado. — Paciente B"</div>
        </div>

      </aside>

      <section class="card" aria-labelledby="contact-form-heading">
        <h3 id="contact-form-heading">Contacto y Citas</h3>
        <p class="muted">Complete el formulario o use el enlace de WhatsApp para agendar inmediatamente.</p>

        <!-- Formulario básico: Reemplace "YOUR_FORMSPREE_ID" por su endpoint de Formspree o su servicio preferido -->
        <form action="https://formspree.io/f/YOUR_FORMSPREE_ID" method="POST" style="display:grid;gap:10px">
          <label>
            <span class="muted">Nombre completo</span>
            <input type="text" name="name" required placeholder="Ej. Juan Pérez" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef8"/>
          </label>
          <label>
            <span class="muted">Teléfono o WhatsApp</span>
            <input type="tel" name="phone" required placeholder="+504 9xxx-xxxx" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef8"/>
          </label>
          <label>
            <span class="muted">Correo electrónico</span>
            <input type="email" name="email" placeholder="ejemplo@mail.com" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef8"/>
          </label>
          <label>
            <span class="muted">Motivo de la consulta</span>
            <textarea name="message" rows="4" placeholder="Breve descripción" style="width:100%;padding:10px;border-radius:8px;border:1px solid #e6eef8"></textarea>
          </label>

          <div style="display:flex;gap:10px">
            <button type="submit" class="btn btn-primary">Enviar solicitud</button>
            <a class="btn btn-outline" href="https://wa.me/50496647602" target="_blank">Enviar por WhatsApp</a>
          </div>
        </form>

        <hr style="margin:14px 0;border:none;border-top:1px solid #eef3f7" />

        <h4 style="margin:0 0 8px 0">Mapa</h4>
        <div style="border-radius:8px;overflow:hidden;box-shadow:0 6px 16px rgba(8,15,25,0.06)">
          <!-- Iframe embebido: reemplace la query por la ubicación exacta si desea -->
          <iframe
            src="https://www.google.com/maps?q=Juticalpa+Olancho&output=embed"
            width="100%" height="240" style="border:0;display:block" loading="lazy" referrerpolicy="no-referrer-when-downgrade" aria-label="Mapa de ubicación"></iframe>
        </div>

      </section>
    </div>

    <section style="margin-top:20px" class="card" aria-labelledby="faq-heading">
      <h3 id="faq-heading">Preguntas Frecuentes</h3>
      <details>
        <summary>¿Cómo agendo una consulta?</summary>
        <p class="muted">Puede agendar por WhatsApp, por teléfono o enviando el formulario en esta página.</p>
      </details>
      <details>
        <summary>¿Atiende emergencias?</summary>
        <p class="muted">Para emergencias favor dirigirse al hospital más cercano o llamar al número de contacto.</p>
      </details>
    </section>

  </main>

  <footer>
    <div style="max-width:1100px;margin:auto;padding:6px 18px;display:flex;flex-direction:column;gap:8px">
      <div style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap">
        <div>© 2026 Dr. Ronny Leiva • Neurocirugía Avanzada</div>
        <div style="display:flex;gap:8px">
          <a href="#" style="color:rgba(255,255,255,0.9);text-decoration:none">Política de privacidad</a>
          <a href="#" style="color:rgba(255,255,255,0.9);text-decoration:none">Aviso legal</a>
        </div>
      </div>
      <div class="muted" style="font-size:.9rem">Este sitio es informativo y no sustituye la consulta médica profesional.</div>
    </div>
  </footer>

</body>
</html>
