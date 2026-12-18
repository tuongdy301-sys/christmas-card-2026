# christmas-card-2026
Christmas Greeting Card 2026 - 3D Light Effects

<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Merry Christmas 3D</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: #020611;
  font-family: Georgia, serif;
}

canvas {
  display: block;
  width: 100vw;
  height: 100vh;
  touch-action: none;
}
</style>
</head>

<body>
<canvas id="scene"></canvas>

<script>
const canvas = document.getElementById("scene");
const ctx = canvas.getContext("2d");

let width = 0;
let height = 0;
let dpr = 1;

function resize() {
  dpr = Math.min(window.devicePixelRatio || 1, 2);
  width = window.innerWidth;
  height = window.innerHeight;

  canvas.width = Math.floor(width * dpr);
  canvas.height = Math.floor(height * dpr);

  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}

window.addEventListener("resize", resize);
resize();

// ========================================
// 1. PHÉP CHIẾU KHÔNG GIAN 3D
// ========================================

function project(x, y, z, angle, scale, camY = -10) {
  const cosA = Math.cos(angle);
  const sinA = Math.sin(angle);

  const rx = x * cosA - z * sinA;
  const rz = x * sinA + z * cosA;
  const ry = y + camY;

  const fov = 720;
  const distance = 620 - rz;
  const factor = fov / Math.max(80, distance);

  return {
    sx: width * 0.5 + rx * factor * scale,
    sy: height * 0.54 - ry * factor * scale,
    scale: factor * scale,
    depth: rz
  };
}

// ========================================
// 2. TUYẾT RƠI
// ========================================

const snow = [];

for (let i = 0; i < 240; i++) {
  snow.push({
    x: (Math.random() - 0.5) * 900,
    y: (Math.random() - 0.5) * 650,
    z: (Math.random() - 0.5) * 600,
    r: 1.2 + Math.random() * 2.4,
    speedY: 0.7 + Math.random() * 1.4,
    driftX: (Math.random() - 0.5) * 0.45,
    alpha: 0.45 + Math.random() * 0.55
  });
}

function updateAndDrawSnow() {
  for (const p of snow) {
    p.y -= p.speedY;
    p.x += p.driftX + Math.sin(p.y * 0.015) * 0.15;

    if (p.y < -330) {
      p.y = 330;
      p.x = (Math.random() - 0.5) * 900;
    }

    const pr = project(p.x, p.y, p.z, 0, 1, 0);

    ctx.beginPath();
    ctx.arc(
      pr.sx,
      pr.sy,
      Math.max(0.8, p.r * pr.scale),
      0,
      Math.PI * 2
    );

    ctx.fillStyle = `rgba(255,255,255,${p.alpha})`;
    ctx.fill();
  }
}

// ========================================
// 3. VÒNG TRÒN ÁNH SÁNG DƯỚI GỐC CÂY
// ========================================

const baseDots = [];

const ringRadii = [65, 95, 125, 155, 185, 215, 245];

ringRadii.forEach((rad, idx) => {
  const count = 24 + idx * 14;

  for (let i = 0; i < count; i++) {
    const theta = (i / count) * Math.PI * 2;

    baseDots.push({
      x: Math.cos(theta) * rad,
      y: -175,
      z: Math.sin(theta) * rad,
      size: 1.4 + (idx % 2) * 0.5
    });
  }
});

// ========================================
// 4. CÂY THÔNG 3D BẰNG HẠT SÁNG
// ========================================

const treeHeight = 330;
const baseY = -175;
const maxRadius = 155;

const treeParticles = [];
const totalTreeParticles = 6000;

const greenPalette = [
  "#166534",
  "#15803d",
  "#16a34a",
  "#22c55e",
  "#4ade80",
  "#0f5132"
];

for (let i = 0; i < totalTreeParticles; i++) {
  const t = Math.pow(Math.random(), 0.78);

  const y = baseY + (1 - t) * treeHeight;
  const tierWave = 1 + 0.08 * Math.sin(t * Math.PI * 16);

  const coneRadius = t * maxRadius * tierWave;
  const r = coneRadius * (0.35 + 0.65 * Math.sqrt(Math.random()));

  const theta = Math.random() * Math.PI * 2;

  treeParticles.push({
    x: Math.cos(theta) * r,
    y,
    z: Math.sin(theta) * r,
    color: greenPalette[i % greenPalette.length],
    size: 1.5 + Math.random() * 1.8,
    twinkleOffset: Math.random() * Math.PI * 2,
    buildOrder: 1 - t
  });
}

