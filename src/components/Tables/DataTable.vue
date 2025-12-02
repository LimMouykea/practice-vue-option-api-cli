<template>
    <div class="w-50 d-flex flex-column align-items-start">
        <h1 class="text-center">User Register</h1>
        <button class="btn btn-primary" @click="showModal()">Register User</button>
        <table class="table w-75 mx-auto mt-5">
            <thead>
                <tr>
                    <th scope="col">#</th>
                    <th scope="col">Full Name</th>
                    <th scope="col">Email</th>
                    <th scope="col">Role</th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="(data, index) in listData" :key="index">
                    <th scope="row">{{ index+1 }}</th>
                    <td>{{ data.username }}</td>
                    <td>{{ data.email }}</td>
                    <td>
                        <span class="p-2 text-light rounded-3" :class="{
                            'admin': data.role === 'Admin',
                            'staff': data.role === 'Staff',
                            'user': data.role === 'User',
                        } ">
                            {{ data.role }}
                        </span>
                    </td>
                </tr>
            </tbody>
        </table>
    </div>
    <div v-if="isActive">
        <PopUpModal :data="listData" :title="title" :content="message" @cancel="cancelModal()" @delete="confirmModal()">
            <form @submit.prevent="handleSubmit">
                <div class="mb-3">
                    <label for="exampleInputName" class="form-label">Full Name:</label>
                    <input type="text" class="form-control" id="exampleInputName" aria-describedby="emailHelp"
                        v-model="username">
                    <div class="showErr text-danger" v-if="nameErr">
                        {{ nameErr }}
                    </div>
                </div>
                <div class="mb-3">
                    <label for="exampleInputEmail1" class="form-label">Email</label>
                    <input type="email" class="form-control" id="exampleInputEmail1" aria-describedby="emailHelp"
                        v-model="email">
                    <div class="showErr text-danger" v-if="emailErr">
                        {{ emailErr }}
                    </div>
                </div>
                <div class="mb-3">
                    <label for="exampleInputPassword1" class="form-label">Password</label>
                    <input type="password" class="form-control" id="exampleInputPassword1" v-model="password">
                    <div class="showErr text-danger" v-if="passwordErr">
                        {{ passwordErr }}
                    </div>
                </div>
                <div class="mb-3">
                    <label for="">User Role:</label>
                    <select v-model="role" class="form-select" aria-label="Default select example">
                        <option selected>-- Select Role --</option>
                        <option value="1">Staff</option>
                        <option value="2">Admin</option>
                        <option value="3">User</option>
                    </select>
                    <div class="showErr text-danger" v-if="roleErr">
                        {{ roleErr }}
                    </div>
                </div>
            </form>
        </PopUpModal>
    </div>
</template>
<script>
import PopUpModal from '../modals/PopUpModal.vue';
export default {
    name: "DataTable",
    components: {
        PopUpModal,
    },
    data() {
        return {
            isActive: false,
            title: 'Register New User',
            listData: [],
            username: "",
            email: "",
            password: "",
            role: "",
            nameErr: '',
            emailErr: '',
            roleErr: '',
            passwordErr: '',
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
            if (this.username == '' && this.email == '' && this.password == '' && this.role == '') {
                this.nameErr = "Name is required";
                this.emailErr = "Email is required";
                this.passwordErr = "Password is required";
                this.roleErr = "Role is required";
                return;
            }
            if(this.username == ''){
                this.nameErr = "Name is required";
                return;
            } else {
                this.nameErr = "";
            }
            if(this.email == ''){
                this.emailErr = "Email is required";
                return;
            } else {
                this.emailErr = "";
            }
            if(this.password == ''){
                this.passwordErr = "Password is required";
                return;
            } else {
                this.passwordErr = "";
            }
            if(this.role == ''){
                this.roleErr = "Role is required";
                return;
            } else {
                this.roleErr = "";
            }
            if (this.role == 1) {
                this.role = "Staff";
            } else if (this.role == 2) {
                this.role = "Admin";
            } else if (this.role == 3) {
                this.role = "User";
            }
            this.listData.push({
                username: this.username,
                email: this.email,
                password: this.password,
                role: this.role,
            });
            alert("Register Successfully");
            this.isActive = false;
            this.username = "";
            this.email = "";
            this.password = "";
            this.role = "";
        },
    },
};
</script>
<style>
    .admin{
        background-color: red;
    }
    .staff{
        background-color: blue;
    }
    .user{
        background-color: green;
    }
</style>