<script lang="js">
	import { fly } from 'svelte/transition';
	import Header from './Header.svelte';

	let formState = $state({
		answers: {},
		step: 0,
		error: ''
	});

	$inspect(formState.step);

	const QUESTIONS = [
		{
			question: 'What is your name',
			id: 'name',
			type: 'text'
		},
		{
			question: 'Whats your birthday',
			id: 'birthday',
			type: 'date'
		},
		{
			question: 'Whats your favorite color',
			id: 'color',
			type: 'color'
		}
	];

	function nextStep(id) {
		if (formState.answers[id]) {
			formState.step += 1;
			formState.error = '';
		} else {
			formState.error = 'Please fill out the form';
		}
	}

	$effect(() => {
		console.log('on mounted');
		return () => {
			//when mounted or destroyed
			//before effect re-runs
			console.log('on mounted');
		};
	});

	$effect(() => {
		// will re-erun, when formState.step has changed
		console.log('formState', formState.step);
		return () => {
			//before effect re-runs
			console.log('before formState reruns', formState.step);
		};
	});
</script>

<Header name={formState.answers.name} />

<main>
	{#if formState.step >= QUESTIONS.length}
		<p>Thank You!</p>
	{:else}
		<p>Step: {formState.step + 1}</p>
	{/if}

	{#each QUESTIONS as question, index (question.id)}
		{#if formState.step === index}
			<div
				in:fly={{ x: 200, duration: 200, opacity: 0, delay: 200 }}
				out:fly={{ x: -200, duration: 200, opacity: 0 }}
			>
				{@render formStep(question)}
			</div>
		{/if}
	{/each}

	{#if formState.error}
		<p class="error">{formState.error}</p>
	{/if}
</main>

{#snippet formStep({ question, id, type })}
	<article>
		<div>
			<label for={id}>{question}</label>
			<input {type} {id} bind:value={formState.answers[id]} />
		</div>
		<button onclick={() => nextStep(id)}>Next</button>
	</article>
{/snippet}

<style>
	.error {
		color: red;
	}
</style>
