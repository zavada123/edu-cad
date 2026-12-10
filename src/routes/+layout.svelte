<script>
  // Шрифти й іконки лежать поруч із тренажером, а не на CDN: шкільна мережа часто блокує сторонні сайти,
  // і браузер учня не звертається до Google Fonts чи cdnjs.
  import '@fortawesome/fontawesome-free/css/all.min.css';
  import '@fontsource/nunito/400.css';
  import '@fontsource/nunito/500.css';
  import '@fontsource/nunito/600.css';
  import '@fontsource/nunito/700.css';
  import '@fontsource/nunito/800.css';
  import '$lib/akse-theme.css';

  let { children } = $props();
</script>

<svelte:head>
  <title>3D-моделювання онлайн: 3D-майстерня для учнів · EduProstir</title>
</svelte:head>

{@render children?.()}


<style>
  /* The browser gives body a margin of 8px. With the editor at 100dvh, the page was 16px taller
     than the window and showed a scroll bar. */
  :global(body) {
    margin: 0;
  }
</style>
