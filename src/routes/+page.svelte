<script>
  let a = Array(1000)
    .fill(0)
    .map(() => crypto.randomUUID());

  let b = Array(1000)
    .fill(0)
    .map(() => crypto.randomUUID());

  let arr1 = $state(a);
  let arr2 = $state(a);
  let arr1isA = true;
  let arr2isA = true;

  let start = 0;
  $effect.pre(() => {
    if (arr1 && arr2) start = performance.now();
  });
  $effect(() => {
    if (arr1 && arr2)
      console.log("rendered in", performance.now() - start, "ms");
  });
</script>

<h2>Unkeyed each</h2>

<button
  onclick={() => {
    if (arr1isA) arr1 = b;
    else arr1 = a;
    arr1isA = !arr1isA;
  }}>swap arrays</button
>

<div style="height: 200px; overflow: auto; border: 1px solid black">
  {#each arr1 as item, idx}
    <div style="margin-top: 0.5rem">
      <div>Element #{idx}</div>
      <div>{item}</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
    </div>
  {/each}
</div>

<h2>Keyed each</h2>

<button
  onclick={() => {
    if (arr2isA) arr2 = b;
    else arr2 = a;
    arr2isA = !arr2isA;
  }}>swap arrays</button
>

<div style="height: 200px; overflow: auto; border: 1px solid black">
  {#each arr2 as item, idx (item)}
    <div style="margin-top: 0.5rem">
      <div>Element #{idx}</div>
      <div>{item}</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
      <div style="font-size: 0.1rem;">Dummy element</div>
    </div>
  {/each}
</div>
