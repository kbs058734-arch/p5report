// === 전역 상태 ===
let scatterSquares = [];   // 겹치는 색 사각형들
let outlineCircles = [];   // 테두리 원들
let pastelCircles = [];    // 중앙 파스텔 원들
let triAnglesBase = [15, 55, 110, 165, 210, 260, 315];

function setup() {
  createCanvas(600, 400);       // 과제 요구 : 600 x 400
  frameRate(30);                // 10초 → 300프레임 기준
  pixelDensity(1);

  initShapes();                 // 과제1과 비슷한 배치로 초기화
}

function draw() {
  // 시간값 (frameCount 기반) – 1초 ≒ 30프레임
  let t = frameCount / 30.0;
  let tMillis = millis() / 1000.0;

  background("#eeeeee");

  // ================= 상·하단 색 막대 (색상 천천히 변화) =================
  drawColorBars(t);

  // ================= 타원형 링 (숨쉬는 느낌) =================
  drawRings(t);

  // ================= 흩어진 사각형들(회전+색변화+크기변화+약간의 이동) =================
  drawScatterSquares(t);

  // ================= 외곽선 원들(살짝 크기 변화 & 회전) =================
  drawOutlineCircles(t);

  // ================= 중앙 주변 파스텔 원들(알파/크기 펄스) =================
  drawPastelCircles(tMillis);

  // ================= 바깥 링 위의 삼각형(조금씩 왕복) =================
  drawRingTriangles(t);

  // ================= 중앙 눈(동공 크기 변화 + 주변 사각형 회전/색변화) =================
  drawCenterEye(t);

  // ================= 하단 기호(살짝 위아래로 튕김) =================
  drawBottomGlyph(t);
}

// ----------------------------------------------------
// 초기 도형 배치 (과제1 구도 유지용)
// ----------------------------------------------------
function initShapes() {
  randomSeed(7);  // 항상 같은 배치

  // 사각형들(과제1에서 18개 정도 사용)
  for (let i = 0; i < 18; i++) {
    let sq = {};
    sq.x = random(width * 0.08, width * 0.92);
    sq.y = random(height * 0.18, height * 0.82);
    sq.size = random(40, 110);
    sq.angle0 = random(-PI, PI);
    sq.orbitR = random(5, 20);            // 살짝 도는 반경
    sq.orbitPhase = random(TWO_PI);
    sq.spinSpeed = random(-0.8, 0.8);     // 회전 속도
    sq.pulsePhase = random(TWO_PI);
    sq.hue = random(360);                 // 기본 색상(H)
    sq.alpha = 130;
    scatterSquares.push(sq);
  }

  // 테두리 원들
  for (let i = 0; i < 12; i++) {
    let c = {};
    c.x = random(width * 0.18, width * 0.82);
    c.y = random(height * 0.28, height * 0.78);
    c.rx = random(40, 95);
    c.ry = random(40, 95);
    c.weight = random(2, 4);
    c.hue = random(360);
    c.rotSpeed = random(-0.4, 0.4);
    outlineCircles.push(c);
  }

  // 중앙 파스텔 원들
  for (let i = 0; i < 9; i++) {
    let p = {};
    p.x = width * 0.5 + random(-70, 70);
    p.y = height * 0.5 + random(-45, 45);
    p.baseSize = random(26, 40);
    p.pulseAmp = random(4, 10);
    p.phase = random(TWO_PI);
    pastelCircles.push(p);
  }
}

// ----------------------------------------------------
// 상·하단 색 막대 : colorMode + lerpColor로 색 움직임
// ----------------------------------------------------
function drawColorBars(t) {
  const barH = 40;
  const baseHues = [0, 120, 240, 60, 300, 180];
  const segW = width / baseHues.length;

  colorMode(HSB, 360, 100, 100, 255);
  noStroke();

  for (let i = 0; i < baseHues.length; i++) {
    // 기본 색상에서 좌우로 천천히 이동
    let h1 = (baseHues[i] + 20 * sin(t * 0.4 + i)) % 360;
    let h2 = (baseHues[(i + 1) % baseHues.length] + 20 * cos(t * 0.5 + i)) % 360;
    let c1 = color(h1, 100, 100, 255);
    let c2 = color(h2, 100, 100, 255);
    let mix = (sin(t * 0.6 + i) + 1) / 2;   // 0~1
    let c = lerpColor(c1, c2, mix);

    fill(c);
    rect(i * segW, 0, segW, barH);
    rect(i * segW, height - barH, segW, barH);
  }

  colorMode(RGB, 255);  // 다른 도형은 다시 RGB로
}

