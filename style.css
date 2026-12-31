/* ===== الإعدادات: غيّر من هنا ===== */
const PASSCODE = '67255';                     // الرقم السري (لو غيرت عدد الأرقام، عدّل maxlength في index.html)
const START_DATE = new Date(2024, 3, 24);     // تاريخ البداية: (السنة، الشهر ناقص 1، اليوم)
const WHATSAPP = '201099566651';              // رقم الواتساب بكود الدولة بدون +
const MESSAGE = 'قريت رسالتك وقلبي ابتسم ❤️ وردّي هو...';
/* ================================== */

const $ = id => document.getElementById(id);
const calm = matchMedia('(prefers-reduced-motion: reduce)').matches;

/* ----- الورد المتساقط ----- */
const layers = [$('petalsBack'), $('petalsFront')].map((canvas, i) => ({ canvas, ctx: canvas.getContext('2d'), front: i === 1, petals: [] }));
let W, H, boostUntil = 0, last = 0;
const rand = (a, b) => a + Math.random() * (b - a);

function makePetal(front, anywhere) {
  const side = Math.random() < 0.2;           // جزء من الورد داخل من الجناب
  const left = Math.random() < 0.5;
  return {
    x: side ? (left ? -20 : W + 20) : rand(0, W),
    y: anywhere ? rand(-H, H) : side ? rand(0, H * 0.6) : -30,
    size: front ? rand(8, 15) : rand(4, 8),
    vy: front ? rand(1, 2.2) : rand(0.5, 1.1),
    vx: side ? (left ? 1 : -1) * rand(0.5, 1.2) : rand(-0.4, 0.4),
    angle: rand(0, 6.28), spin: rand(-0.03, 0.03),
    color: ['#c4123a', '#e0284f', '#9d0d2c'][Math.floor(rand(0, 3))],
    extra: false,
    snow: Math.random() < 0.4                 // نسبة التلج (0 = من غير تلج)
  };
}

function resize() {
  W = innerWidth; H = innerHeight;
  const dpr = Math.min(devicePixelRatio || 1, 2);
  layers.forEach(l => { l.canvas.width = W * dpr; l.canvas.height = H * dpr; l.ctx.setTransform(dpr, 0, 0, dpr, 0, 0); });
}
addEventListener('resize', resize);
resize();
layers.forEach(l => {
  const count = calm ? 8 : l.front ? 55 : 90;
  for (let i = 0; i < count; i++) l.petals.push(makePetal(l.front, true));
});

// موجة ورد: سرعة وكثافة زيادة لمدة محددة
function burst(ms, amount) {
  if (calm) return;
  boostUntil = performance.now() + ms;
  layers.forEach(l => {
    for (let i = 0; i < amount; i++) l.petals.push({ ...makePetal(l.front, false), y: rand(-H * 0.7, 0), extra: true });
  });
}

function draw(now) {
  const step = Math.min((now - last) / 16.7, 3) || 1;
  last = now;
  const speed = now < boostUntil ? 3 : 1;
  layers.forEach(l => {
    const c = l.ctx;
    c.clearRect(0, 0, W, H);
    l.petals = l.petals.filter(p => {
      p.y += p.vy * speed * step;
      p.x += (p.vx + Math.sin(p.angle) * 0.6) * step;
      p.angle += p.spin * speed * step;
      if (p.y > H + 30 || p.x < -40 || p.x > W + 40) {
        if (p.extra) return false;            // ورد الموجة يختفي بعد ما ينزل
        Object.assign(p, makePetal(l.front, false));
      }
      const s = p.size;
      c.save();
      c.translate(p.x, p.y);
      c.rotate(p.angle);
      c.scale(1, 0.6 + Math.abs(Math.sin(p.angle * 2)) * 0.4);
      c.fillStyle = p.color;
      c.beginPath();
      if (p.snow) {                           // حبة تلج
        c.fillStyle = 'rgba(255,255,255,.85)';
        c.arc(0, 0, s * 0.3, 0, 6.28);
        c.fill();
        c.restore();
        return true;
      }
      c.moveTo(0, s);
      c.bezierCurveTo(-s * 1.4, 0, -s * 0.8, -s * 1.2, 0, -s * 0.5);
      c.bezierCurveTo(s * 0.8, -s * 1.2, s * 1.4, 0, 0, s);
      c.fill();
      c.restore();
      return true;
    });
  });
  requestAnimationFrame(draw);
}
requestAnimationFrame(draw);

/* ----- شاشة القفل ----- */
const code = $('code'), card = $('lockCard');
let unlocked = false;
// تحويل الأرقام العربية لإنجليزية
const toDigits = v => v.replace(/[٠-٩]/g, d => '٠١٢٣٤٥٦٧٨٩'.indexOf(d)).replace(/\D/g, '');

function check() {
  if (unlocked) return;
  if (code.value === PASSCODE) {
    unlocked = true;
    code.blur();
    $('error').textContent = '';
    $('padlock').classList.add('open');
    burst(2500, 90);
    setTimeout(() => $('lock').classList.add('fade'), 1100);
    setTimeout(showSite, 1900);
  } else {
    $('error').textContent = 'مش ده الرمز... جرّب تاني';
    card.classList.remove('shake');
    void card.offsetWidth;                    // إعادة تشغيل الأنيميشن
    card.classList.add('shake');
    code.value = '';
  }
}
code.addEventListener('input', () => {
  code.value = toDigits(code.value);
  if (code.value.length === PASSCODE.length) check();
});
card.addEventListener('submit', e => { e.preventDefault(); check(); });

function showSite() {
  $('lock').hidden = true;
  $('site').hidden = false;
  document.body.classList.remove('locked');
  scrollTo(0, 0);
  setTimeout(() => {                          // تحول 2026 إلى 2027
    document.querySelector('.year').classList.add('turned');
    burst(2000, 60);
  }, 1200);
}

/* ----- العداد ----- */
function updateCounter() {
  const total = Math.max(0, Math.floor((Date.now() - START_DATE) / 60000));
  $('days').textContent = Math.floor(total / 1440);
  $('hours').textContent = Math.floor(total / 60) % 24;
  $('minutes').textContent = total % 60;
}
updateCounter();
setInterval(updateCounter, 1000);

/* ----- واتساب ----- */
$('reply').href = `https://wa.me/${WHATSAPP}?text=${encodeURIComponent(MESSAGE)}`;
