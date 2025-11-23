<script>
// @ts-nocheck

    import Nav from './components/nav.svelte';
    import Home from './pages/home.svelte';
    import Skills from './pages/skills.svelte';
    import Projects from './pages/projects.svelte';
    import Contact from './components/contact.svelte';
    import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger"; // Import the plugin

gsap.registerPlugin(ScrollTrigger); // Register it with GSAP
    // --- Routing Setup ---
    let currentRoute = window.location.pathname;

    function handleNavigation(event) {
        // Only prevent default if it's an anchor tag with a valid href
        if (event.target.tagName === 'A' && event.target.getAttribute('href').startsWith('/')) {
            event.preventDefault();
            const path = event.target.getAttribute('href');
            if (path) {
                window.history.pushState({}, '', path);
                currentRoute = path;
            }
        }
    }

    window.addEventListener('popstate', () => {
        currentRoute = window.location.pathname;
    });


  import { onMount } from "svelte";
  import AOS from "aos";
  import "aos/dist/aos.css";

  onMount(() => {
    AOS.init({
      duration: 1000,   // مدة الأنيميشن بالمللي ثانية
      offset: 120,      // المسافة قبل تشغيل الأنيميشن
      once: false       // true لتشغيل الحركة مرة واحدة فقط
    });
  });
</script>

<svelte:head>
    <style>
        :root {
            --color-bg: #0A192F; 
            --color-text: #CCD6F6; 
            --color-accent: #64FFDA; 
            --color-dark-accent: #459b8a;
        }
        :global(body) {
            background-color: var(--color-bg);
            color: var(--color-text);
            margin: 0;
            padding-top: 60px; 
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }
    </style>
</svelte:head>

<Nav {handleNavigation} />

<main on:click="{handleNavigation}">
    <div class="router-view">
        {#if currentRoute === '/' || currentRoute === '/home'}
            <Home />
        {:else if currentRoute === '/skills'}
            <Skills />
        {:else if currentRoute === '/projects'}
            <Projects />
        {:else if currentRoute === '/contact'}
            <Contact />
        {:else}
            <section style="text-align: center; padding-top: 20vh;">
                <h2>404 | Data Not Found</h2>
                <p>The requested file path does not exist. <a href="/">Go Home</a></p>
            </section>
        {/if}
    </div>
</main>