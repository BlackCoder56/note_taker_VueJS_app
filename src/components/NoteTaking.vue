<template>
    <div class="note">
        <p>{{ note.text }}</p>
        <button @click="deleteNote">
            Delete
        </button>
    </div>
</template>

<script>
    export default {
        props: ['note'],
        methods: {
            deleteNote() {
                this.$emit('delete', this.note.id);
            },
        },
    };
</script>

<style scoped>
    .note {
        display: flex;
        align-items: center;
        justify-content: space-between;
        background-color: #f9f9f9;
        margin-bottom: 15px;
        padding: 15px;
        border-radius: 5px;
        box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    }

    .note p {
        margin: 0;
    }

    .note button {
        background-color: #e74c3c;
        color: #fff;
        border: none;
        padding: 8px 15px;
        border-radius: 3px;
        cursor: pointer;
    }

    .note button:hover {
        background-color: #c0392b;
    }
</style>