// ========================================
// 5. DÂY ĐÈN XOẮN ỐC
// ========================================

const spiralLights = [];

const turns = 6.5;
const spiralCount = 260;

const lightColors = [
  "#ff3b30",
  "#ffd60a",
  "#38bdf8",
  "#f472b6",
  "#fb923c",
  "#ffffff"
];

for (let i = 0; i < spiralCount; i++) {
  const u = i / spiralCount;

  const y = baseY + (1 - u) * treeHeight * 0.97;
  const radius = u * maxRadius + 6;
  const angle = u * Math.PI * 2 * turns;

  spiralLights.push({
    x: Math.cos(angle) * radius,
    y,
    z: Math.sin(angle) * radius,
    color: lightColors[i % lightColors.length],
    size: 2.4 + (i % 3) * 0.6,
    phase: i * 0.35,
    buildOrder: u
  });
}

// ========================================
// 6. QUẢ CHÂU GIÁNG SINH
// ========================================

const ornaments = [];

for (let i = 0; i < 95; i++) {
  const u = 0.12 + Math.random() * 0.84;

  const y = baseY + (1 - u) * treeHeight * 0.94;
  const r = u * maxRadius * 0.96;
  const theta = Math.random() * Math.PI * 2;

  ornaments.push({
    x: Math.cos(theta) * r,
    y,
    z: Math.sin(theta) * r,
    color: lightColors[i % lightColors.length],
    size: 3.6 + Math.random() * 2.2,
    phase: Math.random() * Math.PI * 2,
    buildOrder: u
  });
}

// ========================================
// 7. HỘP QUÀ GIÁNG SINH
// ========================================

function createGiftBox(
  cx, cz, w, h, d,
  color, ribbonColor, appearAt
) {
  const pts = [];
  const cy = baseY + h * 0.5 - 4;
  const step = 6;

  for (let x = -w / 2; x <= w / 2; x += step) {
    for (let y = -h / 2; y <= h / 2; y += step) {
      for (let z = -d / 2; z <= d / 2; z += step) {

        const onSurface =
          Math.abs(Math.abs(x) - w / 2) < step * 0.6 ||
          Math.abs(Math.abs(y) - h / 2) < step * 0.6 ||
          Math.abs(Math.abs(z) - d / 2) < step * 0.6;

        if (!onSurface) continue;

        const isRibbon =
          Math.abs(x) < step * 0.9 ||
          Math.abs(z) < step * 0.9 ||
          Math.abs(y) < step * 0.8;

        pts.push({
          x: cx + x,
          y: cy + y,
          z: cz + z,
          color: isRibbon ? ribbonColor : color,
          size: 2.3
        });
      }
    }
  }

  return { pts, appearAt };
}

const gifts = [
  createGiftBox(115, 70, 38, 34, 38, "#ef4444", "#fde047", 0.35),
  createGiftBox(-105, 85, 42, 32, 40, "#a855f7", "#facc15", 0.42),
  createGiftBox(35, 130, 36, 30, 36, "#f97316", "#fef08a", 0.48),
  createGiftBox(-125, -45, 34, 28, 34, "#ec4899", "#fde047", 0.54),
  createGiftBox(125, -60, 36, 32, 36, "#3b82f6", "#fde047", 0.60)
];

// ========================================
// 8. NGÔI SAO TRÊN ĐỈNH CÂY
// ========================================

