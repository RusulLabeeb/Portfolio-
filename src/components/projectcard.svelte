<script>
    export let title;
    export let description;
    export let imageUrl;
    export let tags = [];
    

    let isHovering = false;
</script>

<div class="project-card" data-aos="flip-up" data-aos-duration="1000" 
     on:mouseover={() => isHovering = true} 
     on:mouseout={() => isHovering = false}
>
    <div class="project-image">
        <img src={imageUrl} alt={title} class:grayscale={!isHovering} />
    </div>
    <div class="project-details">
        <h3 class="project-title">{title}</h3>
        <p>{description}</p>
        <div class="tech-tags">
            {#each tags as tag}
                <span>{tag}</span>
            {/each}
        </div>
      
    </div>
</div>

<style>
    .project-title {
        font-family: 'Fira Code', monospace;
        color: var(--color-accent, #64FFDA);
        margin-bottom: 10px;
        font-size: 1.3em;
    }
    .project-details {
        font-size:1em;
        font-family: 'Times New Roman', Times,italic, serif;
        color: var(--color-text, #CCD6F6);
    }
    .project-card {
        display: flex;
        gap: 40px;
        margin-bottom: 60px;
        align-items: center;
        background-color: rgba(10, 25, 47, 0.8);
        padding: 30px;
        
        border-radius: 8px;
        transition: background-color 0.3s;
    }

    .project-card:hover {
        background-color: rgba(10, 25, 47, 1);
    }

    .project-image {
        width: 40%;
        overflow: hidden;
        border-radius: 5px;
    }

    .project-image img {
        width: 100%;
        display: block;
        transition: filter 0.5s ease;
    }

    .grayscale {
        filter: grayscale(100%); 
    }

    .tech-tags span {
        display: inline-block;
        background-color: var(--color-dark-accent, #459b8a);
        color: var(--color-bg, #0A192F);
        padding: 3px 8px;
        margin-right: 10px;
        border-radius: 3px;
        font-family: 'Fira Code', monospace;
        font-size: 0.9em;
    }
</style>