<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>ElectroTrack 3D Model</title>
  <style>
    body { margin: 0; overflow: hidden; background: #0b0f1a; }
    canvas { display: block; }
    #title {
      position: absolute;
      top: 10px;
      left: 10px;
      color: white;
      font-family: Arial;
      z-index: 1;
    }
  </style>
</head>
<body>
<div id="title">ElectroTrack 3D Concept Machine</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script>
  // Scene setup
  const scene = new THREE.Scene();
  scene.background = new THREE.Color(0x0b0f1a);

  const camera = new THREE.PerspectiveCamera(
    75,
    window.innerWidth / window.innerHeight,
    0.1,
    1000
  );

  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(window.innerWidth, window.innerHeight);
  document.body.appendChild(renderer.domElement);

  // Light
  const light = new THREE.PointLight(0xffffff, 1);
  light.position.set(10, 10, 10);
  scene.add(light);

  const ambient = new THREE.AmbientLight(0x404040);
  scene.add(ambient);

  // MAIN MACHINE BODY (Transformer Box)
  const bodyGeometry = new THREE.BoxGeometry(3, 3, 3);
  const bodyMaterial = new THREE.MeshStandardMaterial({ color: 0x2c3e50 });
  const machine = new THREE.Mesh(bodyGeometry, bodyMaterial);
  scene.add(machine);

  // SCREEN (Front Display)
  const screenGeometry = new THREE.PlaneGeometry(1.5, 1);
  const screenMaterial = new THREE.MeshStandardMaterial({ color: 0x00ffcc });
  const screen = new THREE.Mesh(screenGeometry, screenMaterial);
  screen.position.set(0, 0.5, 1.51);
  scene.add(screen);

  // ESP32 MODULE (Small board)
  const espGeometry = new THREE.BoxGeometry(0.8, 0.3, 1);
  const espMaterial = new THREE.MeshStandardMaterial({ color: 0x1abc9c });
  const esp = new THREE.Mesh(espGeometry, espMaterial);
  esp.position.set(-0.8, -0.8, 1);
  scene.add(esp);

  // RELAY MODULE
  const relayGeometry = new THREE.BoxGeometry(1, 0.2, 0.6);
  const relayMaterial = new THREE.MeshStandardMaterial({ color: 0xe67e22 });
  const relay = new THREE.Mesh(relayGeometry, relayMaterial);
  relay.position.set(0.8, -0.9, 1);
  scene.add(relay);

  // STATUS LIGHTS (Green, Yellow, Red)
  function createLight(color, y) {
    const geo = new THREE.SphereGeometry(0.1, 16, 16);
    const mat = new THREE.MeshStandardMaterial({ emissive: color, color: color });
    const bulb = new THREE.Mesh(geo, mat);
    bulb.position.set(1.6, y, 1);
    scene.add(bulb);
  }

  createLight(0x00ff00, 0.8); // Normal
  createLight(0xffff00, 0.5); // Warning
  createLight(0xff0000, 0.2); // Overload

  // Camera position
  camera.position.z = 6;
  camera.position.y = 1;

  // Animation loop
  function animate() {
    requestAnimationFrame(animate);

    machine.rotation.y += 0.005;
    esp.rotation.y += 0.01;
    relay.rotation.y += 0.01;

    renderer.render(scene, camera);
  }

  animate();

  // Responsive
  window.addEventListener('resize', () => {
    camera.aspect = window.innerWidth / window.innerHeight;
    camera.updateProjectionMatrix();
    renderer.setSize(window.innerWidth, window.innerHeight);
  });
</script>

</body>
</html>
