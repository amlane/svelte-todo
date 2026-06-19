<script>
let { task, removeTask } = $props()
</script>

<div class="task-item">
<li>{task.task}</li>
<button class="delete-btn" onclick={ () => removeTask(task.id) }>x</button>
</div>