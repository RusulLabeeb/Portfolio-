<script>
// @ts-nocheck

    import { fade } from 'svelte/transition';
    import SkillCard from '../components/skillcard.svelte';
   const skills = ['C# Programming','HTML', 'CSS', 'JavaScript', 'SQL', 'Tailwind CSS', 'Svelte', '.NET FRAMEWORK', 'Git', 'GitHub'];

 import { onMount } from 'svelte';
  import gsap from 'gsap';

  onMount(() => {
    gsap.to(".section", {
      duration: 5,
      backgroundPosition: "200% 0%",
      repeat: -1,
      ease: "linear"
    });
  });


</script>

<section in:fade={{ duration: 500, delay: 200 }}>
    <h2>Skills</h2>
    <div class="skills-grid" data-aos="fade-up">
        {#each skills as skill} 
            <SkillCard skillName={skill} />
        {/each}
    </div>
</section>

<style>
    section {
        min-height: calc(100vh - 60px); 
        padding: 100px 15%;
background: radial-gradient(circle,rgba(0, 17, 36, 1) 8%, rgba(25, 59, 97, 1) 18%, rgba(74, 105, 148, 1) 34%, rgba(47, 81, 128, 1) 50%, rgba(79, 116, 158, 1) 68%, rgba(53, 155, 189, 1) 82%, rgba(0, 234, 255, 1) 91%, rgba(0, 234, 255, 1) 99%);
    }
    h2 {
        font-size: 2.5em;
        color: var(--color-accent);
        font-family:'Times New Roman', Times, serif;
        margin-bottom: 50px;
        border-bottom: 2px solid var(--color-dark-accent);
        padding-bottom: 10px;
    }
    .skills-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
        gap: 20px;
        text-align: center;
    }
</style>