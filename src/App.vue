<template>
  <div>
    <h1>Delete Account</h1>
    <button class="btn btn-danger" @click="showModal()">Delete My Account</button>
    <div v-if="isActive">
      <PopUpModal :content="message" @cancel="cancelModal()" @delete="confirmModal()">
        <p class="text-primary">
          1. Click cancel to abort deletion.
        </p>
        <template #noted>
          <p class="text-danger">
            2. Click confirm to delete your account permanently.
          </p>
        </template>
      </PopUpModal>
    </div>
  </div>
</template>
<script>
import PopUpModal from './components/modals/PopUpModal.vue';

export default {
  name: "App",
  components: {
    PopUpModal,
  },
  data() {
    return {
      message: "Are you sure you want to delete your account ?",
      isActive : false,
    };
  },
  methods: {
    showModal() {
      this.isActive = !this.isActive;
    },
    cancelModal() {
      this.isActive = false;
    },
    confirmModal() {
      alert("Account Deleted Successfully");
      this.isActive = false;
    }
  },
};
</script>