function drawStar3D(topY, angle, scale, progress, time) {
  if (progress <= 0.01) return;

  const starScale =
    Math.min(1, progress) *
    (0.95 + 0.05 * Math.sin(time * 5));

  const spikes = 5;
  const outerR = 26 * starScale;
  const innerR = 11 * starScale;

  const vertices = [];

  for (let i = 0; i < spikes * 2; i++) {
    const r = i % 2 === 0 ? outerR : innerR;
    const a = (i * Math.PI) / spikes - Math.PI / 2;

    vertices.push(
      project(
        Math.cos(a) * r,
        topY + 18 + Math.sin(a) * r,
        0,
        angle,
        scale
      )
    );
  }

  ctx.save();
  ctx.beginPath();

  vertices.forEach((v, i) => {
    if (i === 0) ctx.moveTo(v.sx, v.sy);
    else ctx.lineTo(v.sx, v.sy);
  });

  ctx.closePath();

  const grad = ctx.createRadialGradient(
    vertices[0].sx,
    vertices[0].sy + 14 * scale,
    2,
    vertices[0].sx,
    vertices[0].sy + 14 * scale,
    36 * scale
  );

  grad.addColorStop(0, "#fffde7");
  grad.addColorStop(0.6, "#facc15");
  grad.addColorStop(1, "#eab308");

  ctx.fillStyle = grad;
  ctx.shadowColor = "#fde047";
  ctx.shadowBlur = 25;
  ctx.fill();

  ctx.restore();
}

// ========================================
// 9. PHÁO HOA MINI KHI CHẠM MÀN HÌNH
// ========================================

const fireworks = [];

const fireworkColors = [
  "#ff3b30",
  "#ffd60a",
  "#38bdf8",
  "#f472b6",
  "#a855f7",
  "#4ade80",
  "#ffffff",
  "#fb923c"
];

function createFirework(x, y) {

  const particleCount = 65;

  // Ánh sáng lóe ở tâm
  fireworks.push({
    type: "flash",
    x,
    y,
    radius: 3,
    alpha: 1
  });

  // Các hạt pháo hoa
  for (let i = 0; i < particleCount; i++) {

    const angle = Math.random() * Math.PI * 2;
    const speed = 1.5 + Math.random() * 5;

    fireworks.push({
      type: "particle",
      x,
      y,
      vx: Math.cos(angle) * speed,
      vy: Math.sin(angle) * speed,

      color: fireworkColors[
        Math.floor(Math.random() * fireworkColors.length)
      ],

      radius: 1.5 + Math.random() * 2.5,
      alpha: 1,
      life: 1,

      gravity: 0.035 + Math.random() * 0.035,
      friction: 0.985,
      trail: []
    });
  }
}

function updateAndDrawFireworks() {

  for (let i = fireworks.length - 1; i >= 0; i--) {

    const p = fireworks[i];

    if (p.type === "flash") {

      p.radius += 2.5;
      p.alpha -= 0.07;

      if (p.alpha <= 0) {
        fireworks.splice(i, 1);
        continue;
      }

      ctx.save();
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);

      ctx.fillStyle = `rgba(255,255,220,${p.alpha})`;
      ctx.shadowColor = "#ffffff";
      ctx.shadowBlur = 25;
      ctx.fill();
      ctx.restore();

      continue;
    }

    // Lưu vệt sáng
    p.trail.push({
      x: p.x,
      y: p.y
    });

    if (p.trail.length > 8) {
      p.trail.shift();
    }

    // Cập nhật chuyển động
    p.x += p.vx;
    p.y += p.vy;

    p.vx *= p.friction;
    p.vy *= p.friction;
    p.vy += p.gravity;

    p.life -= 0.014;
    p.alpha = Math.max(0, p.life);

    ctx.save();

    // Vẽ đuôi ánh sáng
    for (let j = 0; j < p.trail.length; j++) {

      const t = p.trail[j];

      ctx.beginPath();
      ctx.arc(
        t.x,
        t.y,
        p.radius * (j / p.trail.length),
        0,
        Math.PI * 2
      );

      ctx.globalAlpha =
        p.alpha * (j / p.trail.length) * 0.5;

      ctx.fillStyle = p.color;
      ctx.fill();
    }

    // Hạt sáng chính
    ctx.globalAlpha = p.alpha;

    ctx.beginPath();
    ctx.arc(p.x, p.y, p.radius, 0, Math.PI * 2);

    ctx.fillStyle = p.color;
    ctx.shadowColor = p.color;
    ctx.shadowBlur = 14;
    ctx.fill();

    ctx.restore();

    if (p.life <= 0) {
      fireworks.splice(i, 1);
    }
  }
}

