<template>
	<modal-form
		v-model="modalOpen"
		danger
		:title="$root.lang().profile.transfer.title"
		:disabled="!isNewUserValid"
		@submit="transferUser"
	>
		<v-alert type="warning" outlined dense>{{ $root.lang().profile.transfer.warning }}</v-alert>
		<p>{{ $root.lang().profile.transfer.description }}</p>
		<v-text-field
			v-model="newUser"
			type="number"
			:label="$root.lang().profile.transfer.new_account.label"
			:hint="$root.lang().profile.transfer.new_account.hint"
			:rules="rules"
			required
		/>
	</modal-form>
</template>
<script>
import ModalForm from "@layouts/modal-form.vue";
import axios from "axios";

export default {
	name: "user-transfer-confirm",
	components: {
		ModalForm,
	},
	props: {
		value: {
			type: Boolean,
			required: true,
		},
		data: {
			type: Object,
			required: true,
		},
	},
	emits: ["input", "update:loading"],
	data() {
		return {
			users: [],
			modalOpen: false,
			newUser: null,
			rules: [
				(u) =>
					u !== this.$root.user.id || this.$root.lang().profile.transfer.new_account.rules.self,
				(u) =>
					this.users.every((user) => user.id !== u) ||
					this.$root.lang().profile.transfer.new_account.rules.exists,
			],
		};
	},
	methods: {
		transferUser() {
			if (!this.isNewUserValid) return;

			this.$emit("update:loading", true);

			const newID = this.newUser;
			const data = structuredClone(this.data);

			// todo: make the transfer endpoint accept media edits too
			delete data.media;
			delete data.id;

			return this.$root
				.wrapSnackbar(
					axios.put(
						`${this.$root.apiURL}/users/transfer/${this.$root.user.id}/${newID}`,
						data,
						this.$root.apiOptions,
					),
				)
				.then(() => {
					this.$router.push({ path: "dashboard" });
					this.$root.auth.logout();
				})
				.finally(() => this.$emit("update:loading", false));
		},
	},
	computed: {
		isNewUserValid() {
			return (
				this.newUser !== null &&
				this.newUser.length &&
				this.newUser !== this.$root.user.id &&
				this.users.every((u) => u.id !== this.newUser)
			);
		},
	},
	watch: {
		value(newValue) {
			this.modalOpen = newValue;
		},
		modalOpen(newValue) {
			this.$emit("input", newValue);
		},
	},
	created() {
		axios
			.get(`${this.$root.apiURL}/users/names`, this.$root.apiOptions)
			.then((res) => {
				this.users = res.data;
			})
			.catch((err) => {
				console.error(err);
				this.$root.showSnackbar(err, "error");
			});
	},
};
</script>
