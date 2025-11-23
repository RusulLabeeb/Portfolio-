<script>
    import { fade } from 'svelte/transition';
    
</script>

<section in:fade={{ duration: 500, delay: 600 }} >
    <h2>Contact</h2>
    <p style="text-align: center; margin-bottom: 40px;">Ready to discuss a project? Send me a message!</p>
    
    <form data-aos="fade-down-right" data-aos-duration="1000">
        <input type="text" placeholder="Your Name">
        <input type="email" placeholder="Your Email">
        <textarea rows="6" placeholder="Your Message"></textarea>
        <button type="submit" class="cta-button">Send Message</button>
    </form>

    <p style="text-align: center; margin-top: 40px;">
        <a href="https://www.linkedin.com/in/rusul-al-zubaidi?utm_source=share_via&utm_content=profile&utm_medium=member_android">LinkedIn</a> | 
        <a href="https://github.com/rusulalzubaidi">GitHub</a> | 
        <a href="mailto:www.gmail.com">Email Me</a>
    </p>
</section>

<style>
    section {
        min-height: calc(100vh - 60px); 
        padding: 100px 15%;
        display: flex;
        flex-direction: column;
        justify-content: center;
background: linear-gradient(90deg,rgba(0, 17, 36, 1) 13%, rgba(25, 59, 97, 1) 23%, rgba(42, 70, 105, 1) 55%, rgba(14, 116, 120, 1) 78%, rgba(0, 234, 255, 1) 92%);}    
    h2 {
        font-size: 2.5em;
        color: var(--color-accent);
        margin-bottom: 50px;
        font-family:'Times New Roman', Times, serif;
        border-bottom: 2px solid var(--color-dark-accent);
        padding-bottom: 10px;
    }
    form {
        max-width: 600px;
        margin: 0 auto;
        display: flex;
        flex-direction: column;
    }
    input, textarea {
        background: none;
        border: 1px solid rgba(100, 255, 218, 0.5);
        color: var(--color-text);
        padding: 15px;
        margin-bottom: 20px;
        border-radius: 3px;
        outline: none;
        transition: border-color 0.3s ease, box-shadow 0.3s ease;
    }
    input:focus, textarea:focus {
        border-color: var(--color-accent);
        box-shadow: 0 0 10px rgba(100, 255, 218, 0.5);
    }
    .cta-button {
        background: none;
        border: 2px solid var(--color-accent);
        color: var(--color-accent);
        padding: 15px 25px;
        font-family: 'Fira Code', monospace;
        transition: all 0.3s ease;
        margin-top: 10px;
    }
    .cta-button:hover {
        background-color: var(--color-dark-accent);
        color: var(--color-bg);
        box-shadow: 0 0 10px var(--color-accent);
    }
</style>