// Nhận diện chạm màn hình và chuột
canvas.addEventListener("pointerdown", function(event) {

  const rect = canvas.getBoundingClientRect();

  const x = event.clientX - rect.left;
  const y = event.clientY - rect.top;

  createFirework(x, y);
});

// ========================================
// 10. CHỮ MERRY CHRISTMAS
// ========================================

function drawGreeting(time) {

  const pulse = 0.85 + 0.15 * Math.sin(time * 2);
  const isMobile = width < 600;

  const titleSize = isMobile
    ? Math.min(30, width * 0.075)
    : Math.min(48, width * 0.055);

  const subtitleSize = isMobile ? 12 : 17;

  ctx.save();
  ctx.textAlign = "center";
  ctx.textBaseline = "middle";

  // Tiêu đề
  ctx.font = `bold ${titleSize}px Georgia`;

  const titleGradient = ctx.createLinearGradient(
    width / 2 - 180, 0,
    width / 2 + 180, 0
  );

  titleGradient.addColorStop(0, "#fff1a8");
  titleGradient.addColorStop(0.3, "#ffffff");
  titleGradient.addColorStop(0.6, "#ffd700");
  titleGradient.addColorStop(1, "#fff5c2");

  ctx.globalAlpha = pulse;
  ctx.fillStyle = titleGradient;

  ctx.shadowColor = "#ffd700";
  ctx.shadowBlur = 22;

  ctx.fillText(
    "MERRY CHRISTMAS",
    width / 2,
    isMobile ? 43 : 52
  );

  // Đường trang trí
  ctx.shadowBlur = 8;
  ctx.strokeStyle = "rgba(255,215,0,0.65)";
  ctx.lineWidth = 1;

  const lineY = isMobile ? 67 : 83;
  const lineWidth = Math.min(width * 0.55, 350);

  ctx.beginPath();
  ctx.moveTo(width / 2 - lineWidth / 2, lineY);
  ctx.lineTo(width / 2 + lineWidth / 2, lineY);
  ctx.stroke();

  // Lời chúc
  ctx.globalAlpha = 0.9;
  ctx.font = `${subtitleSize}px Georgia`;
  ctx.fillStyle = "#fff8dc";
  ctx.shadowColor = "#facc15";
  ctx.shadowBlur = 12;

  ctx.fillText(
    "Chúc bạn một mùa Giáng Sinh an lành và hạnh phúc",
    width / 2,
    isMobile ? 88 : 111
  );

  ctx.restore();
}

// ========================================
// 11. DÒNG CHỮ HƯỚNG DẪN CHẠM MÀN HÌNH
// ========================================

function drawTouchMessage(time) {

  const alpha = 0.55 + 0.35 * Math.sin(time * 2.5);

  ctx.save();

  ctx.globalAlpha = alpha;
  ctx.textAlign = "center";
  ctx.font = width < 600
    ? "12px Georgia"
    : "15px Georgia";

  ctx.fillStyle = "#ffe9a6";
  ctx.shadowColor = "#ffd700";
  ctx.shadowBlur = 12;

  ctx.fillText(
    "✦ CHẠM VÀO MÀN HÌNH ĐỂ TẠO PHÁO HOA ✦",
    width / 2,
    height - 32
  );

  ctx.restore();
}

// ========================================
// 12. VÒNG LẶP HOẠT ẢNH CHÍNH
// ========================================

let startTime = null;

