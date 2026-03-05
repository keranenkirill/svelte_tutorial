<script lang="js">
	import Header from './Header.svelte';

	let formState = $state({
		name: '',
		birthday: '',
		step: 0,
		error: ''
	});
</script>

<Header name={formState.name} />

<main>
	<p>Step: {formState.step + 1}</p>

	{#if formState.step === 0}
		<div>
			<label for="name"> Your name</label>
			<input type="text" id="name" bind:value={formState.name} />
		</div>
		<button
			onclick={() => {
				if (formState.name != '') {
					formState.step += 1;
					formState.error = '';
				} else {
					formState.error = 'name is empty, please write name.';
				}
			}}>Next</button
		>
	{:else if formState.step === 1}
		<div>
			<label for="bday"> Your birthday</label>
			<input type="date" id="bday" bind:value={formState.birthday} />
		</div>
		<button
			onclick={() => {
				if (formState.name != '') {
					formState.step += 1;
					formState.error = '';
				} else {
					formState.error = 'birthday is empty, please write it';
				}
			}}>Next</button
		>
	{/if}

	{#if formState.error}
		<p class="error">{formState.error}</p>
	{/if}
</main>

<style>
	.error {
		color: red;
	}
</style>
