<script>
// @ts-nocheck

    import { fade } from 'svelte/transition';
    import ProjectCard from '../components/projectcard.svelte';
    const projects = [
        { 
            title: 'INFINT Animation Effect', 
            description: 'The Infinite Animation Effect is an animation technique where an element continuously loops its motion or transformation without stopping. This means the animation repeats indefinitely, creating a smooth, seamless visual effect that never ends.', 
            imageUrl: 'src/assets/project1.jpg',
            tags: ['Html', 'Css', 'JavaScript'],
          
        },
        { 
            title: 'Square Animation Effect', 
            description: 'A Square Animation Effect is a visual animation applied to a square-shaped element (div, image, logo, box, etc.) to create dynamic movement or transformation.', 
            imageUrl: 'src/assets/project2.jpg',
            tags: ['Html', 'Css', 'JavaScript'],
           
        },
        { 
            title: 'Creative Shape Animation Effect', 
            description: 'transforms simple lines and geometries (circles, squares) using fluid motion and transitions (like morphing or liquid effects) to engage users, guide attention, and add modern polish to interfaces.', 
            imageUrl: 'src/assets/project7.jpg',
            tags: ['Html', 'Css'],
      
        },
          { 
            title: '3D Cub Animation Effect', 
            description: 'The 3D Cube Animation Effect is a visual animation technique that creates the illusion of a fully three-dimensional cube using CSS 3D transforms. The cube is composed of six square faces positioned in 3D space and animated using rotation along one or more axes (X, Y, or Z).', 
            imageUrl: 'src/assets/project3.jpg',
            tags: ['Html', 'Css', 'JavaScript'],
         
        },
          { 
            title: 'Half-Circle Animation Shape', 
            description: ' an animation that uses the unique visual property of a half-circle for dynamic and decorative effects. Its defined by a continuous arc that spans $180^\circ$ and is bounded by a straight diameter line.', 
            imageUrl: 'src/assets/project5.jpg',
            tags: ['Html', 'Css'],
         
        },
          { 
            title: '3D Wavy Circle Animation Loader', 
            description: 'Tanimation uses techniques like perspective shifts, shadows, color gradients, or depth-of-field effects to create the illusion of a third dimension. The circle might appear to rotate and tilt, revealing its thickness, or parts of the "wave" may pass behind other parts.', 
            imageUrl: 'src/assets/project6.jpg',
            tags: ['Html', 'Css'],
            
        }
    ];
</script>

<section in:fade={{ duration: 500, delay: 400 }} >

    <h2>Projects</h2>
    {#each projects as project}
        <ProjectCard {...project} />
    {/each}
</section>

<style>
    section {
        min-height: calc(100vh - 60px); 
        padding: 100px 15%;
background: linear-gradient(90deg,rgba(0, 17, 36, 1) 8%, rgba(25, 59, 97, 1) 23%, rgba(39, 66, 99, 1) 34%, rgba(43, 77, 117, 1) 50%, rgba(29, 91, 112, 1) 59%, rgba(14, 116, 120, 1) 78%, rgba(0, 234, 255, 1) 92%);}    
    h2 {
        font-size: 2em;
        font-family: 'Times New Roman', Times, serif;
        color: var(--color-accent);
        margin-bottom: 50px;
        border-bottom: 2px solid var(--color-dark-accent);
        padding-bottom: 10px;
    }
</style>