function render(now) {

  if (!startTime) startTime = now;

  const elapsed = (now - startTime) / 1000;

  // Cây mọc trong 4.8 giây
  const growProgress = Math.min(1, elapsed / 4.8);

  // Cây xoay liên tục
  const rotationAngle = elapsed * 0.72;

  const sceneScale = Math.min(width, height) / 680;

  // Nền đêm
  const bg = ctx.createLinearGradient(0, 0, 0, height);

  bg.addColorStop(0, "#020611");
  bg.addColorStop(0.5, "#06152a");
  bg.addColorStop(1, "#01040c");

  ctx.fillStyle = bg;
  ctx.fillRect(0, 0, width, height);

 // Tuyết rơi
updateAndDrawSnow();

// Ông già Noel cưỡi tuần lộc bay qua bầu trời
drawSantaSleigh(elapsed);

const renderList = [];

  // Vòng tròn dưới gốc
  if (growProgress > 0.15) {

    const ringAlpha = Math.min(
      1,
      (growProgress - 0.15) / 0.35
    );

    for (const d of baseDots) {

      const p = project(
        d.x, d.y, d.z,
        rotationAngle, sceneScale
      );

      renderList.push({
        depth: p.depth,
        draw: () => {

          ctx.beginPath();
          ctx.arc(
            p.sx, p.sy,
            Math.max(0.8, d.size * p.scale),
            0, Math.PI * 2
          );

          ctx.fillStyle =
            `rgba(220,225,235,${0.55 * ringAlpha})`;

          ctx.fill();
        }
      });
    }
  }

  // Hạt lá cây
  for (const pt of treeParticles) {

    if (growProgress < pt.buildOrder) continue;

    const p = project(
      pt.x, pt.y, pt.z,
      rotationAngle, sceneScale
    );

    const sparkle =
      0.78 + 0.22 * Math.sin(
        elapsed * 4 + pt.twinkleOffset
      );

    renderList.push({
      depth: p.depth,
      draw: () => {

        ctx.beginPath();
        ctx.arc(
          p.sx, p.sy,
          Math.max(0.9, pt.size * p.scale),
          0, Math.PI * 2
        );

        ctx.globalAlpha = sparkle;
        ctx.fillStyle = pt.color;
        ctx.fill();
        ctx.globalAlpha = 1;
      }
    });
  }

  // Dây đèn
  for (const l of spiralLights) {

    if (growProgress < l.buildOrder * 0.95) continue;

    const p = project(
      l.x, l.y, l.z,
      rotationAngle, sceneScale
    );

    const pulse =
      0.65 + 0.35 * Math.sin(elapsed * 6 + l.phase);

    renderList.push({
      depth: p.depth + 1,
      draw: () => {

        ctx.beginPath();
        ctx.arc(
          p.sx, p.sy,
          Math.max(1.2, l.size * p.scale),
          0, Math.PI * 2
        );

        ctx.fillStyle = l.color;
        ctx.globalAlpha = pulse;
        ctx.fill();
        ctx.globalAlpha = 1;
      }
    });
  }

  // Quả châu
  for (const o of ornaments) {

    if (growProgress < o.buildOrder * 0.95) continue;

    const p = project(
      o.x, o.y, o.z,
      rotationAngle, sceneScale
    );

    const pulse =
      0.8 + 0.2 * Math.sin(elapsed * 4 + o.phase);

    renderList.push({
      depth: p.depth + 1.5,
      draw: () => {

        ctx.beginPath();
        ctx.arc(
          p.sx, p.sy,
          Math.max(1.8, o.size * p.scale),
          0, Math.PI * 2
        );

        ctx.globalAlpha = pulse;
        ctx.fillStyle = o.color;
        ctx.fill();
        ctx.globalAlpha = 1;
      }
    });
  }

  // Hộp quà
  for (const g of gifts) {

    if (growProgress < g.appearAt) continue;

    for (const pt of g.pts) {

      const p = project(
        pt.x, pt.y, pt.z,
        rotationAngle, sceneScale
      );

      renderList.push({
        depth: p.depth,
        draw: () => {

          ctx.beginPath();
          ctx.arc(
            p.sx, p.sy,
            Math.max(1.1, pt.size * p.scale),
            0, Math.PI * 2
          );

          ctx.fillStyle = pt.color;
          ctx.fill();
        }
      });
    }
  }

  // Sắp xếp độ sâu 3D
  renderList.sort((a, b) => a.depth - b.depth);

  for (const item of renderList) {
    item.draw();
  }

  // Ngôi sao trên đỉnh
  const starProgress = Math.max(
    0,
    (growProgress - 0.25) / 0.45
  );

  drawStar3D(
    baseY + treeHeight,
    rotationAngle,
    sceneScale,
    starProgress,
    elapsed
  );

  // Pháo hoa vẽ phía trước cây
  updateAndDrawFireworks();

  // Chữ Giáng Sinh
  drawGreeting(elapsed);

  // Hướng dẫn tương tác
  drawTouchMessage(elapsed);

  requestAnimationFrame(render);
}

