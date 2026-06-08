<script>
let newTask = $state("");
const tasks = $state([
    "do the laundry",
    "wash the dishes",
    "play with Robert",
    "exercise",
    "read a book"
]);

function addTask(){
    tasks.push(newTask)
}
</script>

<h1>Task Master: The Svelte Generation</h1>
<label>Enter a task</label>
<input type="text" bind:value={newTask} />
<button type="submit" onclick={addTask}>Submit</button>
{#each tasks as task}
<ul>
<li>{task}</li>
</ul>
{/each}
