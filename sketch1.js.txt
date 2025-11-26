// 600 x 400, 원본(1152x768)과 같은 구성으로 축소 버전
function setup() {
  createCanvas(600, 400);   // 요청한 크기
  pixelDensity(1);
  noLoop();
}

function draw() {
  // 원본과 같은 배치가 나오도록 시드 고정
  randomSeed(7);

  background("#eeeeee");

  // === 스케일 계수 (원본 높이 768 기준) ===
  const sc = height / 768.0;

  // ===== 상단·하단 색 막대 =====
  const barH = 70 * sc; // 70px 을 비율로 축소
  const cols = ["#ff0000", "#00ff00", "#0000ff", "#ffff00", "#ff00ff", "#00ffff"];
  const segW = width / cols.length;

  noStroke();
  for (let i = 0; i < cols.length; i++) {
    fill(cols[i]);
    rect(i * segW, 0, segW, barH);
    rect(i * segW, height - barH, segW, barH);
  }

  // ===== 타원형 링들 =====
  push();
  translate(width * 0.5, height * 0.5 + 10 * sc);

  // 바깥 굵은 링 (검정)
  noFill();
  stroke(30);
  strokeWeight(38 * sc);
  ellipse(0, 0, width * 0.82, height * 0.55);

  // 중간 링 (짙은 회색)
  stroke(80, 180);
  strokeWeight(18 * sc);
  ellipse(0, 0, width * 0.62, height * 0.42);

  // 안쪽 링 (연한 회색)
  stroke(110, 180);
  strokeWeight(12 * sc);
  ellipse(0, 0, width * 0.46, height * 0.30);
  pop();

  // ===== 반투명 사각형들 =====
  for (let i = 0; i < 18; i++) {
    push();
    translate(
      random(width * 0.08, width * 0.92),
      random(height * 0.18, height * 0.82)
    );
    rotate(random(-PI, PI));
    const s = random(70 * sc, 170 * sc);
    fill(color(random(255), random(255), random(255), 130));
    noStroke();
    rectMode(CENTER);
    rect(0, 0, s, s);
    pop();
  }

  // ===== 외곽선 원들 =====
  for (let i = 0; i < 12; i++) {
    push();
    translate(
      random(width * 0.18, width * 0.82),
      random(height * 0.28, height * 0.78)
    );
    noFill();
    strokeWeight(random(3 * sc, 6 * sc));
    stroke(color(random(255), random(255), random(255), 220));
    ellipse(0, 0, random(80 * sc, 170 * sc), random(80 * sc, 170 * sc));
    pop();
  }

  // ===== 중심 주변의 파스텔 원들 =====
  for (let i = 0; i < 9; i++) {
    push();
    translate(
      width * 0.5 + random(-140 * sc, 140 * sc),
      height * 0.5 + random(-90 * sc, 90 * sc)
    );
    noStroke();
    fill(255, 150, 200, 110);
    circle(0, 0, random(48 * sc, 72 * sc));
    pop();
  }

  // 얇은 포인트 원들 (붉은/파란 원)
  drawThinCircle(width * 0.74, height * 0.47, 70 * sc, "#ff4a4a");
  drawThinCircle(width * 0.79, height * 0.64, 95 * sc, "#ff4a4a");
  drawThinCircle(width * 0.83, height * 0.54, 55 * sc, "#4a56ff");

  // ===== 바깥 링 위의 삼각형들 =====
  const triAngles = [15, 55, 110, 165, 210, 260, 315]; // 원주상의 위치(도 단위)
  for (let ang of triAngles) placeEllipseTriangle(ang, sc);

  // ===== 중앙 눈 =====
  const eyeX = width * 0.5;
  const eyeY = height * 0.5;
  stroke(0);
  strokeWeight(6 * sc);
  fill(255);
  circle(eyeX, eyeY, 160 * sc); // 흰자
  noStroke();
  fill(0);
  circle(eyeX, eyeY, 54 * sc);  // 동공

  // ===== 하단 중앙 기호 =====
  drawBottomGlyph(sc);

  // ===== 중앙 부근 색 사각형 레이어 =====
  push();
  translate(eyeX, eyeY);
  rotate(radians(-18));
  noStroke();
  rectMode(CENTER);
  fill(255, 255, 0, 150);
  rect(-10 * sc, 10 * sc, 210 * sc, 90 * sc);

  rotate(radians(30));
  fill(0, 170, 255, 140);
  rect(80 * sc, 40 * sc, 190 * sc, 120 * sc);

  rotate(radians(32));
  fill(90, 90, 255, 170);
  rect(220 * sc, 140 * sc, 160 * sc, 140 * sc);
  pop();
}

// ---- 헬퍼 함수들 ----
function drawThinCircle(x, y, d, c) {
  noFill();
  stroke(c);
  strokeWeight(6 * (height / 768.0));
  ellipse(x, y, d, d);
}

function placeEllipseTriangle(deg, sc) {
  // 바깥 타원 반지름 : setup에서 사용한 비율과 맞춰야 함
  const a = 0.41 * width;   // semi-major
  const b = 0.275 * height; // semi-minor
  const ang = radians(deg);
  const cx = width * 0.5;
  const cy = height * 0.5 + 10 * sc;

  // 타원 위 점
  const ex = cx + a * cos(ang);
  const ey = cy + b * sin(ang);

  // 타원 접선 방향 벡터
  const tx = -a * sin(ang);
  const ty =  b * cos(ang);
  const theta = atan2(ty, tx);

  push();
  translate(ex, ey);
  rotate(theta);
  noStroke();
  fill(255, 255, 0, 170);
  const w = 44 * sc, h = 36 * sc;
  triangle(
    -w * 0.5, -h * 0.5,
    -w * 0.5,  h * 0.5,
     w * 0.6,  0
  );
  pop();
}

function drawBottomGlyph(sc) {
  const cx = width * 0.5;
  const y  = height - 28 * sc;
  stroke(0);
  strokeWeight(6 * sc);
  noFill();

  // U 모양 손잡이
  arc(cx, y - 6 * sc, 38 * sc, 30 * sc, PI, TWO_PI);

  // 수직으로 겹친 짧은 선들
  strokeWeight(5 * sc);
  for (let i = 0; i < 5; i++) {
    line(cx - 9 * sc, y - (i * 7 * sc), cx + 9 * sc, y - (i * 7 * sc));
  }
}
