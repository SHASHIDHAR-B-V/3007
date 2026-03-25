/* ============================================================
   script.js — Portfolio Interactions
   ============================================================ */

/* ── TOUCH DETECTION ── */
const isTouch = window.matchMedia('(pointer: coarse)').matches;
if (!isTouch) {
  document.getElementById('cursor-wrap').style.display = 'block';
}

/* ── CUSTOM CURSOR — Color Shift Spotlight ── */
if (!isTouch) {
  const dot  = document.getElementById('cDot');
  const glow = document.getElementById('cGlow');
  const spot = document.getElementById('cSpot');

  let mx = -200, my = -200, gx = -200, gy = -200;

  /* Cycling color palette for spotlight — changes on each new text element */
  const palette = [
    ['rgba(124,58,237,0.95)',  'rgba(6,182,212,0.6)'],
    ['rgba(6,182,212,0.95)',   'rgba(245,158,11,0.5)'],
    ['rgba(245,158,11,0.95)',  'rgba(236,72,153,0.5)'],
    ['rgba(236,72,153,0.95)',  'rgba(99,102,241,0.5)'],
    ['rgba(16,185,129,0.95)',  'rgba(124,58,237,0.5)'],
  ];
  let pidx = 0, lastEl = null;

  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;

    /* Move dot instantly */
    dot.style.left = mx + 'px';
    dot.style.top  = my + 'px';

    /* Update spotlight CSS vars */
    spot.style.setProperty('--cx', mx + 'px');
    spot.style.setProperty('--cy', my + 'px');
    document.body.classList.add('cursor-active');

    /* Shift spotlight color when entering a new text element */
    const el = document.elementFromPoint(mx, my);
    if (el && el !== lastEl) {
      lastEl = el;
      const textTags = ['H1','H2','H3','H4','H5','P','SPAN','A','LI','LABEL','DIV','BLOCKQUOTE'];
      if (textTags.includes(el.tagName) && el.childNodes.length) {
        pidx = (pidx + 1) % palette.length;
        const [c1, c2] = palette[pidx];
        spot.style.background =
          `radial-gradient(circle 90px at var(--cx) var(--cy), ${c1} 0%, ${c2} 42%, transparent 76%)`;
      }
    }
  });

  document.addEventListener('mouseleave', () => {
    document.body.classList.remove('cursor-active');
  });

  /* Lerp glow ring — lags behind cursor for smooth feel */
  function lerp(a, b, t) { return a + (b - a) * t; }
  (function loop() {
    gx = lerp(gx, mx, 0.10);
    gy = lerp(gy, my, 0.10);
    glow.style.left = gx + 'px';
    glow.style.top  = gy + 'px';
    requestAnimationFrame(loop);
  })();

  /* Grow cursor on interactive elements */
  document.querySelectorAll('a, button, .work-card, .service-card, .testi-card, .tag, .process-step')
    .forEach(el => {
      el.addEventListener('mouseenter', () => {
        document.body.classList.add('cursor-hover');
        glow.style.borderColor = 'rgba(245,158,11,0.8)';
      });
      el.addEventListener('mouseleave', () => {
        document.body.classList.remove('cursor-hover');
        glow.style.borderColor = 'rgba(6,182,212,0.55)';
      });
    });
}

/* ── DARK / LIGHT THEME TOGGLE ── */
const html   = document.documentElement;
const toggle = document.getElementById('themeToggle');
let theme    = localStorage.getItem('theme') || 'dark';

function applyTheme(t) {
  html.setAttribute('data-theme', t);
  toggle.textContent = t === 'dark' ? '☀️' : '🌙';
  toggle.setAttribute('title', t === 'dark' ? 'Switch to Light Mode' : 'Switch to Dark Mode');
  localStorage.setItem('theme', t);
  theme = t;
}

/* Apply saved or default theme on load */
applyTheme(theme);

toggle.addEventListener('click', () => {
  applyTheme(theme === 'dark' ? 'light' : 'dark');
});

/* ── HAMBURGER MENU ── */
const burger = document.getElementById('hamburger');
const drawer = document.getElementById('mobileDrawer');

burger.addEventListener('click', () => {
  burger.classList.toggle('open');
  drawer.classList.toggle('open');
});

/* Close drawer when any mobile link is clicked */
document.querySelectorAll('.mob-link').forEach(a => {
  a.addEventListener('click', () => {
    burger.classList.remove('open');
    drawer.classList.remove('open');
  });
});

/* ── SCROLL REVEAL ── */
const ro = new IntersectionObserver(entries => {
  entries.forEach((e, i) => {
    if (e.isIntersecting) {
      setTimeout(() => e.target.classList.add('visible'), i * 80);
      ro.unobserve(e.target);
    }
  });
}, { threshold: 0.08 });

document.querySelectorAll('.reveal').forEach(el => ro.observe(el));

/* ── COUNTER ANIMATION ── */
function animCount(el, target) {
  let cur = 0;
  const step = target / 60;
  const iv = setInterval(() => {
    cur += step;
    if (cur >= target) { cur = target; clearInterval(iv); }
    el.textContent = Math.floor(cur);
  }, 16);
}

const co = new IntersectionObserver(entries => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      animCount(e.target, parseInt(e.target.dataset.count, 10));
      co.unobserve(e.target);
    }
  });
}, { threshold: 0.5 });

document.querySelectorAll('.stat-num').forEach(el => co.observe(el));

/* ── NAV ACTIVE STATE ON SCROLL ── */
window.addEventListener('scroll', () => {
  const y = window.scrollY;
  document.querySelectorAll('.nav-links a').forEach(a => {
    const target = document.querySelector(a.getAttribute('href'));
    if (target) {
      const top = target.offsetTop - 120;
      const bot = top + target.offsetHeight;
      a.style.color = (y >= top && y < bot) ? 'var(--accent2)' : '';
    }
  });
}, { passive: true });