requestAnimationFrame(render);
  
// ========================================
// 11. ÔNG GIÀ NOEL VÀ ĐOÀN TUẦN LỘC
// ========================================

function drawReindeer(x, y, scale, time, isLeader = false) {
  ctx.save();
  ctx.translate(x, y);
  ctx.scale(scale, scale);

  const bounce = Math.sin(time * 9 + x * 0.03) * 2;

  ctx.translate(0, bounce);

  // Thân tuần lộc
  ctx.fillStyle = "#8b542e";
  ctx.beginPath();
  ctx.ellipse(0, 0, 23, 11, 0, 0, Math.PI * 2);
  ctx.fill();

  // Bụng
  ctx.fillStyle = "#d5a06b";
  ctx.beginPath();
  ctx.ellipse(2, 5, 13, 5, 0, 0, Math.PI * 2);
  ctx.fill();

  // Cổ
  ctx.save();
  ctx.translate(15, -9);
  ctx.rotate(-0.3);
  ctx.fillStyle = "#8b542e";
  ctx.beginPath();
  ctx.ellipse(0, 0, 7, 16, 0, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();

  // Đầu
  ctx.fillStyle = "#a66b3c";
  ctx.beginPath();
  ctx.ellipse(22, -21, 10, 8, -0.2, 0, Math.PI * 2);
  ctx.fill();

  // Mõm
  ctx.fillStyle = "#d6a078";
  ctx.beginPath();
  ctx.ellipse(30, -18, 6, 4, 0, 0, Math.PI * 2);
  ctx.fill();

  // Mũi đỏ của tuần lộc dẫn đầu
  if (isLeader) {
    ctx.save();
    ctx.shadowColor = "#ff2525";
    ctx.shadowBlur = 17;
    ctx.fillStyle = "#ff2525";
    ctx.beginPath();
    ctx.arc(35, -19, 3.5, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }

  // Mắt
  ctx.fillStyle = "#17100b";
  ctx.beginPath();
  ctx.arc(25, -24, 1.5, 0, Math.PI * 2);
  ctx.fill();

  // Tai
  ctx.fillStyle = "#8b542e";
  ctx.beginPath();
  ctx.ellipse(16, -28, 4, 7, -0.5, 0, Math.PI * 2);
  ctx.fill();

  // Sừng tuần lộc
  ctx.strokeStyle = "#d8c39a";
  ctx.lineWidth = 2.5;
  ctx.lineCap = "round";

  ctx.beginPath();
  ctx.moveTo(19, -28);
  ctx.lineTo(14, -39);
  ctx.lineTo(8, -44);
  ctx.moveTo(14, -39);
  ctx.lineTo(16, -48);
  ctx.moveTo(14, -39);
  ctx.lineTo(7, -37);

  ctx.moveTo(23, -29);
  ctx.lineTo(28, -39);
  ctx.lineTo(34, -44);
  ctx.moveTo(28, -39);
  ctx.lineTo(27, -48);
  ctx.stroke();

  // Chân chuyển động
  ctx.strokeStyle = "#5c351f";
  ctx.lineWidth = 3;
  ctx.lineCap = "round";

  const legMove = Math.sin(time * 10 + x) * 5;

  for (let i = 0; i < 4; i++) {
    const lx = -14 + i * 10;
    const move = i % 2 === 0 ? legMove : -legMove;

    ctx.beginPath();
    ctx.moveTo(lx, 6);
    ctx.lineTo(lx + move, 19);
    ctx.lineTo(lx + move + 2, 21);
    ctx.stroke();
  }

  // Đuôi
  ctx.beginPath();
  ctx.moveTo(-21, -1);
  ctx.lineTo(-29, -8);
  ctx.stroke();

  ctx.restore();
}

function drawSantaSleigh(time) {

  // Tốc độ bay
  const totalWidth = width + 700;
  const travel = (time * 75) % totalWidth;

  // Bay từ trái sang phải
  const flightX = travel - 350;

  // Chuyển động lên xuống
  const flightY =
    Math.max(145, height * 0.30) +
    Math.sin(time * 1.5) * 7;

  // Tỷ lệ phù hợp điện thoại và máy tính
  const s = Math.max(0.55, Math.min(0.85, width / 900));

  ctx.save();

  ctx.translate(flightX, flightY);
  ctx.scale(s, s);

  // Ánh sáng huyền ảo quanh đoàn xe
  ctx.save();
  ctx.shadowColor = "#ffe8a0";
  ctx.shadowBlur = 18;

  // Ba chú tuần lộc
  drawReindeer(95, 0, 0.9, time);
  drawReindeer(165, 0, 0.9, time);
  drawReindeer(235, 0, 0.9, time, true);

  ctx.restore();

  // Dây cương nối tuần lộc
  ctx.save();
  ctx.strokeStyle = "#e7c58b";
  ctx.lineWidth = 1.5;

  ctx.beginPath();
  ctx.moveTo(-65, -3);
  ctx.lineTo(95, -3);
  ctx.lineTo(165, -3);
  ctx.lineTo(235, -3);
  ctx.stroke();

  ctx.restore();

  // Xe trượt tuyết
  ctx.save();

  ctx.shadowColor = "#ffd700";
  ctx.shadowBlur = 12;

  // Thân xe
  ctx.fillStyle = "#b91c1c";

  ctx.beginPath();
  ctx.moveTo(-100, -13);
  ctx.quadraticCurveTo(-78, 5, -30, 5);
  ctx.lineTo(-5, -9);
  ctx.lineTo(-14, 7);
  ctx.quadraticCurveTo(-70, 24, -105, -3);
  ctx.closePath();
  ctx.fill();

  // Viền vàng
  ctx.strokeStyle = "#ffd700";
  ctx.lineWidth = 3;
  ctx.stroke();

  // Thanh trượt
  ctx.beginPath();
  ctx.moveTo(-112, 10);
  ctx.quadraticCurveTo(-55, 35, 2, 12);
  ctx.quadraticCurveTo(12, 8, 0, 5);
  ctx.strokeStyle = "#facc15";
  ctx.lineWidth = 4;
  ctx.stroke();

  ctx.restore();

  // Ghế ông già Noel
  ctx.fillStyle = "#7f1d1d";
  ctx.fillRect(-72, -22, 15, 20);

  // Thân ông già Noel
  ctx.fillStyle = "#c1121f";
  ctx.beginPath();
  ctx.ellipse(-57, -25, 16, 19, -0.2, 0, Math.PI * 2);
  ctx.fill();

  // Viền áo trắng
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(-70, -14, 26, 4);

  // Đầu
  ctx.fillStyle = "#f1c6a5";
  ctx.beginPath();
  ctx.arc(-52, -51, 11, 0, Math.PI * 2);
  ctx.fill();

  // Râu trắng
  ctx.fillStyle = "#ffffff";
  ctx.beginPath();
  ctx.moveTo(-62, -48);
  ctx.quadraticCurveTo(-53, -33, -42, -48);
  ctx.quadraticCurveTo(-43, -59, -62, -48);
  ctx.fill();

  // Mũ Noel
  ctx.fillStyle = "#dc2626";
  ctx.beginPath();
  ctx.moveTo(-63, -57);
  ctx.lineTo(-48, -76);
  ctx.lineTo(-40, -55);
  ctx.closePath();
  ctx.fill();

  // Viền mũ
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(-65, -58, 26, 5);

  // Chóp mũ
  ctx.beginPath();
  ctx.arc(-48, -76, 4, 0, Math.PI * 2);
  ctx.fill();

  // Mắt
  ctx.fillStyle = "#222222";
  ctx.beginPath();
  ctx.arc(-56, -53, 1.3, 0, Math.PI * 2);
  ctx.fill();

  // Túi quà phía sau xe
  ctx.fillStyle = "#8b4513";
  ctx.beginPath();
  ctx.ellipse(-91, -27, 13, 17, -0.3, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = "#facc15";
  ctx.fillRect(-94, -43, 6, 28);
  ctx.fillRect(-104, -31, 25, 5);

  // Nơ túi quà
  ctx.beginPath();
  ctx.arc(-91, -43, 5, 0, Math.PI * 2);
  ctx.fillStyle = "#ffd700";
  ctx.fill();

  ctx.restore();
}


</script>
</body>
</html>
