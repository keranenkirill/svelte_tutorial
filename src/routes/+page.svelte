<script>
	import Header from './Header.svelte';
	let name = $state('KEK');
	let status = $state('OPEN');

	function toggle() {
		status = status === 'OPEN' ? 'CLOSED' : 'OPEN';
	}
	let full_name = $derived(name + ' ' + 'Keranen');
</script>

<Header {name} />

<h2>{full_name}</h2>

<input type="text" bind:value={name} />

<p>The store is now {status}</p>
<button onclick={toggle}>Toggle Status</button>
