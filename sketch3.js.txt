// 인터랙티브 캐리커처 (HUD 비표시 버전)
// 캔버스: 600 x 400
// 조작: C, ↑/↓, B, H, W, S, G / 마우스 이동+클릭

let themeIdx = 0;
let smile = 0.55;
let bobbing = true;
let fringeDeep = 1;
let winkL = false;
let blinkT = 0;
let recording = false;
let demoPlaying = false;
let demoStartFrame = 0;

const SHOW_HUD = false;

function setup() {
  pixelDensity(1);
  frameRate(30);
  createCanvas(600, 400);
}

function draw() {
  const palettes = [
    { bg:'#F2F6FF', skin: color(242,208,177), hair: color(35,30,28), lip: color(180,70,80), brow: color(35,30,28), glass: color(30,30,30), shirt: color(60,120,200) },
    { bg:'#F5F5F5', skin: color(230,210,200), hair: color(20), lip: color(120,40,50), brow: color(20), glass: color(30), shirt: color(70) },
    { bg:'#FFF7F0', skin: color(245,214,185), hair: color(45,25,20), lip: color(190,80,70), brow: color(45,25,20), glass: color(40,30,30), shirt: color(200,90,70) }
  ];
  const P = palettes[themeIdx % palettes.length];
  background(P.bg);
  noStroke();

  if (demoPlaying) {
    const t = frameCount - demoStartFrame;
    if (t === 1) { bobbing = true; winkL = false; fringeDeep = 1.0; themeIdx = 0; smile = 0.55; }
    if (t === 90) fringeDeep = 0.85;
    if (t === 150) themeIdx = 2;
    if (t === 210) winkL = true;
    if (t === 230) winkL = false;
    if (t >= 240) smile = map(t, 240, 300, 0.35, 1.05);
    if (t >= 300) demoPlaying = false;
  }

  push();
  translate(width * 0.5, height * 0.52);
  const t = frameCount / 30.0;
  const headY = bobbing ? sin(t * TWO_PI * 0.5) * 4 : 0;
  const headTilt = bobbing ? sin(t * TWO_PI * 0.25) * radians(2.0) : 0;
  translate(0, headY);
  rotate(headTilt);

  fill(P.shirt);
  rectMode(CENTER);
  rect(0, 120, 260, 140, 30);
  fill(P.skin);
  rect(0, 60, 60, 40, 10);

  fill(P.skin);
  stroke(0, 30);
  strokeWeight(1);
  ellipse(0, 0, 210, 260);

  fill(P.skin);
  stroke(0, 30);
  strokeWeight(1);
  ellipse(-105, -5, 26, 36);
  ellipse(105, -5, 26, 36);

  noStroke();
  fill(P.hair);
  arc(0, -60, 220, 200, PI, 0, CHORD);
  ellipse(-95, -10, 40, 140);
  ellipse(95, -10, 40, 140);

  beginShape();
  fill(P.hair);
  vertex(-105, -60);
  bezierVertex(-80, -120, 80, -120, 105, -60);
  const fringeY = -20 * fringeDeep;
  bezierVertex(60, fringeY, 30, fringeY + 4, 0, fringeY);
  bezierVertex(-30, fringeY + 4, -60, fringeY, -105, -60);
  endShape(CLOSE);

  const browLift = map(constrain(mouseY, 0, height), 0, height, -6, 6);
  stroke(P.brow);
  strokeWeight(6);
  noFill();
  arc(-42, -22 + browLift, 48, 18, PI, TWO_PI);
  arc(42, -22 + browLift, 48, 18, PI, TWO_PI);

  const wobble = map(mouseX - width/2, -width/2, width/2, -2, 2);
  stroke(P.glass);
  strokeWeight(3);
  noFill();
  rectMode(CENTER);
  push();
  translate(0, wobble * 0.3);
  rect(-42, 0, 68, 44, 8);
  rect(42, 0, 68, 44, 8);
  line(-8, 0, 8, 0);
  line(-76, -2, -95, -6);
  line(76, -2, 95, -6);
  pop();

  const eyeW = 46, eyeH = 26, pupilR = 8;
  const eyeLX = -42, eyeRX = 42, eyeY = 0;
  if (blinkT > 0) blinkT--;
  const blinkScale = map(blinkT, 0, 6, 1, 0.1, true);
  noStroke();
  fill(255);
  const leftEyeScale = blinkScale * (winkL ? 0.15 : 1);
  const rightEyeScale = blinkScale;
  ellipse(eyeLX, eyeY, eyeW, eyeH * leftEyeScale);
  ellipse(eyeRX, eyeY, eyeW, eyeH * rightEyeScale);

  const trackPupil = (cx, cy, sclY) => {
    const mx = (mouseX - width / 2);
    const my = (mouseY - height * 0.52 - headY);
    const ang = atan2(my - cy, mx - cx);
    const rad = 10;
    return [cx + cos(ang) * rad, cy + sin(ang) * rad * sclY];
  };

  fill(40, 60, 120);
  let [plx, ply] = trackPupil(eyeLX, eyeY, leftEyeScale);
  let [prx, pry] = trackPupil(eyeRX, eyeY, rightEyeScale);
  if (leftEyeScale > 0.25) ellipse(plx, ply, pupilR*2, pupilR*2);
  if (rightEyeScale > 0.25) ellipse(prx, pry, pupilR*2, pupilR*2);

  fill(255, 255, 255, 220);
  if (leftEyeScale > 0.25) ellipse(plx + 4, ply - 3, 6, 6);
  if (rightEyeScale > 0.25) ellipse(prx + 4, pry - 3, 6, 6);

  stroke(120, 80);
  strokeWeight(2);
  noFill();
  line(0, -8, 0, 22);
  arc(0, 22, 24, 12, 0.1*PI, 0.9*PI);

  const mouthY = 52;
  stroke(P.lip);
  strokeWeight(3);
  noFill();
  const mouthW = 56, mouthH = 26 * smile;
  arc(0, mouthY, mouthW, mouthH, 0.1*PI, 0.9*PI);
  noStroke();
  fill(red(P.lip), green(P.lip), blue(P.lip), 40);
  arc(0, mouthY + 4, mouthW - 6, (mouthH * 0.7), 0, PI);

  stroke(P.hair);
  strokeWeight(2);
  line(-70, -70, -80, -90);
  line(-5, -78, -10, -96);
  line(60, -66, 70, -86);

  pop();
}

function mousePressed() {
  blinkT = 6;
}

function keyPressed() {
  if (key === 'c' || key === 'C') {
    themeIdx = (themeIdx + 1) % 3;
  } else if (keyCode === UP_ARROW) {
    smile = constrain(smile + 0.1, 0.2, 1.2);
  } else if (keyCode === DOWN_ARROW) {
    smile = constrain(smile - 0.1, 0.2, 1.2);
  } else if (key === 'b' || key === 'B') {
    bobbing = !bobbing;
  } else if (key === 'h' || key === 'H') {
    fringeDeep = (fringeDeep > 0.9) ? 0.8 : 1.05;
  } else if (key === 'w' || key === 'W') {
    winkL = !winkL;
  } else if (key === 's' || key === 'S') {
    saveCanvas('caricature_600x400', 'png');
  } else if (key === 'g' || key === 'G') {
    startGifCapture();
  }
}

function startGifCapture() {
  demoPlaying = true;
  demoStartFrame = frameCount;
  if (typeof saveGif === 'function') {
    recording = true;
    try {
      saveGif('interactive_caricature_10s', 10, { delay: 33, repeat: 0 }, () => {
        recording = false;
      });
    } catch (e) {
      recording = false;
    }
  } else {
    recording = false;
  }
}
