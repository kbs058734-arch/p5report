// 캐리커처 — 눈썹까지 내려오는 머리 + 안경
// 캔버스: 600 x 400 (제출 규격)
// 사용법: p5.js 에디터에서 실행 후 's' 키를 누르면 PNG 저장

function setup() {
  createCanvas(600, 400);
  noLoop();
}

function draw() {
  background('#F2F6FF'); // 은은한 배경

  // --- 팔레트(원하면 바꿔도 됨) ---
  const skin = color(242, 208, 177);
  const hair = color(35, 30, 28);
  const lip  = color(180, 70, 80);
  const brow = hair;
  const glassFrame = color(30, 30, 30);
  const shirt = color(60, 120, 200);

  // 기준 자리잡기
  translate(width * 0.5, height * 0.52);

  // 0) 어깨/상의
  noStroke();
  fill(shirt);
  // 둥근 사각형으로 상체
  rectMode(CENTER);
  rect(0, 120, 260, 140, 30);
  // 목
  fill(skin);
  rect(0, 60, 60, 40, 10);

  // 1) 얼굴(타원)
  fill(skin);
  stroke(0, 30);
  strokeWeight(1);
  ellipse(0, 0, 210, 260);

  // 2) 머리 (눈썹까지 내려오는 앞머리)
  // 상단 헤어 캡
  noStroke();
  fill(hair);
  arc(0, -60, 220, 200, PI, 0, CHORD);
  // 양 옆 사이드 헤어(약간 부풀림)
  ellipse(-95, -10, 40, 140);
  ellipse(95, -10, 40, 140);

  // 앞머리: 눈썹 y 위치까지 내려오도록 덮기
  // 눈썹 y 대략 -22 부근, 머리카락 하단을 -20 근처로
  beginShape();
  fill(hair);
  vertex(-105, -60);
  bezierVertex(-80, -120, 80, -120, 105, -60);
  // 이 아래로 눈썹까지 자연스럽게 떨어지게 곡면
  bezierVertex(60, -22, 30, -18, 0, -20);
  bezierVertex(-30, -18, -60, -22, -105, -60);
  endShape(CLOSE);

  // 3) 귀
  fill(skin);
  stroke(0, 30);
  strokeWeight(1);
  ellipse(-105, -5, 26, 36);
  ellipse(105, -5, 26, 36);

  // 4) 눈썹 (굵은 아치, 앞머리 바로 아래)
  stroke(brow);
  strokeWeight(6);
  noFill();
  // 좌우 눈썹
  arc(-42, -22, 48, 18, PI, TWO_PI);
  arc( 42, -22, 48, 18, PI, TWO_PI);

  // 5) 안경 (사각 프레임)
  stroke(glassFrame);
  strokeWeight(3);
  noFill();
  // 좌우 렌즈
  rectMode(CENTER);
  rect(-42, 0, 68, 44, 8); // 왼쪽 렌즈
  rect( 42, 0, 68, 44, 8); // 오른쪽 렌즈
  // 브릿지
  line(-8, 0, 8, 0);
  // 다리(템플)
  line(-76, -2, -95, -6);
  line( 76, -2,  95, -6);

  // 6) 눈 (동공+하이라이트)
  noStroke();
  fill(255);
  ellipse(-42, 0, 46, 26);
  ellipse( 42, 0, 46, 26);

  fill(40, 60, 120); // 눈동자 색
  ellipse(-42, 0, 16, 16);
  ellipse( 42, 0, 16, 16);

  fill(255, 255, 255, 220); // 하이라이트
  ellipse(-38, -3, 6, 6);
  ellipse( 46, -3, 6, 6);

  // 7) 코 (간단한 선+그림자)
  stroke(120, 80);
  strokeWeight(2);
  noFill();
  line(0, -8, 0, 22);
  arc(0, 22, 24, 12, 0.1*PI, 0.9*PI);

  // 8) 입 (미소)
  stroke(lip);
  strokeWeight(3);
  noFill();
  arc(0, 52, 56, 26, 0.1*PI, 0.9*PI);
  // 아랫입술 살짝 컬러
  noStroke();
  fill(red(lip), green(lip), blue(lip), 40);
  arc(0, 56, 50, 18, 0, PI);

  // 9) 잔머리(디테일) – 기본 도형/선 활용
  stroke(hair);
  strokeWeight(2);
  line(-70, -70, -80, -90);
  line( -5, -78, -10, -96);
  line( 60, -66,  70, -86);

  // 10) 간단한 배경 포인트(원)
  noStroke();
  fill(0, 0, 0, 8);
  for (let i = 0; i < 30; i++) {
    const x = random(-300, 300);
    const y = random(-200, 200);
    const r = random(2, 6);
    ellipse(x, y, r, r);
  }
}

// PNG 저장(제출용)
function keyPressed() {
  if (key === 's' || key === 'S') {
    saveCanvas('caricature_600x400', 'png');
  }
}
