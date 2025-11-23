<script>
  import { onMount } from "svelte";
  import AOS from "aos";
  import "aos/dist/aos.css";

  onMount(() => {
    AOS.init({
      duration: 1000, // مدة الحركة بالمللي ثانية
      once: true,     // التشغيل مرة واحدة عند التمرير
    });
  });
</script>
<main>
  <div class="p-8 bg-blue-500 text-white rounded-lg mb-4" data-aos="fade-up">
  Fade Up Animation
</div>

<div class="p-8 bg-green-500 text-white rounded-lg mb-4" data-aos="zoom-in">
  Zoom In Animation
</div>
<div class="p-8 bg-red-500 text-white rounded-lg mb-4" data-aos="flip-left">
  Flip Left Animation
</div>
<div data-aos="fade-up" data-aos-duration="1500"></div>

</main>