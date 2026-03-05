<script lang="js">
	let { name, children, secondChild } = $props();
</script>

<div>
	<h1>{name ? name : 'User'}'s Form</h1>

	{@render children?.()}
	<h3>{@render secondChild?.('KEK')}</h3>
</div>
