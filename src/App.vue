<template>
  <div>
    <DataTable></DataTable>
  </div>
</template>
<script>
import PopUpModal from './components/modals/PopUpModal.vue';
import DataTable from './components/Tables/DataTable.vue';
export default {
  name: "App",
  components: {
    PopUpModal,
    DataTable,
  },
};
</script>