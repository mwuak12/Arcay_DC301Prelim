<script setup>
import { ref } from 'vue';
const display = ref([
    'Employee Name',
    'Department',
    'Position',
    'Employee ID'
]);
const employeeImage = ref('https://img.magnific.com/free-photo/portrait-young-indian-top-manager-t-shirt-tie-crossed-arms-smiling-white-isolated-wall_496169-1513.jpg?semt=ais_hybrid&w=740&q=80');
const employeeStatus = ref(false)
const projects = ref([
    'Item 1',
    'Item 2',
    'Item 3',
    'Item 4',
    'Item 5',
    'Item 6'
]);
const projectCount = ref(projects.value.length);

const completeTasks = ref(0);
function increment() {
    completeTasks.value++;
}   
function decrement() {
    completeTasks.value--;
}
</script>
<template>
    <div>
        <h1>Employee Information System</h1>
        </div>
        <div>
            <h2>Employee Image</h2>
            <img :src="employeeImage" alt="Employee Image" width = "300"/>
        </div>
        <div>
            <p v-for="(item, index) in display" :key="index">{{ item }}</p>
        </div>
        <div>
            <h2>Employment Status</h2>
            <p v-if="employeeStatus">Active</p>
            <p v-else>Inactive</p>
        </div>
        <div>
            <h2>Completed Tasks</h2>
            <p>Task: {{ completeTasks }}</p>
            <button @click="increment">Complete Task</button>
            <button @click="decrement">Undo Task</button>
        </div>
        <div>
            <h2>Projects</h2>
            <ul>
                <li v-for="(project, index) in projects" :key="index">{{ project }}</li>
            </ul>
        </div>
        <div>
            <h2>Classification</h2>
            <p v-if="projectCount >= 5">Senior Employee</p>
            <p v-else>Junior Employee</p>
        </div>
</template>
