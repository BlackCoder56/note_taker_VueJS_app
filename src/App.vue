<template>
    <div id="app">
      <h2 style="text-align:center">
        A simple Notes App using VueJS
      </h2>
      <div class="input-container">
        <input v-model="newNote" placeholder="Enter your note" />
        <button @click="addNote">Add Note</button>
      </div>
      <NoteTaking v-for="note in notes" :key="note.id" :note="note" @delete="deleteNote" />
    </div>
</template>

<script>
  import NoteTaking from './components/NoteTaking.vue';

  export default{
    components: {
      NoteTaking
    },
    data() {
      return {
        newNote: '',
        notes:[],
        nextNoteId: 1,
      };
    },
    methods: {
      addNote() {
        if (this.newNote.trim() === '') return;
        this.notes.push({
          id: this.nextNoteId++,
          text: this.newNote
        });
        this.newNote = '';
      },
      deleteNote(noteId) {
        this.notes = this.notes.filter((note) => note.id !== noteId);
      },
    },
  };
</script>

<style>
    #app {
        max-width: 600px;
        margin: 0 auto;
        padding: 20px;
    }

    .input-container {
        margin-bottom: 20px;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    .input-container input {
        flex-grow: 1;
        padding: 10px;
        margin-right: 10px;
        border: 1px solid #ddd;
        border-radius: 5px;
    }

    .input-container button {
        background-color: #3498db;
        color: #fff;
        border: none;
        padding: 10px 20px;
        border-radius: 3px;
        cursor: pointer;
    }

    .input-container button:hover {
        background-color: #2980b9;
    }
</style>
