<script>
    export let skillName;

    // Svelte Action for the subtle 3D hover effect and glow
    function hoverEffect(node) {
        function handleMouseOver() {
            node.style.transform = 'translateY(-5px) scale(1.05)';
            node.style.boxShadow = '0 0 20px rgba(100, 255, 218, 0.5)';
        }

        function handleMouseOut() {
            node.style.transform = 'none';
            node.style.boxShadow = 'none';
        }

        node.addEventListener('mouseover', handleMouseOver);
        node.addEventListener('mouseout', handleMouseOut);

        return {
            destroy() {
                node.removeEventListener('mouseover', handleMouseOver);
                node.removeEventListener('mouseout', handleMouseOut);
            }
        };
    }
</script>

<div class="skill-card" use:hoverEffect data-aos="fade-zoom-in" data-aos-duration="800">
    {skillName}
</div>

<style>
    .skill-card {
        background-color: rgba(100, 255, 218, 0.05);
        padding: 20px;
        border-radius: 5px;
        border: 1px solid rgba(100, 255, 218, 0.2);
        font-size: 1.1rem;
        font-family: 'Fira Code', monospace;
        transition: transform 0.3s ease, box-shadow 0.3s ease;
        text-align: center;
        color: var(--color-accent, #64FFDA);
        cursor: default;
    }
</style>