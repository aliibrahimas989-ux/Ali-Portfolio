<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Ali Ibrahim | علي ابراهيم — Computer Science Student & Aspiring Software Engineer</title>
<meta name="description" content="Portfolio of Ali Ibrahim (علي ابراهيم), Computer Science student at Nile University learning Python, web and game development. | بورتفوليو علي ابراهيم، طالب علوم حاسب.">
<meta name="author" content="Ali Ibrahim">
<meta name="theme-color" content="#eaf6ff">
<meta property="og:type" content="website">
<meta property="og:title" content="Ali Ibrahim — Software Engineer in the Making">
<meta property="og:description" content="Computer Science student building with Python, the web and Unity.">
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>💠</text></svg>">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Sora:wght@300;500;700&family=Cairo:wght@400;600;800&display=swap">
<style>
:root{
  --snow:#f4fbff; --ice:#cfeeff; --sky:#7cc9ff; --cyan:#0aa4c8; --deep:#06364d; --ink:#0b2433;
  --glass:rgba(255,255,255,.42); --edge:rgba(255,255,255,.75);
  --f:'Sora','Cairo',system-ui,sans-serif;
}
:root[lang=ar]{--f:'Cairo','Sora',system-ui,sans-serif}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:5rem}
body{font-family:var(--f);color:var(--ink);background:linear-gradient(160deg,#fff 0%,var(--ice) 55%,#9fdcf5 100%) fixed;line-height:1.75;overflow-x:hidden}
#bg{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none}
main,.bar,.foot{position:relative;z-index:2}
a{color:inherit;text-decoration:none}
:focus-visible{outline:3px solid var(--cyan);outline-offset:3px;border-radius:8px}

.glass{background:var(--glass);backdrop-filter:blur(18px) saturate(1.6);-webkit-backdrop-filter:blur(18px) saturate(1.6);
  border:1px solid var(--edge);box-shadow:0 20px 50px -20px rgba(6,54,77,.35),inset 0 1px 0 rgba(255,255,255,.9)}

.bar{position:fixed;top:0;inset-inline:0;display:flex;align-items:center;gap:1.2rem;padding:.8rem clamp(1rem,4vw,3rem);
  background:rgba(244,251,255,.55);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);border-bottom:1px solid var(--edge);z-index:20}
.logo{font-weight:800;font-size:1.2rem;letter-spacing:.05em;color:var(--cyan)}
.bar nav{display:flex;gap:1.4rem;margin-inline:auto;font-size:.95rem}
.bar nav a{position:relative;padding:.2rem 0}
.bar nav a::after{content:"";position:absolute;inset-inline:0;bottom:0;height:2px;background:var(--cyan);transform:scaleX(0);transition:transform .35s}
.bar nav a:hover::after{transform:scaleX(1)}
.pill{border-radius:99px;padding:.35rem 1rem;font:600 .85rem var(--f);color:var(--deep);cursor:pointer}

.hero{min-height:100svh;display:grid;grid-template-columns:1.2fr .8fr;align-items:center;gap:2rem;padding:7rem clamp(1rem,6vw,6rem) 3rem}
.kicker{color:var(--cyan);font-weight:600;margin-bottom:.5rem}
.name{font-size:clamp(2.8rem,8vw,6.5rem);line-height:1.05;font-weight:800;color:var(--deep);text-shadow:0 2px 0 #fff,0 18px 40px rgba(10,164,200,.35)}
.name .w{display:inline-block;margin-inline-end:.25em}
.lead{max-width:34rem;margin:1.2rem 0 2rem;font-size:1.1rem;color:#24556e}
.cta{display:flex;flex-wrap:wrap;gap:1rem}
.btn{display:inline-block;padding:.85rem 1.6rem;border-radius:14px;font:600 1rem var(--f);color:var(--deep);cursor:pointer;transition:transform .25s,box-shadow .25s}
.btn:hover{transform:translateY(-3px)}
.btn.solid{background:linear-gradient(135deg,var(--sky),var(--cyan));color:#fff;border:0;box-shadow:0 14px 30px -10px rgba(10,164,200,.7)}
.btn.glass{border-radius:14px}

.portrait{justify-self:center;width:min(100%,340px);aspect-ratio:4/5;border-radius:28px;overflow:hidden;position:relative}
.portrait img{width:100%;height:100%;object-fit:cover;display:block}
.initials{display:none;place-items:center;height:100%;font-size:6rem;font-weight:800;color:var(--cyan)}
.nophoto .initials{display:grid}

.sec{padding:5rem clamp(1rem,6vw,6rem);max-width:1200px;margin-inline:auto}
.sec h2{font-size:clamp(1.8rem,4vw,3rem);color:var(--deep);margin-bottom:1.6rem;font-weight:800}
.panel{padding:2rem;border-radius:26px;max-width:46rem}
.card h3{color:var(--cyan);margin-bottom:.4rem}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1.4rem}
.card{padding:1.6rem;border-radius:22px}
[data-tilt]{transform-style:preserve-3d;transition:transform .15s ease-out;will-change:transform}

.chips{list-style:none;display:flex;flex-wrap:wrap;gap:.6rem;margin-top:1.2rem}
.chips li{padding:.35rem 1rem;border-radius:99px;background:rgba(255,255,255,.65);border:1px solid var(--edge);font-size:.9rem}
.chips.big li{font-size:1.1rem;padding:.6rem 1.4rem;box-shadow:0 10px 24px -14px var(--cyan)}

.timeline{list-style:none;display:grid;gap:1.2rem;max-width:46rem;border-inline-start:2px solid var(--sky);padding-inline-start:1.5rem}
.timeline li{display:flex;gap:1.4rem;padding:1.3rem 1.6rem;border-radius:20px;position:relative}
.timeline li::before{content:"";position:absolute;inset-inline-start:calc(-1.5rem - 7px);top:1.8rem;width:12px;height:12px;border-radius:50%;background:var(--cyan);box-shadow:0 0 0 5px rgba(10,164,200,.25)}
.timeline time{font-weight:800;color:var(--cyan);min-width:4.5rem}
.timeline h3{color:var(--deep)}

.empty{border-style:dashed}
.contact{display:grid;gap:1rem;justify-items:start}
.foot{text-align:center;padding:2rem;color:#3d6a82;font-size:.85rem}

.warp{position:fixed;inset:0;z-index:30;pointer-events:none;opacity:0;background:radial-gradient(circle,#fff 0%,var(--sky) 45%,var(--deep) 100%)}
.rv{opacity:0;transform:translateY(26px);transition:opacity .8s,transform .8s}
.rv.in{opacity:1;transform:none}

@media(max-width:820px){
  .bar nav{display:none}.bar{justify-content:space-between}
  .hero{grid-template-columns:1fr;text-align:start;padding-top:6rem}
  .portrait{order:-1;width:200px}
}
@media(prefers-reduced-motion:reduce){
  html{scroll-behavior:auto}.rv{opacity:1;transform:none;transition:none}[data-tilt]{transition:none}
}
</style>
<script type="application/ld+json">
{"@context":"https://schema.org","@type":"Person","name":"Ali Ibrahim","alternateName":"علي ابراهيم","email":"mailto:ali.ibrahim.as989@gmail.com","jobTitle":"Computer Science Student","affiliation":{"@type":"CollegeOrUniversity","name":"Nile University"},"knowsLanguage":["ar","en","de"],"knowsAbout":["Python","Web development","Game development","Unity"]}
</script>
</head>
<body>
<canvas id="bg" aria-hidden="true"></canvas>
<div class="warp" aria-hidden="true"></div>

<header class="bar">
  <a class="logo" href="#home" data-go>AI</a>
  <nav aria-label="Main">
    <a href="#about" data-go data-i18n="nav_about"></a>
    <a href="#skills" data-go data-i18n="nav_skills"></a>
    <a href="#journey" data-go data-i18n="nav_journey"></a>
    <a href="#projects" data-go data-i18n="nav_projects"></a>
    <a href="#contact" data-go data-i18n="nav_contact"></a>
  </nav>
  <button id="lang" class="glass pill" type="button" aria-label="Switch language">EN</button>
</header>

<main>
<section id="home" class="hero">
  <div class="hero-text">
    <p class="kicker" data-i18n="hero_kicker"></p>
    <h1 class="name" id="name" data-i18n="name"></h1>
    <p class="lead" data-i18n="hero_lead"></p>
    <div class="cta">
      <a class="btn solid" href="#contact" data-go data-i18n="cta_contact"></a>
      <a class="btn glass" href="assets/cv.pdf" download data-i18n="cta_cv"></a>
    </div>
  </div>
  <figure class="portrait glass" data-tilt>
    <img src="assets/photo.jpg" alt="Ali Ibrahim" width="480" height="600" onerror="this.parentNode.classList.add('nophoto');this.remove()">
    <span class="initials" aria-hidden="true">AI</span>
  </figure>
</section>

<section id="about" class="sec">
  <h2 data-i18n="about_h"></h2>
  <div class="glass panel" data-tilt>
    <p data-i18n="about_p"></p>
    <ul class="chips">
      <li data-i18n="lang_ar"></li><li data-i18n="lang_en"></li><li data-i18n="lang_de"></li>
      <li data-i18n="hob_photo"></li><li data-i18n="hob_game"></li><li data-i18n="hob_chess"></li>
    </ul>
  </div>
</section>

<section id="skills" class="sec">
  <h2 data-i18n="skills_h"></h2>
  <div class="grid">
    <article class="glass card" data-tilt><h3>Python</h3><p data-i18n="sk_py"></p></article>
    <article class="glass card" data-tilt><h3 data-i18n="sk_web_t"></h3><p data-i18n="sk_web"></p></article>
    <article class="glass card" data-tilt><h3 data-i18n="sk_game_t"></h3><p data-i18n="sk_game"></p></article>
  </div>
</section>

<section id="journey" class="sec">
  <h2 data-i18n="journey_h"></h2>
  <ol class="timeline">
    <li class="glass"><time>2026</time><div><h3 data-i18n="j1_t"></h3><p data-i18n="j1_p"></p></div></li>
    <li class="glass"><time data-i18n="j2_time"></time><div><h3 data-i18n="j2_t"></h3><p data-i18n="j2_p"></p></div></li>
  </ol>
</section>

<section id="projects" class="sec">
  <h2 data-i18n="proj_h"></h2>
  <div class="glass panel empty" data-tilt>
    <p data-i18n="proj_p"></p>
  </div>
</section>

<section id="learning" class="sec">
  <h2 data-i18n="learn_h"></h2>
  <ul class="chips big">
    <li>Python</li><li>Unity</li><li>HTML · CSS · JavaScript</li><li>Three.js · GSAP</li>
  </ul>
</section>

<section id="contact" class="sec">
  <h2 data-i18n="contact_h"></h2>
  <div class="glass panel contact" data-tilt>
    <p data-i18n="contact_p"></p>
    <a class="btn solid" href="mailto:ali.ibrahim.as989@gmail.com">ali.ibrahim.as989@gmail.com</a>
    <button class="btn glass" id="wa" type="button" data-copy="@its_Ali_9"><span>WhatsApp: @its_Ali_9</span></button>
  </div>
</section>
</main>

<footer class="foot">© <span id="yr"></span> Ali Ibrahim</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js" defer></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js" defer></script>
<script>
window.I18N = {
  ar: {
    name: 'علي ابراهيم',
    nav_about: 'نبذة', nav_skills: 'المهارات', nav_journey: 'رحلتي', nav_projects: 'المشاريع', nav_contact: 'تواصل',
    hero_kicker: 'طالب علوم الحاسب',
    hero_lead: 'أتعلم لأصبح مهندس برمجيات محترفًا، وأبني بـ Python وتطوير الويب والألعاب.',
    cta_contact: 'تواصل معي', cta_cv: 'تحميل السيرة الذاتية',
    about_h: 'نبذة عني',
    about_p: 'أنا علي ابراهيم، طالب في السنة الأولى بعلوم الحاسب في جامعة النيل (خريف 2026). أتعلم Python وUnity، ولدي معرفة جيدة بتطوير الويب والألعاب، وهدفي أن أصبح مهندس برمجيات محترفًا.',
    lang_ar: 'العربية', lang_en: 'الإنجليزية', lang_de: 'الألمانية',
    hob_photo: 'التصوير', hob_game: 'ألعاب الفيديو', hob_chess: 'الشطرنج',
    skills_h: 'المهارات التقنية',
    sk_py: 'أكتب بها وأتعلم المزيد كل يوم.',
    sk_web_t: 'تطوير الويب', sk_web: 'HTML وCSS وJavaScript لبناء مواقع متجاوبة.',
    sk_game_t: 'تطوير الألعاب', sk_game: 'أتعلم Unity لبناء الألعاب.',
    journey_h: 'رحلتي',
    j1_t: 'جامعة النيل', j1_p: 'بدأت دراسة علوم الحاسب في خريف 2026.',
    j2_time: 'الآن', j2_t: 'التعلّم المستمر', j2_p: 'Python وUnity وتطوير الويب.',
    proj_h: 'المشاريع',
    proj_p: 'لا توجد مشاريع منشورة بعد. سأضيف هنا كل مشروع أكمله مع رابطه.',
    learn_h: 'ما أتعلمه الآن',
    contact_h: 'تواصل معي',
    contact_p: 'اكتب لي على البريد أو على واتساب.',
    copied: 'تم نسخ اسم المستخدم'
  },
  en: {
    name: 'Ali Ibrahim',
    nav_about: 'About', nav_skills: 'Skills', nav_journey: 'Journey', nav_projects: 'Projects', nav_contact: 'Contact',
    hero_kicker: 'Computer Science student',
    hero_lead: 'Learning to become a professional software engineer, building with Python, web and game development.',
    cta_contact: 'Contact me', cta_cv: 'Download CV',
    about_h: 'About me',
    about_p: 'I am Ali Ibrahim, a first-year Computer Science student at Nile University (Fall 2026). I am learning Python and Unity, I know a lot about web and game development, and I aim to become a professional software engineer.',
    lang_ar: 'Arabic', lang_en: 'English', lang_de: 'German',
    hob_photo: 'Photography', hob_game: 'Video gaming', hob_chess: 'Chess',
    skills_h: 'Technical skills',
    sk_py: 'I write it and learn more every day.',
    sk_web_t: 'Web development', sk_web: 'HTML, CSS and JavaScript for responsive websites.',
    sk_game_t: 'Game development', sk_game: 'Learning Unity to build games.',
    journey_h: 'My journey',
    j1_t: 'Nile University', j1_p: 'Started studying Computer Science in Fall 2026.',
    j2_time: 'Now', j2_t: 'Ongoing learning', j2_p: 'Python, Unity and web development.',
    proj_h: 'Projects',
    proj_p: 'No published projects yet. Each finished project will appear here with its link.',
    learn_h: 'What I am learning',
    contact_h: 'Get in touch',
    contact_p: 'Write to me by email or on WhatsApp.',
    copied: 'Username copied'
  }
};

(() => {
  const $ = (s, r = document) => r.querySelector(s);
  const $$ = (s, r = document) => [...r.querySelectorAll(s)];
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches;
  const root = document.documentElement;
  const warp = $('.warp');

  /* ---------- Language ---------- */
  let lang = 'ar';
  try { lang = localStorage.getItem('lang') || (navigator.language.startsWith('ar') ? 'ar' : 'en'); } catch (e) {}

  function splitName() {
    const n = $('#name');
    n.innerHTML = n.textContent.split(' ').map(w => `<span class="w">${w}</span>`).join('');
  }
  function setLang(l) {
    lang = l;
    root.lang = l; root.dir = l === 'ar' ? 'rtl' : 'ltr';
    $$('[data-i18n]').forEach(el => { el.textContent = I18N[l][el.dataset.i18n]; });
    $('#lang').textContent = l === 'ar' ? 'EN' : 'عربي';
    splitName();
    try { localStorage.setItem('lang', l); } catch (e) {}
  }
  $('#lang').addEventListener('click', () => setLang(lang === 'ar' ? 'en' : 'ar'));
  setLang(lang);
  $('#yr').textContent = new Date().getFullYear();

  /* ---------- Copy WhatsApp username ---------- */
  const wa = $('#wa');
  wa.addEventListener('click', async () => {
    const label = $('span', wa), old = label.textContent;
    try { await navigator.clipboard.writeText(wa.dataset.copy); label.textContent = I18N[lang].copied; }
    catch (e) { label.textContent = wa.dataset.copy; }
    setTimeout(() => (label.textContent = old), 1800);
  });

  /* ---------- Scroll reveal (light) ---------- */
  const io = new IntersectionObserver(es => es.forEach(e => e.isIntersecting && (e.target.classList.add('in'), io.unobserve(e.target))), { threshold: .15 });
  $$('.sec h2, .panel, .card, .timeline li, .chips.big').forEach(el => { el.classList.add('rv'); io.observe(el); });

  /* ---------- 3D tilt on glass ---------- */
  if (!reduce && matchMedia('(pointer:fine)').matches) {
    $$('[data-tilt]').forEach(el => {
      el.addEventListener('pointermove', e => {
        const r = el.getBoundingClientRect();
        const x = (e.clientX - r.left) / r.width - .5, y = (e.clientY - r.top) / r.height - .5;
        el.style.transform = `perspective(800px) rotateY(${x * 12}deg) rotateX(${-y * 12}deg) translateZ(8px)`;
      });
      el.addEventListener('pointerleave', () => (el.style.transform = ''));
    });
  }

  /* ---------- Three.js world ---------- */
  const state = { mx: 0, my: 0, sp: 0, dive: 0 };
  let cam, group;
  window.addEventListener('pointermove', e => {
    state.mx = e.clientX / innerWidth - .5; state.my = e.clientY / innerHeight - .5;
  });
  addEventListener('scroll', () => {
    state.sp = scrollY / Math.max(1, document.body.scrollHeight - innerHeight);
  }, { passive: true });

  function initWorld() {
    if (!window.THREE) return;
    let renderer;
    try { renderer = new THREE.WebGLRenderer({ canvas: $('#bg'), alpha: true, antialias: true }); } catch (e) { return; }
    renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
    const scene = new THREE.Scene();
    cam = new THREE.PerspectiveCamera(50, 1, .1, 100);
    cam.position.z = 7;

    scene.add(new THREE.AmbientLight(0xffffff, .8));
    const l1 = new THREE.PointLight(0x7cc9ff, 2.2, 30); l1.position.set(4, 4, 5); scene.add(l1);
    const l2 = new THREE.PointLight(0x0aa4c8, 1.6, 30); l2.position.set(-5, -3, 3); scene.add(l2);

    group = new THREE.Group(); scene.add(group);
    const core = new THREE.Mesh(
      new THREE.IcosahedronGeometry(1.4, 1),
      new THREE.MeshPhysicalMaterial({ color: 0xbfe8ff, metalness: .2, roughness: .08, clearcoat: 1, transparent: true, opacity: .62, flatShading: true })
    );
    const shell = new THREE.Mesh(
      new THREE.IcosahedronGeometry(2.1, 1),
      new THREE.MeshBasicMaterial({ color: 0x0aa4c8, wireframe: true, transparent: true, opacity: .25 })
    );
    const ringMat = new THREE.MeshPhysicalMaterial({ color: 0xffffff, metalness: .6, roughness: .15, transparent: true, opacity: .8 });
    const r1 = new THREE.Mesh(new THREE.TorusGeometry(2.8, .035, 16, 120), ringMat);
    const r2 = r1.clone(); r2.scale.setScalar(1.25); r2.rotation.x = 1.2;
    group.add(core, shell, r1, r2);

    const N = 700, pos = new Float32Array(N * 3);
    for (let i = 0; i < N * 3; i++) pos[i] = (Math.random() - .5) * 28;
    const pg = new THREE.BufferGeometry(); pg.setAttribute('position', new THREE.BufferAttribute(pos, 3));
    const dust = new THREE.Points(pg, new THREE.PointsMaterial({ color: 0x0aa4c8, size: .035, transparent: true, opacity: .7 }));
    scene.add(dust);

    const resize = () => {
      renderer.setSize(innerWidth, innerHeight, false);
      cam.aspect = innerWidth / innerHeight; cam.updateProjectionMatrix();
    };
    resize(); addEventListener('resize', resize);

    const clock = new THREE.Clock();
    let cx = 0, cy = 0;
    (function loop() {
      const t = clock.getElapsedTime();
      cx += (state.mx - cx) * .05; cy += (state.my - cy) * .05;
      const wide = innerWidth > 820;
      group.position.x = (wide ? Math.sin(state.sp * Math.PI * 2) * 2.2 : 0) * (document.dir === 'rtl' ? -1 : 1);
      group.position.y = wide ? 0 : 1.6;
      group.rotation.y = t * .25 + cx * 1.6 + state.sp * 6;
      group.rotation.x = cy * 1.2 + state.sp * 2;
      r1.rotation.x = t * .4; r2.rotation.y = t * .3;
      shell.rotation.z = -t * .12;
      dust.rotation.y = t * .02 + state.sp;
      cam.position.z = 7 - state.dive * 5.5 - state.sp * 1.2;
      renderer.render(scene, cam);
      reduce ? null : requestAnimationFrame(loop);
    })();
  }
  addEventListener('load', initWorld);

  /* ---------- Hero entrance (one orchestrated moment) ---------- */
  addEventListener('load', () => {
    if (!window.gsap || reduce) return;
    gsap.from('.name .w', { yPercent: 110, rotateX: -80, opacity: 0, duration: 1.1, stagger: .15, ease: 'expo.out', transformOrigin: '50% 100%' });
    gsap.from('.kicker, .lead, .cta', { opacity: 0, y: 20, duration: .8, delay: .5, stagger: .12 });
    gsap.from('.portrait', { opacity: 0, scale: .85, rotateY: 25, duration: 1.2, delay: .3, ease: 'power3.out' });
  });

  /* ---------- Dive transition between sections ---------- */
  $$('[data-go]').forEach(a => a.addEventListener('click', e => {
    const target = $(a.getAttribute('href'));
    if (!target) return;
    e.preventDefault();
    if (!window.gsap || reduce) { target.scrollIntoView(); return; }
    const tl = gsap.timeline();
    tl.to(state, { dive: 1, duration: .55, ease: 'power3.in' })
      .to(warp, { opacity: 1, duration: .35 }, '<.2')
      .add(() => { root.style.scrollBehavior = 'auto'; target.scrollIntoView(); root.style.scrollBehavior = ''; })
      .to(state, { dive: 0, duration: .8, ease: 'power3.out' })
      .to(warp, { opacity: 0, duration: .6 }, '<');
  }));
})();
</script>
</body>
</html>
