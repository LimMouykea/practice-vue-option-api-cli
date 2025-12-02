<template>
    <div>
        <div class="modal show d-block bg-dark-subtle" tabindex="-1">
            <div class="modal-dialog modal-dialog-centered">
                <div class="modal-content">
                    <div class="modal-header">
                        <h3 class="modal-title">{{ title }}</h3>
                    </div>
                    <div class="modal-body">
                        <slot>
                            
                        </slot>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal"
                            @click="btnCancel()">Cancel</button>
                        <button type="button" class="btn btn-success" @click="btnDelete()">Register</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>
<script>
export default {
    name: "PopUpModal",
    props: {
        title: "",
        data: [],
    },
    methods: {
        btnCancel() {
            this.$emit('cancel');
        },
        btnDelete() {
            this.$emit('delete')

        },
    },
    data() {
        return {
        }
    },
};
</script>
