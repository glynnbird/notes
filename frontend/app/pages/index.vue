<script setup>
  const { recentNotes, resetCurrentNote } = useNotesList()

  import TimeAgo from 'javascript-time-ago'
  import en from 'javascript-time-ago/locale/en'
  TimeAgo.addDefaultLocale(en)
  const timeAgo = new TimeAgo('en-GB')

  resetCurrentNote()
</script>
<style>
.gap {
  margin-bottom: 10px;
}
.chipgap {
  margin-right: 5px;
}
</style>
<template>
  <!-- refresh the app -->
  <PWARefresh></PWARefresh>
  <v-row>
    <v-col cols="12" xs="12" sm="6" lg="3" xl="2" v-for="note in recentNotes" :key="note.id">
      <v-card class="gap" :color="note.colour" :to="`/note/${note.id}`">
      <v-card-title>{{ note.title }}</v-card-title>
      <v-card-subtitle ><v-chip class="chipgap" variant="flat" color="white" v-if="note.tags" v-for="tag of note.tags.split(',')">{{ tag }}</v-chip></v-card-subtitle>
      <v-card-text>{{ timeAgo.format(new Date(parseInt(note.lastEdited)), 'mini') }}</v-card-text>
      </v-card>
    </v-col>
  </v-row>

</template>
