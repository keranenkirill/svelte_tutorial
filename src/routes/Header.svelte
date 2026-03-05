<script lang="js">
	let { name, fake_name = 'BRR' } = $props();
</script>

<h1>Hello from {name}</h1>
<h2>{name.replaceAll('K', 'X')}</h2>

{fake_name}

<style>
</style>
