<script>
    import { fade } from 'svelte/transition';
    import { onMount } from 'svelte';
    import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger"; // Import the plugin

import { SplitText } from "gsap/SplitText";
    let showCursor = true;

    function typeWriter(node, { text, speed = 100 }) {
        let index = 0;
        const interval = setInterval(() => {
            node.textContent += text.charAt(index);
            index++;
            if (index === text.length) {
                clearInterval(interval);
            }
        }, speed);

        return {
            destroy() {
                clearInterval(interval);
            }
        };
    }
     onMount(() => {
    gsap.to(".boxgreen", { 
  rotation: 360,
  x: '20vw',
  xPercent: 40,
  // special properties
  duration: 5, // how long the animation lasts
  repeat: 2, // the number of repeats - this will play 4 times
  yoyo: true, // this will alternate back and forth on each repeat. Like a yoyo
});});
</script>
<section in:fade={{ duration: 500 }} >

<div class="boxgreen">  </div>

    <h1 data-aos="fade-right">Rusul Labeeb Al-Zubaidi</h1>
    
    <p class="subtitle-accent typing-text" use:typeWriter={{ text: 'I am a Web Developer :)' }}>
        {#if showCursor}<span class="cursor">|</span>{/if}
    </p>
    
    <p data-aos="fade-up">A motivated Web Developer enthusiast Cybersecurity , creating secure and dynamic web applications using modern technologies. Always eager to learn and deliver high-quality digital solutions.</p>
    <a href="/projects" class="cta-button">View My Projects</a>
</section>

<style>

    section {
        min-height: calc(100vh - 60px); 
        padding: 100px 15%;
        display: flex;
background: linear-gradient(90deg,rgba(0, 17, 36, 1) 3%, rgba(25, 59, 97, 1) 28%, rgba(47, 81, 128, 1) 42%, rgba(79, 116, 158, 1) 58%, rgba(53, 155, 189, 1) 74%, rgba(0, 234, 255, 1) 88%, rgba(0, 234, 255, 1) 99%);    
  flex-direction: column;
        justify-content: center;
        align-items: flex-start;
        gap: 20px;
    }
.boxgreen{
background: radial-gradient(circle,rgba(91, 114, 130, 1) 0%, rgba(126, 197, 207, 1) 16%, rgba(91, 195, 199, 1) 31%, rgba(87, 199, 199, 1) 55%, rgba(45, 194, 214, 1) 67%, rgba(27, 135, 171, 1) 83%, rgba(17, 124, 166, 1) 100%);  min-height: 10vh;
  border: 3px solid rgba(16, 38, 65, 0.832);
    border-radius: 20%;
  margin: 20px;
  overflow: hidden;
    position: absolute;
    top: 10vh;
    left: 10vw;
    width: 5vw;}


    .subtitle-accent { color: var(--color-accent); }
    .typing-text { font-size: 1.5em; min-height: 1.5em; }
    .cursor { color: var(--color-accent); }
    
    .cta-button {
        background: none;
        border: 2px solid var(--color-accent);
        color: var(--color-accent);
        padding: 15px 25px;
        font-size: large;
        font-family: 'Fira Code', monospace;
        transition: all 0.3s ease;
        margin-top: 30px;
    }
    .cta-button:hover {
        background-color: var(--color-dark-accent);
        color: var(--color-bg);
        box-shadow: 0 0 10px var(--color-accent);
    }
    h1{
        font-size: 2rem;
    font-family: "DM Serif Text", serif;
  font-weight: 400;
  font-style: normal;
    }
    p{
        font-family: "DM Serif Text", serif;
  font-weight: 400;
  font-size: 1.2rem;
  font-style: italic;
    }
</style>