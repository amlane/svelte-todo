<script>
const tasks = [
    "do the laundry",
    "wash the dishes",
    "play with Robert",
    "exercise",
    "read a book"
]
</script>

<h1>Task Master: The Svelte Generation</h1>
<label>Enter a task</label>
<input />
<button type="submit">Submit</button>
{#each tasks as task}
<ul>
<li>{task}</li>
</ul>
{/each}
