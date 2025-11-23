<script>
    export let handleNavigation;

    const navItems = [
        { name: 'Home', path: '/' },
        { name: 'Skills', path: '/skills' },
        { name: 'Projects', path: '/projects' },
        { name: 'Contact', path: '/contact' }
    ];
</script>

<nav>
    <div class="logo" data-aos="fade-right" data-aos-duration="1000">
        &lt;DevPortfolio/&gt;
</div>
    <ul>
        {#each navItems as item}
            <li>
                <a href={item.path} on:click="{handleNavigation}">
                    {item.name}
                </a>
            </li>
        {/each}
    </ul>
</nav>

<style>
    nav {
        background-color: rgba(10, 25, 47, 0.95);
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 0 5%;
        height: 60px;
        z-index: 100;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.5);
    }
    .logo {
        font-family: 'Fira Code', monospace;
        color: var(--color-accent, #64FFDA);
        font-weight: 700;
        font-size: 1.5em;
 font-family: "Dancing Script", cursive;
  font-optical-sizing: auto;
  font-weight: 600;
  font-style: normal;
  }
    
    ul {
        list-style: none;
        display: flex;
        margin: 0;
        padding: 0;
    }
    li a {
        color: var(--color-text, #CCD6F6);
        text-decoration: none;
        font-size: 1.2rem;
        padding: 10px 15px;
        font-family:'Lucida Sans', 'Lucida Sans Regular', 'Lucida Grande', 'Lucida Sans Unicode', Geneva, Verdana, sans-serif;
        margin: 0 10px;
        position: relative;
        transition: color 0.3s ease;
    }
    /* Neon Glow Hover Effect */
    li a:hover {
        color: var(--color-accent, #64FFDA);
        text-shadow: 0 0 5px var(--color-accent, #64FFDA);
    }
    /* Animated Neon Underline */
    li a::after {
        content: '';
        position: absolute;
        bottom: 0;
        left: 50%;
        transform: translateX(-50%);
        width: 0;
        height: 2px;
        background-color: var(--color-accent, #64FFDA);
        transition: width 0.3s ease;
    }
    li a:hover::after {
        width: 100%;
    }
</style>