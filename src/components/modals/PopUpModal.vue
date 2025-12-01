<template>
    <div>
        <div class="modal show d-block" tabindex="-1">
            <div class="modal-dialog modal-dialog-centered">
                <div class="modal-content">
                    <div class="modal-header">
                        <h3 class="modal-title">Delete Account</h3>
                    </div>
                    <div class="modal-body">
                        <p>{{ content }}</p>
                        <slot>

                        </slot>
                        <slot name="noted">

                        </slot>
                    </div>
                    <div class="modal-footer">
                        <button type="button" class="btn btn-secondary" data-bs-dismiss="modal"
                            @click="btnCancel()">Cancel</button>
                        <button type="button" class="btn btn-danger"
                        @click="btnDelete()">Confirm</button>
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
        content: ""
    },
    methods: {
        btnCancel() {
            this.$emit('cancel');
        },
        btnDelete() {
            this.$emit('delete')
        }
    }
};
</script>