// ----------------------------------------------------
// 타원형 링 : 살짝 두께/색상 변화 (숨쉬는 느낌)
// ----------------------------------------------------
function drawRings(t) {
  push();
  translate(width * 0.5, height * 0.5 + 5);

  // 바깥 굵은 링
  noFill();
  let wOuter = 22 + 3 * sin(t * 0.7);
  stroke(30);
  strokeWeight(wOuter);
  ellipse(0, 0, width * 0.82, height * 0.55);

  // 중간 링
  let wMid = 10 + 2 * sin(t * 0.8 + 1.0);
  stroke(80, 180);
  strokeWeight(wMid);
  ellipse(0, 0, width * 0.62, height * 0.42);

  // 안쪽 링
  let wInner = 7 + 1.5 * sin(t * 0.9 + 2.0);
  stroke(110, 180);
  strokeWeight(wInner);
  ellipse(0, 0, width * 0.46, height * 0.30);

  pop();
}

// ----------------------------------------------------
// 사각형들 : 위치·각도·크기·색상 변화
// ----------------------------------------------------
function drawScatterSquares(t) {
  colorMode(HSB, 360, 100, 100, 255);

  for (let i = 0; i < scatterSquares.length; i++) {
    let sq = scatterSquares[i];

    push();
    // 원 궤도처럼 살짝 이동
    let ox = cos(t * 0.4 + sq.orbitPhase) * sq.orbitR;
    let oy = sin(t * 0.4 + sq.orbitPhase) * sq.orbitR;
    translate(sq.x + ox, sq.y + oy);

    // 회전
    rotate(sq.angle0 + sq.spinSpeed * t);

    // 크기 펄스
    let sizePulse = 0.8 + 0.25 * sin(t * 0.9 + sq.pulsePhase);
    let s = sq.size * sizePulse;

    // 색상 시간 변화
    let h = (sq.hue + 60 * sin(t * 0.5 + i)) % 360;
    let c = color(h, 80, 100, sq.alpha);
    fill(c);
    noStroke();
    rectMode(CENTER);
    rect(0, 0, s, s);
    pop();
  }

  colorMode(RGB, 255);
}

// ----------------------------------------------------
// 외곽선 원들 : 회전 + 크기 펄스
// ----------------------------------------------------
function drawOutlineCircles(t) {
  colorMode(HSB, 360, 100, 100, 255);

  for (let i = 0; i < outlineCircles.length; i++) {
    let c = outlineCircles[i];

    push();
    translate(c.x, c.y);
    rotate(c.rotSpeed * t);

    let pulse = 1.0 + 0.15 * sin(t * 0.7 + i);
    let rx = c.rx * pulse;
    let ry = c.ry * pulse;

    noFill();
    strokeWeight(c.weight);
    let h = (c.hue + 80 * sin(t * 0.3 + i)) % 360;
    stroke(h, 90, 100, 230);
    ellipse(0, 0, rx, ry);
    pop();
  }

  colorMode(RGB, 255);
}

// ----------------------------------------------------
// 중앙 파스텔 원들 : 알파 + 크기 펄스 (millis 사용)
// ----------------------------------------------------
function drawPastelCircles(tMillis) {
  noStroke();
  for (let i = 0; i < pastelCircles.length; i++) {
    let p = pastelCircles[i];
    let pulse = 1.0 + 0.3 * sin(2.0 * tMillis + p.phase);
    let sz = p.baseSize * pulse;
    let alpha = 90 + 80 * (0.5 + 0.5 * sin(1.5 * tMillis + p.phase));

    fill(255, 150, 200, alpha);
    circle(p.x, p.y, sz);
  }
}

