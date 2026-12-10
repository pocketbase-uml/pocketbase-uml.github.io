<script lang="ts">
  import { resolve } from '$app/paths';
  import Button from '#lib/components/Button.svelte';
  import PageMeta from '#lib/components/PageMeta.svelte';
  import Terminal from '#lib/components/Terminal.svelte';
  import { PUBLIC_URL } from '#lib/config.ts';
  import example from '#lib/example.json';
  import hero from '#lib/images/hero.png';
  import { encode } from 'js-base64';
  import { blur, fade, scale } from 'svelte/transition';

  let buttonsVisible = $state(true);
</script>

<PageMeta title="Visualize your PocketBase databases" />
<p class="description">
  PocketBaseUML is a free, open-source UML diagram generator for PocketBase.
  <br />
  You can use it online at <a href={PUBLIC_URL} rel="external">pocketbase-uml.github.io</a>
  or run it locally as an <code>npm</code> package.
</p>
<div class="hero" in:fade>
  {#if buttonsVisible}
    <div class="buttons" in:scale>
      <Button
        large
        href="{resolve('view')}#{encode(JSON.stringify(example))}"
        onclick={() => (buttonsVisible = false)}
      >
        See an example
      </Button>
      <Button large outlined href={resolve('import')}>Import collections</Button>
      <Button large outlined href={resolve('connect')}>Connect to a server</Button>
    </div>
  {/if}
  <img class="picture" src={hero} alt="PocketBaseUML" in:blur={{ delay: 100 }} />
</div>
<div class="npx">
  <p>...or run it locally with:</p>
  <Terminal command="npx pocketbase-uml@latest" />
</div>

<style lang="scss">
  @use 'sass:color';
  @use '../../lib/style/variables' as *;

  p {
    text-align: center;
  }

  code {
    font-family: $font-family-monospace;
    font-size: $font-size-small;
  }

  .description,
  .npx {
    max-width: calc(100vw - 2em);
    margin: 0 auto;
  }

  .description {
    margin-bottom: 2em;

    code {
      border: 1px solid $color-shade-3;
      border-radius: $border-radius;
      padding: 0 0.25em;
    }
  }

  .hero {
    aspect-ratio: 10 / 6;
    width: 1000px;
    min-height: 300px;
    max-width: calc(100vw - 2em);
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: center;
    border: 2px solid color.adjust($color-text, $lightness: 20%);
    border-radius: $border-radius * 2;
    position: relative;
    background: $color-paper;
    overflow: hidden;
  }

  .picture {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: left;
    transition: filter 0.5s;
    filter: opacity(0.7);
  }

  .buttons {
    width: 260px;
    display: flex;
    flex-direction: column;
    align-items: stretch;
    justify-content: center;
    gap: 1.875em;
    padding: 1em;
    z-index: 1;
  }

  .npx {
    margin-top: 2em;
    width: 320px;

    p {
      margin-bottom: 1.5em;
    }
  }
</style>
