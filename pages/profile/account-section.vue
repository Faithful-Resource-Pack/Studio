<template>
	<div>
		<v-checkbox v-model="localUser.anonymous" class="extended-checkbox mb-6" hide-details>
			<template #label>
				<v-list-item class="px-0">
					<v-list-item-content class="py-0">
						<v-list-item-title>
							{{ $root.lang().profile.account.anonymous.label }}
						</v-list-item-title>
						<v-list-item-subtitle>
							{{ $root.lang().profile.account.anonymous.hint }}
						</v-list-item-subtitle>
					</v-list-item-content>
				</v-list-item>
			</template>
		</v-checkbox>

		<!-- 24px checkbox + 8px padding -->
		<v-list-item class="ps-8 pe-0 my-6 flex-column flex-sm-row align-start" style="min-height: 0">
			<v-list-item-content class="py-0">
				<v-list-item-title>
					{{ $root.lang().profile.transfer.title }}
				</v-list-item-title>
				<v-list-item-subtitle>
					{{ $root.lang().profile.transfer.description }}
				</v-list-item-subtitle>
			</v-list-item-content>
			<v-list-item-action class="align-self-end">
				<v-btn
					outlined
					color="error darken-1"
					:loading="transferLoading"
					@click="openTransferModal"
				>
					<v-icon left>mdi-swap-horizontal</v-icon>
					{{ $root.lang().profile.transfer.btn }}
				</v-btn>
			</v-list-item-action>
		</v-list-item>
		<v-list-item class="ps-8 pe-0 my-6 flex-column flex-sm-row" style="min-height: 0">
			<v-list-item-content class="py-0">
				<v-list-item-title>
					{{ $root.lang().profile.delete.title }}
				</v-list-item-title>
				<v-list-item-subtitle>
					{{ $root.lang().profile.delete.description }}
				</v-list-item-subtitle>
			</v-list-item-content>
			<v-list-item-action class="align-self-end">
				<v-btn outlined color="error darken-1" :loading="deleteLoading" @click="openDeleteModal">
					<v-icon left>mdi-delete</v-icon>
					{{ $root.lang().profile.delete.btn }}
				</v-btn>
			</v-list-item-action>
		</v-list-item>

		<user-transfer-confirm
			v-model="transferModalOpen"
			:data="localUser"
			:loading.sync="transferLoading"
			:users="users"
		/>

		<user-remove-confirm
			v-model="deleteModalOpen"
			:data="localUser"
			:loading.sync="deleteLoading"
			profile
			@close="deleteClosed"
		/>
	</div>
</template>

<script>
import UserRemoveConfirm from "../users/user-remove-confirm.vue";
import UserTransferConfirm from "./user-transfer-confirm.vue";

export default {
	name: "social-section",
	components: {
		UserTransferConfirm,
		UserRemoveConfirm,
	},
	props: {
		value: {
			type: Object,
			required: true,
		},
		validate: {
			type: Function,
			required: true,
		},
		users: {
			type: Array,
			required: true,
		},
	},
	emits: ["input"],
	data() {
		return {
			localUser: {},
			transferModalOpen: false,
			transferLoading: false,
			deleteModalOpen: false,
			deleteLoading: false,
		};
	},
	methods: {
		openDeleteModal() {
			this.deleteModalOpen = true;
		},
		deleteClosed(success = false) {
			// user deleted, sign them out and put them on the dashboard
			if (success) {
				this.$router.push({ path: "dashboard" });
				this.$root.auth.logout();
			}
		},
		openTransferModal() {
			this.transferModalOpen = true;
		},
	},
	watch: {
		value(newValue) {
			this.localUser = newValue;
		},
		localUser(newValue) {
			this.$emit("input", newValue);
		},
	},
};
</script>