// ----------------------------------------------------
// 링 위 삼각형들 : 각도가 살짝살짝 왕복
// ----------------------------------------------------
function drawRingTriangles(t) {
  for (let i = 0; i < triAnglesBase.length; i++) {
    let baseDeg = triAnglesBase[i];
    // -8도 ~ +8도 범위에서 왕복
    let offset = 8 * sin(t * 0.6 + i);
    placeEllipseTriangle(baseDeg + offset);
  }
}

function placeEllipseTriangle(deg) {
  const a = 0.41 * width;    // semi-major
  const b = 0.275 * height;  // semi-minor
  const ang = radians(deg);
  const cx = width * 0.5;
  const cy = height * 0.5 + 5;

  // 타원 위 위치
  const ex = cx + a * cos(ang);
  const ey = cy + b * sin(ang);

  // 접선 방향
  const tx = -a * sin(ang);
  const ty =  b * cos(ang);
  const theta = atan2(ty, tx);

  push();
  translate(ex, ey);
  rotate(theta);
  noStroke();
  fill(255, 255, 0, 170);
  const w = 24, h = 20;
  triangle(-w * 0.5, -h * 0.5,
           -w * 0.5,  h * 0.5,
            w * 0.6,  0);
  pop();
}

// ----------------------------------------------------
// 중앙 눈 + 주변 사각형들 (회전 + 색 변화 + 동공 펄스)
// ----------------------------------------------------
function drawCenterEye(t) {
  const eyeX = width * 0.5;
  const eyeY = height * 0.5;

  // 흰자
  stroke(0);
  strokeWeight(4);
  fill(255);
  circle(eyeX, eyeY, 90);

  // 동공(크기 펄스)
  noStroke();
  fill(0);
  let pupilR = 15 + 4 * sin(t * 2.5);
  circle(eyeX, eyeY, pupilR * 2);

  // 주변 겹치는 색 사각형(원래 그림의 노랑/파랑/초록)
  push();
  translate(eyeX, eyeY);
  rectMode(CENTER);

  // rotation/색 변화용 시간
  let rot1 = radians(-18) + 0.1 * sin(t * 0.8);
  let rot2 = radians(12) + 0.12 * sin(t * 0.7 + 1.0);
  let rot3 = radians(44) + 0.14 * sin(t * 0.6 + 2.0);

  colorMode(HSB, 360, 100, 100, 255);

  // 노란 사각형
  push();
  rotate(rot1);
  fill(60 + 20 * sin(t * 0.6), 100, 100, 150);
  rect(-6, 8, 110, 48);
  pop();

  // 민트색 사각형
  push();
  rotate(rot2);
  fill(180 + 20 * sin(t * 0.7 + 1.0), 80, 100, 150);
  rect(40, 25, 100, 60);
  pop();

  // 파란 사각형
  push();
  rotate(rot3);
  fill(230 + 20 * sin(t * 0.9 + 2.0), 90, 90, 170);
  rect(105, 75, 85, 70);
  pop();

  pop();
  colorMode(RGB, 255);
}

// ----------------------------------------------------
// 하단 기호 : 약간 위·아래로 움직이게
// ----------------------------------------------------
function drawBottomGlyph(t) {
  const cx = width * 0.5;
  const baseY = height - 18;
  const yOffset = 3 * sin(t * 1.5);    // 위아래 움직임
  const y = baseY + yOffset;

  stroke(0);
  strokeWeight(3);
  noFill();

  // U 모양 손잡이
  arc(cx, y - 4, 20, 16, PI, TWO_PI);

  // 수직으로 쌓인 짧은 선들
  strokeWeight(2.5);
  for (let i = 0; i < 5; i++) {
    line(cx - 5, y - (i * 4), cx + 5, y - (i * 4));
  }
}

// ----------------------------------------------------
// 키 입력 : S 눌러서 10초 GIF 저장
// ----------------------------------------------------
function keyPressed() {
  if (key === 's' || key === 'S') {
    // 10초 길이 GIF 저장 (수업에서 제공한 saveGif 사용)
    saveGif('abstract_assignment2', 10);
  }
}