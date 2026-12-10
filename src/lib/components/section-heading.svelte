<div class="section-heading">
  <h2 class="section-title"><slot name="title" /></h2>
  {#if $$slots.lead}
    <div class="section-lead"><slot name="lead" /></div>
  {/if}
</div>
