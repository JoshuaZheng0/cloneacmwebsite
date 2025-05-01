<script>
    import { onMount } from 'svelte';
    import * as THREE from 'three';

    let container;
    let scene, camera, renderer;
    let cubes = [];
    let scrollY = 0;

    onMount(() => {
        init();
        animate();
        window.addEventListener('resize', onWindowResize);
        window.addEventListener('scroll', onScroll);

        return () => {
            window.removeEventListener('resize', onWindowResize);
            window.removeEventListener('scroll', onScroll);
            if (renderer) {
                renderer.dispose();
            }
        };
    });

    function init() {
        // Scene setup
        scene = new THREE.Scene();
        scene.background = new THREE.Color(0x1a1a1a);

        // Camera setup
        camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        camera.position.z = 5;

        // Renderer setup
        renderer = new THREE.WebGLRenderer({ 
            antialias: true,
            alpha: true 
        });
        renderer.setSize(window.innerWidth, window.innerHeight);
        container.appendChild(renderer.domElement);

        // Create floating cubes
        const geometry = new THREE.BoxGeometry(0.5, 0.5, 0.5);
        const material = new THREE.MeshPhongMaterial({
            color: 0xffffff,
            specular: 0x111111,
            shininess: 30,
            transparent: true,
            opacity: 0.6
        });

        for (let i = 0; i < 30; i++) {
            const cube = new THREE.Mesh(geometry, material.clone());
            cube.material.color.setHSL(Math.random(), 0.7, 0.5);
            cube.position.x = (Math.random() - 0.5) * 20;
            cube.position.y = (Math.random() - 0.5) * 20;
            cube.position.z = (Math.random() - 0.5) * 20;
            cube.rotation.x = Math.random() * Math.PI;
            cube.rotation.y = Math.random() * Math.PI;
            cube.rotation.z = Math.random() * Math.PI;
            cube.scale.x = Math.random() * 0.5 + 0.5;
            cube.scale.y = Math.random() * 0.5 + 0.5;
            cube.scale.z = Math.random() * 0.5 + 0.5;
            scene.add(cube);
            cubes.push({
                mesh: cube,
                baseRotation: {
                    x: Math.random() * 0.02,
                    y: Math.random() * 0.02,
                    z: Math.random() * 0.02
                },
                basePosition: {
                    x: cube.position.x,
                    y: cube.position.y,
                    z: cube.position.z
                }
            });
        }

        // Add ambient light
        const ambientLight = new THREE.AmbientLight(0x404040);
        scene.add(ambientLight);

        // Add directional light
        const directionalLight = new THREE.DirectionalLight(0xffffff, 1);
        directionalLight.position.set(1, 1, 1);
        scene.add(directionalLight);
    }

    function animate() {
        requestAnimationFrame(animate);

        // Update cube positions and rotations based on scroll
        cubes.forEach(({ mesh, baseRotation, basePosition }) => {
            // Smooth rotation
            mesh.rotation.x += baseRotation.x;
            mesh.rotation.y += baseRotation.y;
            mesh.rotation.z += baseRotation.z;

            // Scroll-based movement
            const scrollFactor = scrollY * 0.001;
            mesh.position.x = basePosition.x + Math.sin(scrollFactor + basePosition.x) * 2;
            mesh.position.y = basePosition.y + Math.cos(scrollFactor + basePosition.y) * 2;
            mesh.position.z = basePosition.z + Math.sin(scrollFactor + basePosition.z) * 2;

            // Fade in/out based on scroll
            const opacity = 0.3 + Math.sin(scrollFactor + basePosition.x) * 0.3;
            mesh.material.opacity = Math.max(0.1, Math.min(0.6, opacity));
        });

        // Render scene
        renderer.render(scene, camera);
    }

    function onWindowResize() {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
    }

    function onScroll() {
        scrollY = window.scrollY;
    }
</script>

<style>
    .three-container {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: -1;
        pointer-events: none;
    }

    canvas {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
    }
</style>

<div class="three-container" bind:this={container}></div> 