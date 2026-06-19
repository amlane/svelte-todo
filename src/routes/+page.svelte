<script>
import '../css/main.css';
import Task from './Task.svelte';

let newTask = $state("");

const tasks = $state([
    { id: 1, task: "do the laundry" },
    { id: 2, task: "wash the dishes" },
    { id: 3, task: "play with Robert" },
    { id: 4, task: "exercise" },
    { id: 5, task: "read a book" }
]);

function addTask(){
    const pk = tasks.at(-1)["id"] + 1; 
    const taskObj = { id: pk, task: newTask }
    tasks.push(taskObj)
}


function removeTask(id){
    tasks.forEach(function(t, index){
        if(id === t["id"]){
            tasks.splice(index, 1)
        }
    })
}
</script>

<h1>Task Master: The Svelte Generation</h1>
<div class="task-form">
<label>Enter a task</label>
<input type="text" bind:value={newTask} />
<button type="submit" onclick={addTask}>Submit</button>
</div>
<ul class="task-list">
{#each tasks as task}
<Task task={task} removeTask={removeTask} />
{/each}
</ul>
